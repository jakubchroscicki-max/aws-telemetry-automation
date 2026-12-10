# Evri Interview Prep: aws-telemetry-automation

Assumed role: **Cloud / DevOps Engineer** (junior to mid level). Change the angle if the role is different.

---

## 1. The 60–90 second project pitch

> "I built a small AWS environment entirely with Infrastructure as Code, deployed by a GitHub Actions pipeline on every push to `main`. It's split into separate CloudFormation stacks: a network stack with a VPC, a public subnet and a private subnet across two availability zones; a PostgreSQL 16 RDS tier on Graviton (`db.t4g.micro`), encrypted at rest and reachable only on port 5432 from inside the VPC; an EC2 app tier on ARM64 that pulls the latest Amazon Linux AMI from SSM Parameter Store; a Lambda function; and an AWS Budgets guardrail. The stacks share IDs through CloudFormation exports and `Fn::ImportValue`, so the network is defined once and reused.
>
> Cost was a hard constraint, so I tore stacks down as soon as I'd verified them and set a budget alert. Along the way I hit and fixed real deployment failures: a stack stuck in `ROLLBACK_COMPLETE`, an RDS engine version AWS had retired, and a backup default that broke my cost limits. Those taught me more than the parts that worked first time."

Keep it short, then let them ask questions. Don't call it "banking" or "production": it's a learning project, and saying that plainly comes across as more credible.

---

## 2. STAR stories (from your real incidents)

### A. Stack stuck in `ROLLBACK_COMPLETE`
- **Situation:** The first deploy of the database stack failed because of an authentication error.
- **Task:** Get the pipeline deploying again.
- **Action:** Found out that a stack which fails on *create* ends in `ROLLBACK_COMPLETE` and can't be updated, only deleted. Deleted it with `aws cloudformation delete-stack`, waited for the delete to finish, then re-ran the pipeline.
- **Result:** Clean deploy. **Lesson:** to avoid this, check credentials and templates before deploying (`validate-template`, cfn-lint, change sets). With `aws cloudformation deploy` you can also use `--disable-rollback` while debugging.

### B. RDS engine version `16.1` rejected (HTTP 400)
- **Action:** Ran `aws rds describe-db-engine-versions --engine postgres` (or read the error) and found that 16.1 was no longer offered in eu-north-1. Changed the template to the major version `'16'`.
- **Trade-off to mention:** pinning only the major version is convenient, but it means two deploys can end up on different minor versions. In a real team you'd pin an exact supported minor version and upgrade on purpose, or turn on `AutoMinorVersionUpgrade` inside a maintenance window.

### C. Backup retention vs cost
- **Action:** Set `BackupRetentionPeriod: 0` to stay within Free Tier.
- **Be honest:** this is right for a throwaway lab and **wrong for production**. Say what you'd do for real: 7–35 days of automated backups, `DeletionProtection: true`, Multi-AZ, and a `DeletionPolicy: Snapshot` on the DB resource.

### D. FinOps / cost guardrail
- AWS Budgets at $1/month with an 80% alert, plus tearing stacks down after verification. Connects to Evri: at their scale, cost visibility (tagging, budgets, rightsizing, Graviton) matters.

---

## 3. Weak spots an interviewer may spot in this repo, and your answers

The repo is **public**. Assume they'll open it. Know these before they ask, and if you have time, fix them before the interview (see section 6).

