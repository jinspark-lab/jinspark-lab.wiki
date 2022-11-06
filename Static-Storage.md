
# Static Resource Storage

## S3 Object Storage

 : I am using Amazon S3 as Object Storage to store static resources.
 : Stored data will be provided through CloudFront Distribution

### File Upload & Download Workflow

![Operation](https://d26rx9t37cawwe.cloudfront.net/s3_object_operation.png)

1. File Will be uploaded through Spring backend Server.

2. When backend saves file into S3 bucket, it adds randomized partition key for cardinality.

3. Stored Object will be provided through Service CloudFront URL with different resource path.
