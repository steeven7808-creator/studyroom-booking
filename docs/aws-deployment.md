# Deploying to AWS (ECS Fargate + RDS)

This document describes how the Study Room Booking API was deployed on AWS, how a push to `main` reached production, and the problems I hit while building it and tearing it down. Everything was set up by hand with the AWS CLI in `us-west-2` and checked with the commands shown here. The numbers are real measurements; anything I did not measure is marked as such.

> **Status: torn down.** The AWS stack was built and measured in December 2026, then deleted on 2026-12-26 to stop charges. The deploy job is switched off (see [Turning the deploy back on](#turning-the-deploy-back-on)). The always-on demo is the Render deployment linked in the [README](../README.md).

## Architecture

```mermaid
flowchart LR
    subgraph AWS["AWS us-west-2 · default VPC · 2 AZs"]
        ALB["Application Load Balancer<br/>HTTP :80 · alb-sg"]
        SVC["ECS Fargate service<br/>1 task · ARM64 · 0.5 vCPU / 1 GB<br/>ecs-sg"]
        RDS[("RDS PostgreSQL 18<br/>db.t4g.micro · not public<br/>rds-sg")]
        EXP["One-off Fargate task<br/>pg_dump + gzip"]
        ALB -->|":8080"| SVC
        SVC -->|"5432 · TLS"| RDS
        EXP -->|"5432 · TLS"| RDS
    end
    Client(["Client"]) -->|"HTTP"| ALB
    Push(["git push to main"]) --> GHA["GitHub Actions"]
    GHA -->|"OIDC token"| ROLE["IAM deploy role"]
    GHA -->|"docker push"| ECR[("Amazon ECR")]
    GHA -->|"new task definition revision"| SVC
    ECR -.->|"image pull"| SVC
    SM["Secrets Manager<br/>RDS-managed password"] -.->|"injected at task start"| SVC
    SM -.-> EXP
    SVC -.->|"logs"| CW["CloudWatch Logs"]
    EXP -->|"PutObject exports/*"| S3[("S3 bucket<br/>private · SSE-S3 · 30-day expiry")]
```

| Component | Configuration | Why |
|---|---|---|
| Amazon ECR | Private repository `studyroom-booking`, scan on push, image tag = 7-character commit SHA | Every running container can be traced to a commit, and rolling back means pointing the service at an earlier task definition revision |
| ECS on Fargate | Cluster `studyroom-cluster`, service `studyroom-service`, 1 task, ARM64, 0.5 vCPU / 1 GB, rolling update (minimum 100% / maximum 200%) with the deployment circuit breaker and automatic rollback | No servers to manage; a new task must pass health checks before the old one is drained |
| Application Load Balancer | Internet-facing, 2 AZs, HTTP listener on port 80, target group with IP targets and health check on `/v3/api-docs` | A stable public address while tasks come and go |
| RDS for PostgreSQL 18 | `db.t4g.micro`, not publicly accessible, TLS required, master password managed by Secrets Manager and rotated every 7 days | Managed backups and patching; no password in code, image or task definition |
| Secrets Manager | The RDS-managed secret; ECS reads its `username` and `password` JSON keys and injects them as environment variables when a task starts | Credentials never appear in the repository |
| CloudWatch Logs | Log group `/ecs/studyroom-booking`, 7-day retention, stream prefixes `app` and `export` | Troubleshooting from the terminal with `aws logs tail` |
| Amazon S3 | Private bucket for database exports: Block Public Access on, SSE-S3 (AES256) encryption, lifecycle rule that deletes objects under `exports/` after 30 days | A copy of the data outside the database, with storage cost bounded |
| IAM | Three roles (below) and a GitHub OIDC identity provider | Least privilege per workload |

### Network

| Security group | Inbound rule |
|---|---|
| `alb-sg` | TCP 80 from `0.0.0.0/0` |
| `ecs-sg` | TCP 8080 from `alb-sg` only |
| `rds-sg` | TCP 5432 from `ecs-sg` only |

The rules reference security groups instead of IP ranges. Tasks can change IP addresses freely, only the load balancer can reach the app, and only tasks in `ecs-sg` (the app and the export task) can reach the database.

There is no NAT gateway. Tasks run in public subnets with public IPs so they can reach ECR, Secrets Manager and CloudWatch, while `ecs-sg` still blocks all inbound traffic except from the load balancer. This keeps the cost down; the production-grade alternative is private subnets with a NAT gateway or VPC endpoints.

### IAM roles

| Role | Assumed by | Allowed to |
|---|---|---|
| `studyroom-ecs-execution-role` | The ECS agent (`ecs-tasks.amazonaws.com`) | Pull images from ECR and write logs (`AmazonECSTaskExecutionRolePolicy`), and read the one database secret |
| `studyroom-db-export-task-role` | Code running inside the export task | `s3:PutObject` on `<bucket>/exports/*` only: it cannot read, list or delete |
| `studyroom-github-deploy-role` | GitHub Actions through OIDC, only for the `main` branch of this repository | Push to this one ECR repository, register task definitions, update this one ECS service, and pass only the execution role, only to ECS |

The application's own task definition has no task role. The app never calls AWS APIs, so it gets no AWS permissions at all.

## How a push reaches production

The workflow is [`.github/workflows/ci.yml`](../.github/workflows/ci.yml). Step timings are from runs #11 and #12.

1. **`build` job** runs `./mvnw verify` (44 tests, including Testcontainers). The `deploy` job runs only if this passes, only for pushes to `main` (never for pull requests), and only while the repository variable `AWS_DEPLOY_ENABLED` is `true`.
2. **Configure AWS credentials via OIDC.** The job has `id-token: write`, so GitHub issues it a short-lived signed token. AWS STS checks the token against the deploy role's trust policy and returns temporary credentials. GitHub stores no AWS keys; its only secret is the role ARN.
3. **Build and push the image** on an `ubuntu-24.04-arm` runner. It builds natively for ARM64, the same architecture as the Fargate tasks, so no emulation is needed. *49 s and 39 s.*
4. **Render the task definition.** The job downloads the current task definition and swaps in the new image tag.
5. **Deploy and wait until stable.** The job registers a new revision, updates the service and waits for ECS to report a steady state. ECS starts the new task, waits for it to pass the load balancer health check, then drains the old one. If new tasks keep failing, the circuit breaker rolls back to the previous revision. *4 min 40 s and 3 min 34 s.*

In run #12, which had no re-runs, the whole workflow took **5 min 12 s** from start to a stable new version: 30 s for the `build` job and 4 min 23 s for `deploy`. While it ran, `describe-services` showed one task from each revision running at the same time before the old revision moved to `DRAINING`. `concurrency: deploy-aws` with `cancel-in-progress: false` makes two quick pushes deploy one after another instead of racing.

## Configuration

### Application task (`studyroom-booking`)

| Variable | Source | Value |
|---|---|---|
| `SPRING_PROFILES_ACTIVE` | task definition `environment` | `demo` |
| `DATABASE_URL` | task definition `environment` | `jdbc:postgresql://<rds-endpoint>:5432/studyroom?sslmode=require` |
| `DATABASE_USERNAME` | task definition `secrets`: `<db-secret-arn>:username::` | injected at task start |
| `DATABASE_PASSWORD` | task definition `secrets`: `<db-secret-arn>:password::` | injected at task start |

The `demo` profile ([`application-demo.properties`](../src/main/resources/application-demo.properties)) maps these variables to the Spring datasource settings and adds the seed data location, so a fresh database gets three rooms and two users.

### Export task (`studyroom-db-export`)

| Variable | Source | Value |
|---|---|---|
| `PGHOST` | `environment` | RDS endpoint |
| `PGDATABASE` | `environment` | `studyroom` |
| `PGSSLMODE` | `environment` | `require` |
| `PGUSER`, `PGPASSWORD` | `secrets`, same database secret | injected at task start |

`pg_dump` reads the standard libpq environment variables, so its command line carries no connection details.

### GitHub

| Name | Type | Purpose |
|---|---|---|
| `AWS_DEPLOY_ROLE_ARN` | Repository secret | Full ARN of the deploy role, passed to `role-to-assume`. It is not sensitive by itself; keeping it a secret keeps the account ID out of the public workflow file. |

## Database export to S3

A one-off Fargate task based on the official `postgres:18` image (pulled from ECR Public, which avoids Docker Hub rate limits) runs:

```bash
set -euo pipefail
apt-get update -qq && apt-get install -y -qq awscli > /dev/null
pg_dump --no-owner | gzip | aws s3 cp - "s3://<bucket>/exports/studyroom-<timestamp>.sql.gz"
echo EXPORT_OK
```

`set -o pipefail` matters here. Without it, a pipeline only reports the status of its last command, so if `pg_dump` failed to connect, `gzip` would compress nothing, the upload would succeed and the task would report success with an empty backup.

Run it and wait for it to finish:

```bash
TASK_ARN=$(aws ecs run-task --cluster studyroom-cluster --launch-type FARGATE \
  --task-definition studyroom-db-export \
  --network-configuration "awsvpcConfiguration={subnets=[$SUBNET_A],securityGroups=[$ECS_SG],assignPublicIp=ENABLED}" \
  --query 'tasks[0].taskArn' --output text)
aws ecs wait tasks-stopped --cluster studyroom-cluster --tasks "$TASK_ARN"
aws ecs describe-tasks --cluster studyroom-cluster --tasks "$TASK_ARN" \
  --query 'tasks[0].{status:lastStatus,exitCode:containers[0].exitCode,reason:stoppedReason}' --output table
```

Verification: the task exited with code `0`, the log ended with `EXPORT_OK`, and the object (1.9 KiB gzipped) contains `CREATE TABLE` for all four tables (including `flyway_schema_history`), `COPY` data for each, and the `bookings_no_overlap` exclusion constraint. Restoring from the export has **not** been tested yet.

## One-time setup, in the order I did it

1. **Cost guardrail.** An AWS Budgets monthly budget of $20 with credits excluded, alerting at 50% and 100% of actual spend and at 100% of forecast spend.
2. **Identity.** An IAM user with MFA for daily work (the root user only for billing). The CLI signs in with `aws login`, which caches short-lived credentials, so no access keys are stored on disk.
3. **ECR repository**, then the first image built and pushed by hand.
4. **Security groups** `alb-sg`, `ecs-sg` and `rds-sg` in the default VPC.
5. **RDS for PostgreSQL** with the initial database name `studyroom` and a Secrets Manager–managed master password.
6. **CloudWatch log group** with 7-day retention, and the **ECS execution role** with read access to the database secret.
7. **ECS cluster** and the first **task definition** (ARM64).
8. **Target group, Application Load Balancer and listener.**
9. **ECS service** attached to the target group, with the circuit breaker enabled. At this point `GET /v3/api-docs` returned `200` through the load balancer, and creating the same booking twice returned `201` and then `422`.
10. **GitHub OIDC identity provider** and the **deploy role**. Both policies were checked with IAM Access Analyzer `validate-policy`, which reported no findings.
11. **Repository secret** and the `deploy` job in `ci.yml`.
12. **S3 bucket, export task role and export task definition.**

The trust policy is the part that is easiest to get wrong. It only lets GitHub's tokens for the `main` branch of this repository assume the role:

```json
"Condition": {
  "StringEquals": {
    "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
    "token.actions.githubusercontent.com:sub": "repo:steeven7808-creator@<owner-id>/studyroom-booking@<repo-id>:ref:refs/heads/main"
  }
}
```

## Troubleshooting from the command line

```bash
# Which identity is the CLI using?
aws sts get-caller-identity

# Follow a rolling deployment
aws ecs describe-services --cluster studyroom-cluster --services studyroom-service \
  --query 'services[0].deployments[].{rev:taskDefinition,rollout:rolloutState,running:runningCount,status:status}' --output table

# Application logs
aws logs tail /ecs/studyroom-booking --follow --log-stream-name-prefix app

# Why did GitHub fail to assume the role? The event shows the token's real `sub`.
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=AssumeRoleWithWebIdentity \
  --max-results 5 --query 'Events[].CloudTrailEvent' --output text
```

## Measured numbers

| What | Result | How |
|---|---|---|
| Image size (ARM64) | ~169 MB | `aws ecr describe-images` |
| First manual `docker push` to ECR | 10.4 s | `time`, from my laptop |
| App startup on Fargate (0.5 vCPU, 1 GB) | 43.0 s | Spring Boot log: `Started ... in 42.987 seconds` |
| Flyway: 3 migrations on a fresh RDS database | 0.265 s | Flyway log |
| `GET /v3/api-docs` through the ALB | 0.14–0.31 s over 6 requests (median ~0.19 s) | `curl -w %{time_total}` from Vancouver, one client |
| Push to live: one workflow run, tests and deploy | 5 min 12 s (run #12), 6 min 10 s (run #13) | GitHub Actions, no re-runs; the delay between `git push` and the run starting is not included |
| ↳ `build` job (44 tests) | 30 s | run #12 |
| ↳ `deploy` job | 4 min 23 s (run #12), 5 min 42 s (run #11) | job timing |
| ↳ build and push image (ARM64 runner) | 39 s (run #12), 49 s (run #11) | step timing |
| ↳ ECS rolling deploy until stable | 3 min 34 s (run #12), 4 min 40 s (run #11) | step timing |
| Requests failing during a deploy | not measured | would need continuous traffic during a rollout |
| Database export task, start to stopped | 2 min 19 s | `time aws ecs wait tasks-stopped` |
| Export file size | 1.9 KiB gzipped | `aws s3 ls` |
| Teardown: ECS service deleted until inactive | 2 min 49 s | `time aws ecs wait services-inactive` |
| Teardown: RDS instance deleted (no final snapshot) | 1 min 32 s | `time aws rds wait db-instance-deleted` |
| Throughput under load | not measured | |
| Restore from export | not tested | |

Data survives deployments. Booking `1`, created before the first automated deploy, was still returned by `GET /api/bookings/1` after ECS had replaced the task, because all state lives in RDS.

## Pitfalls and how I solved them

1. **The budget alert would never fire.** With promotional credits, net cost stays at $0. I excluded the *Credits* charge type in the budget's scope so it tracks real usage.
2. **Pasted commands lost their first character** (`ws: command not found`). AWS CLI v2 sends long output to the `less` pager, which swallowed the next pasted line. Fix: `aws configure set cli_pager ""`.
3. **Variables were empty even though I had saved them.** I appended `export` lines to an IDs file but did not re-`source` it in the open shell. I now source after every append and check values with `${#VAR}`.
4. **`--query` fails silently.** A wrong field name prints `None` instead of an error (`Role.Name` instead of `Role.RoleName`), which looks like a failure when the resource actually exists.
5. **A security group rule went missing** after a paste glitch. I now list the rules as a table after creating them, before moving on.
6. **The RDS console activity defaulted to Aurora.** I switched the engine to RDS for PostgreSQL with full configuration and set the initial database name; without one, the `studyroom` database the app connects to would not exist.
7. **`role-to-assume` was not a full ARN**, which produced `Source Account ID is needed if the Role Name is provided and not the Role Arn`. I re-copied the ARN with `printf %s "$DEPLOY_ROLE_ARN" | pbcopy`, which also avoids a trailing newline.
8. **`Not authorized to perform sts:AssumeRoleWithWebIdentity`** even though the trust policy looked right. CloudTrail's `AssumeRoleWithWebIdentity` event showed the token's actual `sub`. GitHub had used its newer format with immutable IDs (`repo:owner@<id>/repo@<id>:ref:...`) instead of `repo:owner/repo:ref:...`. I updated the trust policy to match.
9. **The export task logged `debconf: unable to initialize frontend`.** These are harmless warnings, because the container has no terminal. Setting `DEBIAN_FRONTEND=noninteractive` silences them.
10. **Deleting the target group right after the load balancer failed** with `ResourceInUse`. AWS removes the listener's link to the target group a little after the load balancer is reported deleted. Retrying a minute later worked.
11. **`--family-prefix` is not a prefix.** `aws ecs list-task-definitions --family-prefix studyroom` returned nothing, because the parameter needs the full family name. My check used the same filter, so it also looked clean. I now verify deletions with an unfiltered count, such as `--query 'length(taskDefinitionArns)'`, which should print `0`.

## Limitations and next steps

- **HTTP only.** HTTPS needs a domain and an ACM certificate on the load balancer.
- **Public subnets, no NAT** (see [Network](#network)).
- **One task**, with no autoscaling. The load balancer spans two AZs, but with a single task the app runs in only one AZ at a time.
- **Health check on `/v3/api-docs`.** Spring Boot Actuator's `/actuator/health`, which also checks the database, would be a better signal.
- **Secret rotation is not handled (not tested).** The password rotates every 7 days but is injected only when a task starts, and the pool opens new connections over time (`minimum-idle=0`), so connections after a rotation would likely fail until the task restarts. Options: force a new deployment after each rotation, read the secret at connection time (for example with the AWS Advanced JDBC Wrapper's Secrets Manager plugin), or disable rotation for a demo.
- **Infrastructure is created by hand** with the AWS CLI. Rebuilding it is manual; Terraform or AWS CDK would make it reproducible.
- **No build cache in CI**, so every image build downloads Maven dependencies again.
- **The export is manual.** It could run nightly with EventBridge Scheduler, and a prebuilt image with `pg_dump` and the AWS CLI already installed would avoid about a minute of package installation. Restore is untested.
- **Documentation-only commits also redeploy.** A `paths-ignore` filter would skip them.
- **No ECS Exec.** Shell access into a running task has not been set up.

## Cost, pausing and teardown

Approximate us-west-2 list prices while everything is running: RDS `db.t4g.micro` $0.016/h, ALB $0.0225/h plus capacity units, the Fargate task (0.5 vCPU, 1 GB, ARM64) about $0.02/h, and $0.005/h per public IPv4 address. That comes to roughly $1.9 a day, covered here by promotional credits and watched by the budget alert.

Pause (the ALB, its IP addresses and the secret keep billing; a stopped RDS instance restarts by itself after 7 days):

```bash
aws ecs update-service --cluster studyroom-cluster --service studyroom-service --desired-count 0
aws rds stop-db-instance --db-instance-identifier studyroom-db
```

Resume:

```bash
aws rds start-db-instance --db-instance-identifier studyroom-db
aws rds wait db-instance-available --db-instance-identifier studyroom-db
aws ecs update-service --cluster studyroom-cluster --service studyroom-service --desired-count 1
```

Teardown, as done on 2026-12-26, in this order:

1. ECS service: set the desired count to 0, delete the service and wait until it is inactive.
2. Load balancer, then target group. The target group cannot be deleted while a listener still uses it, so delete the load balancer first and retry if AWS still reports the target group in use.
3. RDS instance with `--skip-final-snapshot --delete-automated-backups`, so no snapshot keeps billing for storage. Its managed secret was deleted with it immediately.
4. ECR repository with `--force` (deletes the images), then the S3 bucket after emptying it.
5. Task definitions: deregister every revision, then delete them. Then the cluster and the log group.
6. IAM roles (detach managed policies and delete inline policies first), then the OIDC identity provider.
7. Security groups in reverse order of their references (`rds-sg`, `ecs-sg`, `alb-sg`), once no network interfaces use them.

A final check counted 0 load balancers, target groups, DB instances, snapshots, repositories, secrets and task definitions. The IAM user and the budget stay.

## Turning the deploy back on

1. Rebuild the infrastructure by following [One-time setup](#one-time-setup-in-the-order-i-did-it).
2. In the repository settings, under **Secrets and variables → Actions → Variables**, add `AWS_DEPLOY_ENABLED` with the value `true`.
3. The `AWS_DEPLOY_ROLE_ARN` secret still works if the deploy role is recreated with the same name in the same account. The trust policy must use GitHub's current `sub` format (see pitfall 8).