| What they'll see | What to say / what the fix is |
|---|---|
| **Hard-coded DB password** in `database-stack.yaml` (`MasterUserPassword`) | "That was a mistake. The stack is deleted so it was never live, but the right pattern is `ManageMasterUserPassword: true` (RDS stores it in Secrets Manager) or a `{{resolve:secretsmanager:...}}` dynamic reference. Since it's in git history, I'd treat it as compromised." |
| **Long-lived AWS access keys** in GitHub secrets | "Next step is GitHub OIDC: an IAM role that the workflow assumes with `role-to-assume`, so there are no static keys and credentials expire automatically." |
| **`git push --force` to main** written in the README | "Fine on a solo repo, but in a team I'd use branch protection, PRs, required checks, and never force-push shared branches." |
| **App security group open on 443 to `0.0.0.0/0`**, EC2 sitting in the public subnet | "In a real setup the instance goes in a private subnet behind an ALB. Only the ALB is public, and it uses AWS WAF and an ACM certificate." |
| **DB subnet group includes the public subnet** | "RDS needs subnets in two AZs, so I used the public subnet as the second one. The proper fix is a second *private* subnet in another AZ." |
| **No route table** for the public subnet in `network-stack.yaml` (README says it's there) | Add a `RouteTable`, a `0.0.0.0/0 → IGW` route and a `SubnetRouteTableAssociation`. Without these the subnet isn't actually public. |
| **Pipeline deploys straight to "prod" on every push**, with no tests | "I'd add cfn-lint and checkov on PRs, create change sets for review, and use separate dev and prod stages with a manual approval step." |
| Lambda uses `LabRole`, the role provided by the AWS Academy lab | "That's a sandbox limitation. Normally each function gets its own least-privilege IAM role." |
| `matrix.py` "SLA monitor" probes `127.0.0.1` | "It's a TCP reachability check I wrote to learn sockets. In AWS I'd use CloudWatch alarms, RDS Enhanced Monitoring, or a CloudWatch Synthetics canary." |
| Clutter: `install.ps1` (actually a saved AWS HTML page, 500 KB), `.log`, `.xlsx`, Polish logbook, `twoj_mail@example.com` | Clean it up or add a `.gitignore`. A tidy repo shows good engineering habits. |
| Names like "Bank-Prod", "BANK-LIVE", "Enterprise" | Tone it down. It's a lab project, and calling it production can backfire when they ask follow-up questions. |

Admitting these yourself, and knowing the fix, scores better than defending them.

---

## 4. Likely questions and short answers

**AWS / networking**
- *Public vs private subnet?* A public subnet's route table has a route to an Internet Gateway. A private subnet doesn't, and it gets outbound access through a NAT Gateway (or VPC endpoints).
- *Security Group vs NACL?* SGs are stateful, work per ENI and only have allow rules. NACLs are stateless, work per subnet, have allow and deny rules, and are evaluated in order by rule number.
- *How would you make this highly available?* Multi-AZ RDS, an ALB plus an Auto Scaling Group spread across at least 2 AZs, subnets in every AZ you use, and health checks.
- *Why Graviton?* Better price and performance for most Linux workloads (AWS says up to ~40%). Check that your dependencies support ARM64.

**IaC / CloudFormation**
- *What's a change set?* A preview of what CloudFormation will create, change or replace before you apply it. Look out for *replacements* on stateful resources.
- *Exports/ImportValue trade-off?* They make cross-stack wiring simple, but you can't delete or change an export while another stack imports it. Alternatives are SSM parameters or nested stacks.
- *Drift?* Someone changes a resource by hand. Find it with `detect-stack-drift`. The fix is to keep the console read-only and make every change through the pipeline.
- *CloudFormation vs Terraform?* CFN is native to AWS and manages state for you. Terraform works across clouds, keeps an explicit state file, and has a large module ecosystem. Many logistics companies use Terraform, so say you're happy to use either.

**CI/CD**
- *How would you secure the pipeline?* OIDC instead of static keys, least-privilege deploy role, branch protection, required reviews, pinned action versions, secret scanning.
- *How would you roll back?* CloudFormation rolls back automatically when an update fails. For apps, use blue/green or canary deployments (CodeDeploy, Lambda aliases with weighted traffic) and keep the previous artifact so you can redeploy it.

**Ops / monitoring (important for a delivery company)**
- *A parcel-tracking API is slow. How do you troubleshoot?* Find out how widespread it is → check dashboards (latency p95/p99, error rate, saturation) → look at recent deploys and changes → trace where the time goes (X-Ray or OpenTelemetry) → check the DB (connections, slow queries, CPU, IOPS) → mitigate first (roll back or scale out), then find the root cause and write a blameless postmortem.
- *What would you alert on?* Symptoms users notice, not just CPU: error rate, latency against an SLO, queue backlog age, failed scan-event ingestion.

---

## 5. Connect it to Evri

Evri is one of the UK's largest parcel delivery companies (formerly Hermes UK). **Check recent news before the interview** (ownership, acquisitions, peak-season volumes, tech or engineering blog posts) so you can mention something current.

Ways to link your project to their business:
- **Tracking events are telemetry.** Every parcel scan at a hub, in a van or at a ParcelShop is an event. Your "telemetry ingestion" idea fits directly: something like API Gateway → Lambda/Kinesis/SQS → store → customer tracking page.
- **Peak season (Black Friday → Christmas).** Traffic spikes hard. Talk about autoscaling, queues to absorb bursts, load testing, and freezing changes during peak.
- **Cost at scale.** Your FinOps habits (budgets, Graviton, tearing down unused resources, tagging) are worth more at their volume.
- **Reliability.** Customers notice straight away when tracking is wrong, so mention SLOs, alerting and incident response.

---

## 6. Optional quick fixes before the interview (≈1 hour)

1. Replace `MasterUserPassword` with `ManageMasterUserPassword: true`.
2. Add the public route table, IGW route and subnet association to `network-stack.yaml`, plus a second private subnet for RDS.
3. Switch the workflow to OIDC (`permissions: id-token: write` + `role-to-assume`), if your AWS account allows it. AWS Academy accounts usually don't.
4. Add a `cfn-lint` step that runs on pull requests.
5. Delete or `.gitignore` `install.ps1`, `network_telemetry.log`, the `.xlsx` and the Polish-only files. Remove "Bank-Prod" naming and the `--force` push advice from the README.
6. Add a short **"What I'd do differently in production"** section to the README. Interviewers like seeing this.

---

## 7. Questions to ask them

- What does the cloud estate look like: AWS, multi-cloud, how much is on-prem?
- Terraform or CloudFormation? How are deployments promoted between environments?
- How does the team get ready for peak season?
- What does on-call look like, and how do you run incident reviews?
- What would a successful first 90 days look like in this role?
