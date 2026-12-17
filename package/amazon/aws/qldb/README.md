# Amazon Quantum Ledger Database

Product package for **Amazon Quantum Ledger Database** in the ZeroBias catalog. Amazon Quantum Ledger Database (Amazon QLDB) was a managed ledger database from Amazon Web Services (AWS). It kept a complete history of every change, which could be verified but not altered.

## Catalog notes

- AWS ended support for it on July 31, 2025.
- AWS suggested Amazon Aurora PostgreSQL as a replacement.

## Key capabilities

| Capability | What it does |
|---|---|
| Ledgers | Created and managed ledger databases. |
| Journal | Recorded every change in order, without overwriting anything. |
| Verification | Proved that the data had not been altered. |
| Export and streams | Copied the journal to Amazon S3 or sent it to Amazon Kinesis. |

## Official resources

| Resource | Link |
|---|---|
| AWS services that have closed | https://docs.aws.amazon.com/general/latest/gr/full_shutdown_services.html |

## Package

| | |
|---|---|
| npm | `@zerobias-org/product-amazon-aws-qldb` |
| Package code | `amazon.aws.qldb` |
| Files | `index.yml` (product metadata), `logo.svg` |
