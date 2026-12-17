# Amazon RDS Performance Insights

Product package for **Amazon RDS Performance Insights** in the ZeroBias catalog. Amazon RDS Performance Insights is a feature from Amazon Web Services (AWS) that shows how busy an Amazon RDS or Amazon Aurora database is, and why. This entry covers its API.

## Catalog notes

- AWS ended Performance Insights on July 31, 2026 and moved its users to Amazon CloudWatch Database Insights. AWS still publishes the API reference.
- Amazon CloudWatch has its own entry, `amazon.aws.cloudwatch`.

## Key capabilities

| Capability | What it does |
|---|---|
| Database load | Shows how much work a database is doing over time. |
| Load by cause | Splits the load by SQL statement, wait event, user or host. |

## Official resources

| Resource | Link |
|---|---|
| API reference | https://docs.aws.amazon.com/performance-insights/latest/APIReference/Welcome.html |
| CloudWatch Database Insights documentation | https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Database-Insights.html |

## Package

| | |
|---|---|
| npm | `@zerobias-org/product-amazon-aws-rdsperformanceinsights` |
| Package code | `amazon.aws.rdsperformanceinsights` |
| Files | `index.yml` (product metadata), `logo.svg` |
