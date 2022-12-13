
# What is Sharables?

Sharables is the content can be shared to others. When end-users access to this Sharable, they don't need to be authenticated to use the content.

## What is content Link?

Content Link is the Link allows end-users can access to the Sharable. ContentLink is based on Main Lab URL and Hash Path variable.

Only authorized users from main lab can make content link for their profile & userapp.

## What is Content

### Profile

This is the sharable Resume document that is published by Authorized User. It describes their UserProfile as Resume format.

### UserApp

This is the set of UserApp which Authorized users published on their main lab. This must include its URL to share it as content.

## How it works

### Architecture

![Arch](https://d26rx9t37cawwe.cloudfront.net/sharable_content_arch.png)

* Frontend is always based on Lab S3 Bucket. It is serverless and optimized way to serve static web pages without changing domain name.
* Content creation is allowed through MainLab API.
* Frontend call API responses from separate Service API.

### Workflow

- When Authorized Users create content link in the main lab, content Id and content URL will be stored into another database.

- When end-users access to the sharable URL, Content Router Service redirects end-user's traffic to the actual URL.
