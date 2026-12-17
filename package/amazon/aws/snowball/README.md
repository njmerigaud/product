# AWS Snowball

Product package for **AWS Snowball** in the ZeroBias catalog. AWS Snowball is a service from Amazon Web Services (AWS) that ships devices, called Snowball Edge, with their own storage and computing power. Customers use them to move large amounts of data to and from AWS and to run workloads in remote places.

## Catalog notes

- It is closed to new customers. AWS's end-of-support date for all commercial Regions is December 31, 2026. AWS GovCloud (US) and ADC Region customers with active jobs are not affected.
- AWS suggests AWS DataSync for online transfers, AWS Data Transfer Terminal for physical transfers and AWS Outposts for computing outside AWS.

## Key capabilities

| Capability | What it does |
|---|---|
| Data transfer | Moves data between a customer's site and Amazon S3 on a shipped device. |
| Local computing | Runs Amazon EC2 instances on the device. |
| Encryption | Encrypts the data on the device with keys from AWS KMS. |
| Job tracking | Shows the status of each job and shipment. |

## Official resources

| Resource | Link |
|---|---|
| Product page | https://aws.amazon.com/snowball/ |
| Availability change | https://docs.aws.amazon.com/snowball/latest/developer-guide/snowball-edge-availability-change.html |

## Package

| | |
|---|---|
| npm | `@zerobias-org/product-amazon-aws-snowball` |
| Package code | `amazon.aws.snowball` |
| Files | `index.yml` (product metadata), `logo.svg` |
