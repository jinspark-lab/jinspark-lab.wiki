
## File Uploading Issue

### The issue

File uploading in production account failed with 200 Status Code.

### Root cause

1. CloudFront settings redirect 403 to 200 for API servers.
2. File uploading would be restricted via FirewallManager managed policy.
3. The latest environment variable has not been deployed at Kubernetes.

### How to solve

1. Keep FirewallManager Policy restrict RequestBody.
2. Updating S3 Bucket.
3. Make k8s to pull the latest image from ECR.

