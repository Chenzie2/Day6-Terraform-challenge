# Day 6: Understanding and Managing Terraform State

Part of my 30 Day Terraform Challenge journey with AWS AI/ML UserGroup Kenya, Meru HashiCorp User Group, and EveOps.

## What I Built Today

Migrated Terraform state from local storage to a secure remote backend using AWS S3 and DynamoDB state locking.

## Key Concepts Covered

Terraform state is the source of truth for all deployed infrastructure. Local state breaks down in team environments because there is no shared access, no locking, and no versioning. Remote state with S3 and DynamoDB solves all three problems.

State locking prevents two engineers from running terraform apply simultaneously against the same state file. Without locking, concurrent applies corrupt state and leave infrastructure in an unknown condition.

The bootstrap problem means you cannot use Terraform to create the S3 bucket and DynamoDB table that Terraform itself needs for remote state — they must be created first in a separate configuration.

## Resources Created

S3 bucket with versioning and AES256 encryption for state storage, DynamoDB table for state locking, full ASG and ALB cluster from previous days, standalone EC2 instance for state observation labs.

## Files

`main.tf` : Full infrastructure including ASG, ALB, Target Group, Listener and EC2 instance

`variables.tf` : Input variables for region, port, instance type and server name

`backend.tf` : S3 bucket, versioning, encryption configuration and DynamoDB locking table

## How to Use
```bash
terraform init
terraform plan
terraform apply
```

Requires AWS credentials configured via `aws configure` and an existing S3 bucket and DynamoDB table for the backend.

## Author

Grace Zawadi; Software Engineer
[LinkedIn](https://www.linkedin.com/in/gracezawadi) | [Medium](https://medium.com/@gracezawadi24)

#30DayTerraformChallenge #AWSUserGroupKenya #EveOps