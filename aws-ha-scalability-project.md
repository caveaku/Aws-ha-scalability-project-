# AWS High Availability, Scalability & Accessibility — Project Guide

> **Target SLA:** 99.99% uptime · **Regions:** us-east-1 (primary) + us-west-2 (DR) · **Duration:** ~12 weeks

This document provides step-by-step AWS Console instructions to provision a fully production-grade, multi-region AWS architecture covering high availability, auto-scaling, disaster recovery, observability, and security — no CLI required.

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Phase 1 — Foundation & Networking](#phase-1--foundation--networking)
3. [Phase 2 — Compute & Auto Scaling](#phase-2--compute--auto-scaling)
4. [Phase 3 — Load Balancing & Traffic Management](#phase-3--load-balancing--traffic-management)
5. [Phase 4 — Database & Storage HA](#phase-4--database--storage-ha)
6. [Phase 5 — Observability & Reliability](#phase-5--observability--reliability)
7. [Phase 6 — Security, Compliance & Operations](#phase-6--security-compliance--operations)
8. [Architecture Summary](#architecture-summary)

---

## Architecture Overview

```
Users / Internet
       │
  ┌────┼────────────────┐
  ▼    ▼                ▼
Route 53    Global Accelerator    CloudFront CDN
(DNS)       (Anycast)             (CDN + WAF)
  │              │                     │
  └──────┬────── ┘                     │
         ▼                             ▼
  App Load Balancer            Network Load Balancer
  (HTTPS · path routing)       (TCP/UDP · static IPs)
         │                             │
         └─────────────────────────────┘
                       │
         ┌─────────────▼──────────────┐
         │  Primary VPC — us-east-1   │  (dashed = Multi-AZ)
         │  ┌──────┬────────┬──────┐  │
         │  │ AZ-a │  AZ-b  │ AZ-c │  │
         │  │ ASG  │  ASG   │  ASG │  │
         │  └──────┴────────┴──────┘  │
         │  ECS Fargate / EKS         │
         │  ElastiCache Redis         │
         │  RDS Multi-AZ  Aurora      │
         │  DynamoDB Global Tables    │
         └────────────────────────────┘
                  │ replication
         ┌────────▼───────────────────┐
         │  DR Region — us-west-2     │
         │  Aurora Secondary  DynoDB  │
         │  S3 Cross-Region           │
         └────────────────────────────┘
  Observability: CloudWatch · X-Ray · FIS
  Security:      IAM · WAF · CodePipeline · Budgets
```

**Color-coded tiers:**
| Tier | Services |
|------|---------|
| 🔵 Edge & Networking | Route 53, Global Accelerator, CloudFront, VPC, TGW |
| 🟡 Load Balancing | ALB, NLB |
| 🟢 Compute | EC2 Auto Scaling Groups, ECS Fargate, EKS |
| 🟣 Data & Storage | RDS, Aurora, ElastiCache, DynamoDB, S3 |
| 🩵 Observability | CloudWatch, X-Ray, AWS Health, Trusted Advisor |
| ⚫ Security & Ops | IAM, Secrets Manager, CodePipeline, WAF, Budgets |

---

## Phase 1 — Foundation & Networking
**Timeline: Week 1–2**

### Step 1 — Create a Multi-AZ VPC

**Navigate:** `AWS Console → VPC → Your VPCs → Create VPC`

1. Select **VPC and more** (auto-creates subnets, route tables, and internet gateway).
2. Set **Name tag auto-generation** → `prod-us-east-1`
3. Set **IPv4 CIDR** → `10.0.0.0/16` for the primary region.
4. Set **Number of Availability Zones** → `3`
5. Set **Number of public subnets** → `3` and **private subnets** → `3`
6. Under **NAT gateways** select `1 per AZ` for full AZ redundancy.
7. Enable **DNS hostnames** and **DNS resolution**.
8. Click **Create VPC**.
9. Repeat in your DR region using CIDR `10.1.0.0/16` and name `prod-us-west-2`.

> **Tip:** Use non-overlapping CIDRs between regions so VPC peering or Transit Gateway routing works without conflicts.

---

### Step 2 — Set Up Transit Gateway

**Navigate:** `VPC → Transit Gateways → Create Transit Gateway`

**Create primary region TGW:**
1. Name it `tgw-us-east-1`. Leave ASN as default.
2. Enable **Default route table association** and **propagation**.
3. Click **Create Transit Gateway**.

**Attach your VPC:**
1. Go to **Transit Gateway Attachments** → **Create attachment**.
2. Set **Attachment type** = `VPC`.
3. Select your VPC and choose all 3 private subnets (one per AZ).
4. Repeat in the DR region, then create a **Transit Gateway Peering** attachment between the two TGWs.

> **Tip:** After peering is accepted, add static routes in each TGW route table pointing the opposite region's CIDR to the peering attachment.

---

### Step 3 — Configure Security Groups

**Navigate:** `VPC → Security Groups → Create security group`

**ALB Security Group (`sg-alb-prod`):**
1. Select your VPC.
2. Inbound: `HTTP (80)` and `HTTPS (443)` from `0.0.0.0/0`
3. Outbound: Allow all. Click **Create**.

**App Server Security Group (`sg-app-prod`):**
1. Inbound: Allow your app port (e.g. `8080`) — source = `sg-alb-prod` (use the SG ID as source, not a CIDR).
2. Outbound: Allow all. Click **Create**.

**Database Security Group (`sg-db-prod`):**
1. Inbound: Allow `3306` (MySQL) or `5432` (PostgreSQL) from `sg-app-prod` only.

> ⚠️ **Warning:** Never allow `0.0.0.0/0` inbound on database or app server security groups.

---

### Step 4 — Configure Route 53 Health Checks & Routing

**Navigate:** `Route 53 → Health checks → Create health check`

**Create a health check:**
1. Name it `hc-primary-alb`. Set **What to monitor** = `Endpoint`.
2. Enter your primary ALB DNS name. Set path to `/health`.
3. Set **Request interval** = `10 seconds`, **Failure threshold** = `3`.
4. Enable **String matching** if your `/health` endpoint returns a body (e.g. `OK`).

**Create failover routing policy:**
1. Go to **Hosted zones** → select your domain → **Create record**.
2. Set routing policy to `Failover`. Create the **Primary** record pointing to your primary ALB. Associate the health check you just created.
3. Create a second record — **Secondary** — pointing to your DR region ALB. No health check needed on the secondary record.

---

## Phase 2 — Compute & Auto Scaling
**Timeline: Week 2–4**

### Step 5 — Create an EC2 Launch Template

**Navigate:** `EC2 → Launch Templates → Create launch template`

1. Name it `lt-app-prod-v1`. Check **Provide guidance to help me set up a template that I can use with EC2 Auto Scaling**.
2. Under **AMI**, select your hardened Golden AMI (or the latest Amazon Linux 2023).
3. Choose **Instance type** e.g. `t3.medium` as a baseline.
4. Under **Key pair**, select your existing key pair (or create one).
5. Under **Network settings**, select `sg-app-prod`. Do **not** set a specific subnet — the ASG will handle placement.
6. Attach an **IAM instance profile** with SSM, CloudWatch Agent, and S3 read permissions.
7. Expand **Advanced details**. Paste your user-data bootstrap script (install app, start service, configure CloudWatch agent).
8. Enable **Detailed CloudWatch monitoring**.
9. Click **Create launch template**.

---

### Step 6 — Create Auto Scaling Group

**Navigate:** `EC2 → Auto Scaling Groups → Create Auto Scaling group`

**Step 1 – Choose launch template:**
1. Name it `asg-app-prod`. Select your launch template `lt-app-prod-v1`.

**Step 2 – Network:**
1. Select your VPC. Under **Availability Zones and subnets**, select all 3 private subnets (one per AZ).

**Step 3 – Load balancing:**
1. Select **Attach to an existing load balancer** → choose your target group.
2. Enable **ELB health checks** and set grace period to `300 seconds`.

**Step 4 – Group size:**
1. Set **Desired** = `3`, **Minimum** = `3`, **Maximum** = `12`.

**Step 5 – Scaling policies:**
1. Select **Target tracking scaling policy**.
2. Metric: `Average CPU utilization`. Target value: `60`%.
3. Add a second policy for `ALB Request Count Per Target` → target `1000` requests.

---

### Step 7 — Enable Predictive Scaling

**Navigate:** `EC2 → Auto Scaling Groups → [select your ASG] → Automatic scaling → Create predictive scaling policy`

1. Click **Create predictive scaling policy**.
2. Name it `predictive-cpu-70`.
3. Under **Metrics**, choose `CPU utilization`. Set target to `70`%.
4. Set **Scaling mode** to `Forecast and scale` (start with "Forecast only" for 24 hours of data gathering, then switch).
5. Set **Pre-launch instances** = `5 minutes` before predicted load.
6. Click **Create**. Check the **Load forecast** graph after 24 hours to verify predictions.

> **Tip:** Keep your reactive target-tracking policy running alongside predictive. They cooperate — predictive sets the floor, reactive handles unexpected spikes.

---

### Step 8 — Configure Mixed Spot/On-Demand Fleet

**Navigate:** `EC2 → Auto Scaling Groups → [select ASG] → Edit → Instance type requirements`

1. Click **Edit** on your ASG. Under **Instance type requirements**, switch to `Specify instance attributes`.
2. Set vCPU range (e.g. `2–4`) and memory range (e.g. `4–16 GiB`).
3. Under **Instance purchase options**, set **On-Demand base capacity** = `2`.
4. Set **On-Demand percentage above base** = `30`% (70% of scale-out instances will be Spot).
5. Under **Spot allocation strategy**, select `Price capacity optimized` for best interruption resilience.
6. Click **Update**.

> **Tip:** Enable **Capacity Rebalancing** in the ASG settings so AWS proactively replaces Spot instances before interruption notices arrive.

---

### Step 9 — Create ECS Cluster (Fargate)

**Navigate:** `ECS → Clusters → Create cluster`

1. Name the cluster `prod-cluster`. Select **AWS Fargate (serverless)**.
2. Enable **Container Insights** for CloudWatch monitoring.
3. Click **Create**.

**Create a Task Definition:**
1. Go to **Task Definitions** → **Create new task definition**.
2. Select `Fargate`. Set CPU = `1 vCPU`, Memory = `2 GB`.
3. Add your container image URI from ECR. Set port mappings, env vars, and log driver = `awslogs` (CloudWatch).

**Create a Service with Auto Scaling:**
1. In your cluster → **Services** → **Create**. Select your task definition.
2. Set **Desired tasks** = `3`. Attach to your ALB target group.
3. Enable **Service Auto Scaling**: min=3, max=20, metric = `ECSServiceAverageCPUUtilization`, target = `60`%.

---

## Phase 3 — Load Balancing & Traffic Management
**Timeline: Week 3–5**

### Step 10 — Create an Application Load Balancer

**Navigate:** `EC2 → Load Balancers → Create load balancer → Application Load Balancer`

1. Name it `alb-prod-us-east-1`. Scheme = `Internet-facing`. IP type = `IPv4`.
2. Under **Network mapping**, select your VPC and check all 3 public subnets (one per AZ).
3. Assign `sg-alb-prod` as the security group.
4. Under **Listeners**, add `HTTP:80` → redirect to HTTPS.
5. Add `HTTPS:443` → forward to a new target group.
6. Under **Secure listener settings**, select your ACM certificate (or click **Request a new ACM certificate**).
7. **Target group settings:** type = `Instances`, protocol = `HTTP`, port = `8080`. Health check path = `/health`, healthy threshold = `2`, interval = `15s`.
8. Under **Attributes** → enable `Cross-zone load balancing`.
9. Click **Create load balancer**.

> **Tip:** After creation, go to **Attributes** on the ALB and enable **Access logs** to an S3 bucket for audit and troubleshooting.

---

### Step 11 — Create a Network Load Balancer

**Navigate:** `EC2 → Load Balancers → Create load balancer → Network Load Balancer`

1. Name it `nlb-prod-tcp`. Scheme = `Internet-facing`.
2. Select your VPC. For each AZ/subnet, click **Allocate Elastic IP** — this gives each AZ a static IP.
3. Add listener: `TCP:443`. Create a new target group: type = `Instances`, protocol = `TCP`, port = `443`.
4. Health check: protocol = `TCP`, healthy threshold = `3`.
5. Register your app EC2 instances (or use ASG registration).
6. Under **Attributes**, enable `Cross-zone load balancing`.
7. Click **Create load balancer**.

> **Tip:** NLBs are best for gaming, IoT, financial trading, and any use case that requires ultra-low latency or static IPs for client whitelisting.

---

### Step 12 — Set Up AWS Global Accelerator

**Navigate:** `AWS Console → Global Accelerator → Create accelerator`

1. Name it `ga-prod`. Type = `Standard`. Click **Next**.
2. **Listeners:** Add ports `80` and `443`, protocol = `TCP`. Click **Next**.
3. **Endpoint groups:** Add your primary region (e.g. `us-east-1`). Set **Traffic dial** = `100`%.
4. Add a second endpoint group for your DR region. Set traffic dial = `0`% (standby — failover happens automatically when health fails).
5. Under each endpoint group, click **Add endpoint** → select your ALB.
6. Set **Health check port** = `443`, path = `/health`.
7. Click **Create accelerator**. Copy the two static Anycast IPs — update your DNS to point to them.

---

### Step 13 — Create CloudFront Distribution

**Navigate:** `CloudFront → Distributions → Create distribution`

1. Under **Origin domain**, select your ALB DNS name.
2. Set **Protocol** = `HTTPS only`.
3. Under **Default cache behavior**: Viewer protocol policy = `Redirect HTTP to HTTPS`.
4. Cache policy: select `CachingOptimized` for static assets. For dynamic API paths, select `CachingDisabled`.
5. Under **Settings**: enter your domain name(s) and attach your ACM certificate (**must be in us-east-1**).
6. Enable **Standard logging** to an S3 bucket.
7. Under **WAF**, click `Enable security protections` to attach a Web ACL.
8. Click **Create distribution**. DNS propagation takes 5–20 minutes.

> **Tip:** Add a second origin (your S3 bucket) and create a cache behavior for path `/static/*` pointing to S3. This offloads all static files from your ALB entirely.

---

## Phase 4 — Database & Storage HA
**Timeline: Week 4–7**

### Step 14 — Create RDS Multi-AZ Instance

**Navigate:** `RDS → Databases → Create database`

1. Creation method: `Standard create`. Engine: `MySQL` or `PostgreSQL`. Template: `Production`.
2. Under **Availability and durability**: select `Multi-AZ DB instance`.
3. DB instance class: `db.t3.medium`. Storage: `gp3`, 100 GiB. Enable **Autoscaling** up to `1000 GiB`.
4. Under **Connectivity**: select your VPC, choose `sg-db-prod`. Set **Public access** = `No`.
5. Create a **DB subnet group** first if you haven't: go to **Subnet groups** → **Create**, select all 3 private subnets.
6. Under **Additional configuration**: set a database name, enable **Automated backups** (retention = 7 days), enable **Encryption** with AWS KMS.
7. Enable **Enhanced Monitoring** (60-second granularity) and **Performance Insights** (7-day free retention).

---

### Step 15 — Create Aurora Global Database

**Navigate:** `RDS → Databases → Create database`

**Primary cluster:**
1. Engine: `Amazon Aurora`. Edition: `Aurora MySQL` (or PostgreSQL). Template: `Production`.
2. DB cluster identifier: `aurora-global-primary`.
3. Instance class: `db.r6g.large`. Add 2 readers (they land in different AZs automatically).
4. Enable Multi-AZ. VPC = your prod VPC. Subnet group = your DB subnet group. SG = `sg-db-prod`.
5. Click **Create database**.

**Add Global Database:**
1. Once the cluster is available, select it → **Actions** → **Add region**.
2. Select your DR region (e.g. `us-west-2`). Choose instance class. It creates a read-only cluster with ~1s replication lag.
3. In a real DR event: select the secondary cluster → **Actions** → **Remove from global database** to promote it to a standalone writable cluster.

---

### Step 16 — Create ElastiCache Redis Cluster

**Navigate:** `ElastiCache → Redis OSS caches → Create Redis OSS cache`

1. Design: `Cluster cache` (cluster mode enabled for sharding). Name: `cache-prod`. Engine: `Redis 7.x`.
2. Node type: `cache.t3.medium`. Replicas per shard: `2`.
3. Under **Multi-AZ**: enable it. Select `Auto-failover`.
4. Subnet group: create one selecting your 3 private subnets.
5. Security group: create `sg-cache-prod` allowing port `6379` from `sg-app-prod` only.
6. Encryption: enable `at-rest` and `in-transit (TLS)`.
7. Backups: enable, retention = `1 day`.
8. Click **Create**.

---

### Step 17 — Configure S3 with Cross-Region Replication

**Navigate:** `S3 → Create bucket`

**Create primary bucket:**
1. Name: `prod-assets-us-east-1-[accountid]`. Region: `us-east-1`.
2. Enable **Versioning** — required for replication.
3. Enable **Server-side encryption** with `SSE-S3` or `SSE-KMS`.

**Set up Cross-Region Replication:**
1. Go to your bucket → **Management** tab → **Replication rules** → **Create replication rule**.
2. Rule name: `crr-to-us-west-2`. Status: `Enabled`. Source: `Apply to all objects`.
3. Destination: select your DR region bucket (create it first with versioning enabled).
4. IAM role: select `Create new role` (auto-creates the right permissions).
5. Enable **RTC (Replication Time Control)** for a guaranteed 15-minute replication SLA.

> **Tip:** Enable **S3 Intelligent-Tiering** on the bucket to automatically move objects between access tiers, cutting storage costs by up to 40%.

---

### Step 18 — Create DynamoDB Global Table

**Navigate:** `DynamoDB → Tables → Create table`

1. Table name: `prod-sessions`. Partition key: `sessionId (String)`. Sort key: `createdAt (Number)`.
2. Table settings: `Customize settings`. Capacity mode: `On-demand`.
3. Encryption: `AWS owned key`. Click **Create table**.

**Enable Global Tables:**
1. Once created, go to the table → **Global tables** tab → **Create replica**.
2. Select your DR region (e.g. `us-west-2`). DynamoDB creates and syncs the replica automatically.
3. Set a **TTL attribute** (e.g. `expiresAt`) under **Additional settings** → **Manage TTL** to auto-expire stale records.

> **Tip:** Global Tables use active-active replication — both regions can accept writes simultaneously. The default conflict resolution is last-writer-wins.

---

## Phase 5 — Observability & Reliability
**Timeline: Week 6–9**

### Step 19 — Set Up CloudWatch Log Groups & Metric Filters

**Navigate:** `CloudWatch → Log groups → Create log group`

1. Create log groups: `/prod/app/server`, `/prod/app/access`, `/prod/infra/system`.
2. Set **Retention setting** to `30 days`.
3. Enable **Encryption** using your KMS key.

**Install CloudWatch Agent on EC2:**
1. Go to **Systems Manager** → **Run Command** → select document `AWS-ConfigureAWSPackage`.
2. Package name: `AmazonCloudWatchAgent`. Target: your ASG instances.
3. After install, run **AWS-RunShellScript** to start the agent with your JSON config streaming app logs.

**Create metric filter for errors:**
1. Select your app log group → **Metric filters** → **Create metric filter**.
2. Filter pattern: `[ERROR]` or `{ $.level = "error" }`. Test against sample log data.
3. Metric namespace: `ProdApp`. Metric name: `ErrorCount`. Value: `1`. Default: `0`.

---

### Step 20 — Enable AWS X-Ray Tracing

**Navigate:** `CloudWatch → X-Ray traces → Service map`

**Enable tracing on ALB:**
1. Go to your ALB → **Attributes** → Edit → enable `AWS X-Ray tracing`.

**Enable tracing on Lambda (if used):**
1. Lambda function → **Configuration** → **Monitoring and operations tools** → **Edit** → set X-Ray to `Active`.

**Enable tracing on ECS:**
1. In your Task Definition, add a sidecar container using image `public.ecr.aws/xray/aws-xray-daemon:latest`.
2. Expose port `2000/UDP`. Your app container sends trace data to `localhost:2000`.
3. After deploying, go to CloudWatch → **X-Ray traces** → **Service map** to see your distributed architecture visualized automatically.

> **Tip:** Set sampling rules to avoid 100% sampling costs. Go to X-Ray → **Sampling rules** → Create rule targeting your high-volume routes at 5% sampling rate.

---

### Step 21 — Create CloudWatch Dashboards & Alarms

**Navigate:** `CloudWatch → Dashboards → Create dashboard`

**Create operational dashboard:**
1. Name it `Prod-Operations`. Add widgets for: ALB Request Count, ALB Target Response Time (P99), ASG instance count, RDS CPU %, RDS Free Storage, ElastiCache Cache Hits, Error count (custom metric).

**Create CloudWatch Alarms:**
1. Go to **Alarms** → **Create alarm** → **Select metric**.
2. Example: ALB `TargetResponseTime` → `p99` statistic → period `1 minute`. Threshold: `> 2 seconds` for 2 datapoints.
3. Notification: create an SNS topic `prod-alerts` and subscribe your team email or PagerDuty webhook.
4. Repeat for: `HealthyHostCount < 2` (ALB), `ErrorCount > 10` (custom metric), `RDS FreeStorageSpace < 10 GiB`.

---

### Step 22 — Enable AWS Health & Trusted Advisor

**Navigate:** `AWS Console → AWS Health → Health dashboard`

1. Review the **Your account health** tab for any active issues in your regions.
2. Go to **Health events** and filter by your regions/services.

**Subscribe to Health events via EventBridge:**
1. Go to **EventBridge** → **Rules** → **Create rule**.
2. Event source: `AWS Health`. Event type: `All Events`.
3. Target: `SNS topic prod-alerts`. This auto-notifies your team of AWS service disruptions.

**Trusted Advisor:**
1. Go to **Trusted Advisor** (requires Business or Enterprise Support plan for full checks).
2. Review the **Fault Tolerance** category: focus on "ELB Cross-Zone Load Balancing", "RDS Multi-AZ", and "EC2 Availability Zone Balance" checks.
3. Enable **Trusted Advisor notifications** to receive weekly email summaries.

---

### Step 23 — Run Chaos Experiments with AWS FIS

**Navigate:** `AWS Console → FIS → Experiment templates → Create experiment template`

1. Name: `exp-az-failure-simulation`. Description: `Simulate AZ outage`.
2. Under **Actions**: click **Add action**. Select `aws:ec2:terminate-instances`.
3. Under **Targets**: add target type `EC2 Instances`. Filter by tag `az=us-east-1a` to simulate losing one AZ. Set **Selection mode** = `All`.
4. **Stop conditions**: add a CloudWatch alarm (e.g. `HealthyHostCount < 2`). FIS stops the experiment automatically if things go wrong.
5. IAM role: create an FIS role with EC2 terminate permissions. Attach it.
6. Click **Create experiment template**. To run: select the template → **Start experiment** → confirm by typing `start`.

> ⚠️ **Warning:** Always run FIS experiments during low-traffic windows first. Validate your ASG replaces terminated instances within your target RTO.

---

## Phase 6 — Security, Compliance & Operations
**Timeline: Week 8–12**

### Step 24 — Configure IAM Roles & Least-Privilege Policies

**Navigate:** `IAM → Roles → Create role`

**EC2 instance role:**
1. Trusted entity: `AWS service → EC2`.
2. Attach policies: `AmazonSSMManagedInstanceCore` (for SSM access instead of SSH), `CloudWatchAgentServerPolicy`.
3. Create a custom inline policy for S3 read on your specific bucket ARN only.
4. Name: `role-ec2-app-prod`. Click **Create role**.

**Run IAM Access Analyzer:**
1. Go to **IAM** → **Access Analyzer** → **Create analyzer**.
2. Type: `Account`. Name: `prod-analyzer`. Click **Create**.
3. Review any **Active findings** — these are resources with overly permissive policies accessible from outside your account.

**Secrets Manager for DB credentials:**
1. Go to **Secrets Manager** → **Store a new secret**.
2. Type: `Credentials for RDS database`. Select your RDS instance. Enter username/password.
3. Enable **Automatic rotation** with the provided Lambda function (sets rotation to every 30 days).

---

### Step 25 — Set Up CodePipeline CI/CD

**Navigate:** `CodePipeline → Pipelines → Create pipeline`

1. Pipeline name: `prod-app-deploy`. Service role: create new. Click **Next**.
2. **Source stage**: provider = `GitHub (Version 2)`. Connect to GitHub, select your repo and branch. Click **Next**.
3. **Build stage**: provider = `AWS CodeBuild`. Create a build project: runtime = `Amazon Linux 2023`. Your `buildspec.yml` runs tests, builds the Docker image, and pushes to ECR.
4. **Deploy stage**: provider = `AWS CodeDeploy`. Create a deployment group targeting your ASG.
5. In CodeDeploy: create an application → deployment group with **Deployment type** = `Blue/green`. Select your ASG and ALB. Set `Reroute traffic immediately` after health checks pass.
6. Set **Original revision termination** = `1 hour` (keeps the blue environment alive for quick rollback).

> **Tip:** Under **Advanced** in the deployment group, add a rollback trigger on a CloudWatch alarm (e.g. error rate spike) for fully automated rollbacks.

---

### Step 26 — Configure Deployment Alarms & Rollback

**Navigate:** `CodeDeploy → Applications → [your app] → Deployment groups → Edit`

1. Under **Alarm configuration** → **Add alarm**: select your `ErrorCount` alarm and `TargetResponseTime P99` alarm.
2. Check `Automatically roll back when a deployment fails`.
3. Check `Automatically roll back when alarm thresholds are met`.
4. Click **Save changes**.

**Canary deployment variant:**
1. For riskier releases: in your deployment group, change **Deployment configuration** to `CodeDeployDefault.ECSCanary10Percent5Minutes`.
2. This sends 10% of traffic to the new version for 5 minutes before full shift. If alarms fire, CodeDeploy automatically shifts all traffic back to the original.

---

### Step 27 — Build DR Runbook with Systems Manager

**Navigate:** `Systems Manager → Automation → Create runbook`

1. Editor: select `Design` mode. Name: `DR-Regional-Failover`.
2. Add steps using the visual drag-and-drop editor:

| Step | Action | API Call |
|------|--------|---------|
| 1 | Switch Route 53 | `Route53:ChangeResourceRecordSets` → failover to DR |
| 2 | Shift Global Accelerator | `GlobalAccelerator:UpdateEndpointGroup` → DR region dial = 100% |
| 3 | Promote Aurora | `RDS:FailoverGlobalCluster` → promote DR cluster to primary |
| 4 | Manual approval gate | `aws:approve` → require human confirmation before final cutover |

3. Publish the runbook. Test it in a non-prod environment first.

> **Tip:** Store this runbook in an S3 bucket and version it with Git. Add it to your incident response playbook documentation.

---

### Step 28 — Enable Cost Governance & Tagging

**Enforce tagging via Tag Policy:**
1. Go to **AWS Organizations** → **Policies** → **Tag policies** → **Create policy**.
2. Define required tags: `Environment`, `Owner`, `Project`, `CostCenter`.
3. Attach the policy to your root OU or specific account OUs.

**Set up AWS Budgets:**
1. Go to **AWS Budgets** → **Create budget**. Type: `Cost budget`.
2. Set monthly amount (e.g. `$5,000`). Alert at 80% and 100% of budget. Add SNS/email notifications.
3. Create a second budget: type = `Usage`, service = `EC2`, to catch runaway compute spend.

**Enable Compute Optimizer:**
1. Go to **AWS Compute Optimizer** → **Get started**. Enable for your account (takes 24–48 hours to analyze).
2. After analysis, go to **EC2 instances** recommendations — it shows which instances are over/under provisioned and the recommended instance type to switch to.

**Enable Cost Explorer:**
1. Go to **Cost Explorer** → **Enable Cost Explorer** (first time only).
2. Create saved reports grouped by tag `Project` to see per-project spend.

---

## Architecture Summary

### Component Inventory

| # | Component | AWS Service | Phase |
|---|-----------|-------------|-------|
| 1 | Multi-AZ VPC | VPC | 1 |
| 2 | Transit Gateway | TGW | 1 |
| 3 | Security Groups | VPC | 1 |
| 4 | DNS Failover | Route 53 | 1 |
| 5 | Launch Template | EC2 | 2 |
| 6 | Auto Scaling Group | EC2 ASG | 2 |
| 7 | Predictive Scaling | EC2 ASG | 2 |
| 8 | Spot/On-Demand Fleet | EC2 ASG | 2 |
| 9 | Container Cluster | ECS Fargate | 2 |
| 10 | Application Load Balancer | ALB | 3 |
| 11 | Network Load Balancer | NLB | 3 |
| 12 | Global Accelerator | GA | 3 |
| 13 | CDN Distribution | CloudFront | 3 |
| 14 | Managed Database | RDS Multi-AZ | 4 |
| 15 | Aurora Global Database | Aurora | 4 |
| 16 | Redis Cache | ElastiCache | 4 |
| 17 | Object Storage + CRR | S3 | 4 |
| 18 | NoSQL Global Table | DynamoDB | 4 |
| 19 | Centralized Logging | CloudWatch Logs | 5 |
| 20 | Distributed Tracing | X-Ray | 5 |
| 21 | Dashboards & Alarms | CloudWatch | 5 |
| 22 | Health Events | AWS Health | 5 |
| 23 | Chaos Engineering | AWS FIS | 5 |
| 24 | Access Control | IAM + Secrets Manager | 6 |
| 25 | CI/CD Pipeline | CodePipeline | 6 |
| 26 | Deployment Rollback | CodeDeploy | 6 |
| 27 | DR Runbook | Systems Manager | 6 |
| 28 | Cost Governance | Budgets + Optimizer | 6 |

### Key SLA Targets

| Metric | Target |
|--------|--------|
| Availability | 99.99% (four nines) |
| RTO (Recovery Time Objective) | < 5 minutes |
| RPO (Recovery Point Objective) | < 1 second (Aurora) |
| Max response latency (P99) | < 2 seconds |
| Deployment downtime | 0 (blue/green) |

### Recommended Rollout Order

```
Week 1-2:  Phase 1 (Networking)  ← Everything depends on this
Week 2-4:  Phase 2 (Compute) + Phase 4 (Database) ← Parallelize these
Week 3-5:  Phase 3 (Load Balancing) ← Needs compute targets to exist
Week 6-9:  Phase 5 (Observability) ← Can run alongside any phase
Week 8-12: Phase 6 (Security & Ops) ← Ongoing, finalize before go-live
```

---

## Useful Resources

- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
- [AWS Fault Isolation Boundaries](https://docs.aws.amazon.com/whitepapers/latest/aws-fault-isolation-boundaries/aws-fault-isolation-boundaries.html)
- [AWS Disaster Recovery Whitepaper](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-workloads-on-aws.html)
- [Aurora Global Database Docs](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html)
- [EC2 Auto Scaling Best Practices](https://docs.aws.amazon.com/autoscaling/ec2/userguide/auto-scaling-best-practices.html)

---

*Generated with Claude · Last updated: April 2026*
