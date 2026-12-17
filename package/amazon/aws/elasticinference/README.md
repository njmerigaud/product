# Amazon Elastic Inference

Product package for **Amazon Elastic Inference** in the ZeroBias catalog. Amazon Elastic Inference was a service from Amazon Web Services (AWS) that attached GPU-powered acceleration to Amazon EC2 instances, Amazon SageMaker instances and Amazon ECS tasks. It lowered the cost of running deep learning models.

## Catalog notes

- AWS closed it to new customers on April 15, 2023. It is no longer available.
- AWS suggests other hardware for running models, such as AWS Inferentia.

## Key capabilities

| Capability | What it does |
|---|---|
| Attached acceleration | Added GPU acceleration to instances and tasks that had none. |
| Separate sizing | Let customers choose the amount of acceleration apart from CPU and memory. |
| Frameworks | Supported TensorFlow, Apache MXNet, PyTorch and ONNX models. |

## Official resources

| Resource | Link |
|---|---|
| Model deployment in Amazon SageMaker AI | https://docs.aws.amazon.com/sagemaker/latest/dg/deploy-model.html |
| Launch announcement (2018) | https://aws.amazon.com/blogs/aws/amazon-elastic-inference-gpu-powered-deep-learning-inference-acceleration/ |

## Package

| | |
|---|---|
| npm | `@zerobias-org/product-amazon-aws-elasticinference` |
| Package code | `amazon.aws.elasticinference` |
| Files | `index.yml` (product metadata), `logo.svg` |
