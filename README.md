# Secure Static Website on AWS

A production-ready static website hosted on AWS using S3 and CloudFront 
with HTTPS enforcement and private bucket security.

## Architecture
```
User → CloudFront (HTTPS) → S3 Private Bucket
              ↑
        OAC Authentication
        (Only CloudFront can access S3)
```

## Problem Solved

Hosting a static website securely on AWS where:
- S3 bucket is completely private — never exposed to internet
- All traffic forced to HTTPS
- Content delivered globally with low latency via CloudFront CDN
- Zero server management required

## AWS Services Used

| Service | Purpose |
|---|---|
| S3 | Stores website files — private bucket |
| CloudFront | CDN — global delivery + HTTPS termination |
| OAC | Allows only CloudFront to read from S3 |
| ACM | SSL/TLS certificate for HTTPS |

## Security Features

- S3 Block Public Access enabled — bucket never publicly accessible
- Origin Access Control — only CloudFront can read S3 objects
- HTTP to HTTPS redirect enforced at CloudFront level
- No server to patch or maintain

## Live Demo

[View Live Website](https://d2ikb9ux0ny8nc.cloudfront.net)

## Deployment Steps

1. Create private S3 bucket with Block Public Access enabled
2. Upload website files to S3
3. Create CloudFront distribution with OAC
4. Configure bucket policy to allow only CloudFront access
5. Set default root object to index.html
6. Enable HTTP to HTTPS redirect

## Key Learnings

- CloudFront OAC vs legacy OAI — OAC is the modern secure approach
- Origin domain must be REST endpoint not S3 website endpoint
- Cache invalidation needed when updating content
- ACM certificates for CloudFront must be in us-east-1 region ( I did not used )

## Author

Rayyan Mudassar | AWS Solutions Architect Associate (In Progress) | ISC2 CC
