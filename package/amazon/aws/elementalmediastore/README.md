# AWS Elemental MediaStore

Product package for **AWS Elemental MediaStore** in the ZeroBias catalog. AWS Elemental MediaStore was a storage service from Amazon Web Services (AWS) built for live streaming video, which needs fast and consistent reads and writes.

## Catalog notes

- AWS ended support for it in November 2025.
- AWS suggests Amazon S3 for simple live video and AWS Elemental MediaPackage for advanced needs. They have their own entries, `amazon.aws.s3` and `amazon.aws.mediapackage`.

## Key capabilities

| Capability | What it does |
|---|---|
| Live video storage | Stored live video and served it with low delay. |
| Containers | Grouped files and gave each group its own address. |
| Access policies | Controlled who could read and write in each container. |
| Lifecycle policies | Deleted files after a set time. |

## Official resources

| Resource | Link |
|---|---|
| End-of-support announcement | https://aws.amazon.com/blogs/media/support-for-aws-elemental-mediastore-ending-soon/ |

## Package

| | |
|---|---|
| npm | `@zerobias-org/product-amazon-aws-elementalmediastore` |
| Package code | `amazon.aws.elementalmediastore` |
| Files | `index.yml` (product metadata), `logo.svg` |
