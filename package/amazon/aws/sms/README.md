# AWS Server Migration Service

Product package for **AWS Server Migration Service** in the ZeroBias catalog. AWS Server Migration Service (AWS SMS) was a service from Amazon Web Services (AWS) that moved servers to AWS. It copied running servers and turned them into Amazon Machine Images (AMIs).

## Catalog notes

- AWS stopped accepting new migration jobs in 2022. AWS's list of closed services gives April 1, 2023 as the end of support.
- AWS Application Migration Service, now called AWS Transform MGN, replaced it. It has its own entry, `amazon.aws.applicationmigrationservice`.

## Key capabilities

| Capability | What it does |
|---|---|
| Server replication | Copied running servers to AWS and kept the copies up to date. |
| Image creation | Created an Amazon Machine Image from each copied server. |
| Application migration | Grouped the servers of an application and started them together. |

## Official resources

| Resource | Link |
|---|---|
| AWS Transform MGN documentation | https://docs.aws.amazon.com/mgn/latest/ug/what-is-mgn.html |
| AWS services that have closed | https://docs.aws.amazon.com/general/latest/gr/full_shutdown_services.html |

## Package

| | |
|---|---|
| npm | `@zerobias-org/product-amazon-aws-sms` |
| Package code | `amazon.aws.sms` |
| Files | `index.yml` (product metadata), `logo.svg` |
