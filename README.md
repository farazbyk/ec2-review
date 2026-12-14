# EC2 usage review: how to run it on any account or region

`ec2_review.py` lists EC2 instances that look unused or oversized. It only reads from AWS; it never stops, resizes or deletes anything.

## 1. What you need

- Python 3.9 or later
- AWS CLI v2 (`aws --version`)
- An AWS CLI profile for each account

To add an account, or replace an expired key:

```bash
aws configure --profile ACCOUNT_NAME
```

Check that it works. This should print the account ID you expect:

```bash
aws sts get-caller-identity --profile ACCOUNT_NAME
```

## 2. Run it

```bash
cd ~/Documents/ec2-review
```

| Goal | Command |
|---|---|
| One account, all enabled regions | `python3 ec2_review.py --profile kout` |
| One region | `python3 ec2_review.py --profile kout --region eu-west-1` |
| Several regions | `python3 ec2_review.py --profile kout --region eu-west-1 us-east-1` |
| Longer history (up to 60 days) | `python3 ec2_review.py --profile kout --days 60` |

Several accounts, one after another:

```bash
for p in allup pret kout; do python3 ec2_review.py --profile $p; done
```

Each run prints a table and saves `ec2-review-PROFILE-DATE.csv` in the current folder. Running it again on the same day replaces that file; use `--out NAME.csv` to keep both.

## 3. Read the results

| Hint | Rule | What to do |
|---|---|---|
| CHECK: MAYBE UNUSED | Average CPU under 5%, under 500 MB of traffic a day, and fewer than 1,000 successful web requests in the period | Do the checks in section 4, then stop it |
| CHECK: MAYBE OVERSIZED | Average CPU under 5% and under 10% for 95% of hours | Check memory, then move to a smaller type |
| STOPPED | Not running | Snapshot and delete it if no longer needed |
| TOO NEW | Less than 14 days of data | Review again later |
| NO DATA | Metrics missing or could not be read | Check the warnings |
| IN USE | None of the above | Leave it |

Main columns:

- **web_requests / web_ok:** all requests, and those that succeeded (2XX or 3XX). Many requests with few successes usually means bots or a broken service. If several instances share a target group, each one shows the whole group's traffic.
- **mem_max:** peak memory %. `n/a` means the CloudWatch agent is not reporting memory.
- **usd_month:** on-demand compute price for a full month, before any reserved instance or savings plan discount. It excludes disks and IP addresses. Stopped instances are not charged this amount.
- **autoscaling_group** (CSV only): if filled in, see the auto scaling warning below.

## 4. Before you stop or resize anything

The hints are a starting point, not proof. Check these first:

1. **Ask the owner.** VPN, cron, backup and bridge servers are often quiet but needed.
2. **Check traffic the script cannot see.** It counts requests through Application Load Balancers only. For servers with their own public IP, a Network Load Balancer or a Classic Load Balancer, check DNS and access logs.
3. **Check memory before downsizing.** Low CPU does not mean low memory use.
4. **Check auto scaling.** If `autoscaling_group` is filled in, stopping the instance makes AWS replace it. Change the group or Elastic Beanstalk environment instead.
5. **Check for instance store disks.** Their data is lost when the instance stops.
6. **Check the public IP.** Without an Elastic IP, the address changes after a stop and start.

Then stop the instance, wait 1–2 weeks, take a snapshot, and terminate it. Disks and Elastic IPs are still billed while it is stopped.

## 5. Permissions

The AWS managed policy `ReadOnlyAccess` is enough. For a narrower policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": [
      "ec2:DescribeInstances",
      "ec2:DescribeRegions",
      "cloudwatch:GetMetricStatistics",
      "cloudwatch:ListMetrics",
      "elasticloadbalancing:DescribeTargetGroups",
      "elasticloadbalancing:DescribeTargetHealth",
      "pricing:GetProducts"
    ],
    "Resource": "*"
  }]
}
```

## 6. Common problems

| Message | Fix |
|---|---|
| `InvalidClientTokenId` | The key was deleted, deactivated or replaced. Create a new one in IAM and run `aws configure --profile NAME` |
| `ExpiredToken` | Sign in again, for example `aws sso login --profile NAME` |
| `AccessDenied` or `UnauthorizedOperation` | Add the missing permission from section 5 |
| `The config profile (...) could not be found` | Check the name with `aws configure list-profiles` |
| `WARNING: ... lookups failed` | Results are incomplete. Fix the cause and run again before making decisions |
