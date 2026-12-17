# AWS App Mesh

Product package for **AWS App Mesh** in the ZeroBias catalog. AWS App Mesh was a service mesh from Amazon Web Services (AWS). It monitored and controlled the traffic between services that ran on Amazon ECS, Amazon EKS, AWS Fargate and Amazon EC2.

## Catalog notes

- AWS ended support for it on September 30, 2026.
- For services on Amazon ECS, AWS suggests Amazon ECS Service Connect.

## Key capabilities

| Capability | What it does |
|---|---|
| Traffic control | Routed requests between services and between versions of a service. |
| Monitoring | Sent metrics, logs and traces of the traffic between services. |
| Encryption | Encrypted the traffic between services with TLS. |
| Envoy proxy | Ran the open-source Envoy proxy next to each service. |

## Official resources

| Resource | Link |
|---|---|
| Overview | https://docs.aws.amazon.com/app-mesh/latest/userguide/what-is-app-mesh.html |
| Migration to Amazon ECS Service Connect | https://aws.amazon.com/blogs/containers/migrating-from-aws-app-mesh-to-amazon-ecs-service-connect/ |

## Package

| | |
|---|---|
| npm | `@zerobias-org/product-amazon-aws-appmesh` |
| Package code | `amazon.aws.appmesh` |
| Files | `index.yml` (product metadata), `logo.svg` |
