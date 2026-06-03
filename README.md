# terraform-aws-s3-bucket

A simple Terraform module to create an AWS S3 bucket.

## Usage

```hcl
module "s3_bucket" {
  source      = "bofa/s3-bucket-gio-0603/aws"
  bucket_name = "my-bucket"
}
``` 