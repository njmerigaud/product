# AWS Marketplace Commerce Analytics Service

Product package for **AWS Marketplace Commerce Analytics Service** in the ZeroBias catalog. The AWS Marketplace Commerce Analytics Service, from Amazon Web Services (AWS), gives AWS Marketplace sellers data about their products and customers. It delivers the data as files to the seller's own Amazon S3 bucket.

## Catalog notes

- The service is available. AWS has deprecated some of its data sets and the operation that exports customer support data (`StartSupportDataExport`).

## Key capabilities

| Capability | What it does |
|---|---|
| Data sets | Provides data sets about sales, payments and customers. |
| File delivery | Writes each data set as a CSV file to an Amazon S3 bucket. |
| Notifications | Sends an Amazon SNS message when a file is ready. |

## Official resources

| Resource | Link |
|---|---|
| Documentation | https://docs.aws.amazon.com/marketplace/latest/userguide/commerce-analytics-service.html |
| AWS CLI reference | https://docs.aws.amazon.com/cli/latest/reference/marketplacecommerceanalytics/ |
| Seller data feeds | https://docs.aws.amazon.com/marketplace/latest/userguide/data-feed-service.html |

## Package

| | |
|---|---|
| npm | `@zerobias-org/product-amazon-aws-marketplacecommerceanalytics` |
| Package code | `amazon.aws.marketplacecommerceanalytics` |
| Files | `index.yml` (product metadata), `logo.svg` |
