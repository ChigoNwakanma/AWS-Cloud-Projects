# Project 01 - Static Website Hosting with S3 and CloudFront

## Overview

A static website hosted on Amazon S3 and served globally via CloudFront with HTTPS. This project covers core AWS concepts including object storage, content delivery, origin access control, and cache management.

**Live URL:** `https://your-distribution-id.cloudfront.net`

---

## Architecture

```
Browser
   |
   | HTTPS
   v
CloudFront Distribution
(Edge caching, HTTPS termination, global delivery)
   |
   | Private access only (OAC)
   v
S3 Bucket
(Static file storage - not publicly accessible)
```

---

## AWS Services Used

| Service | Purpose |
|---|---|
| Amazon S3 | Stores and serves static website files |
| Amazon CloudFront | Global CDN, HTTPS, edge caching |
| Origin Access Control (OAC) | Restricts S3 access to CloudFront only |

---

## What I Built

- Uploaded a static `index.html` file to a private S3 bucket
- Created a CloudFront distribution pointed at the S3 bucket as its origin
- Configured Origin Access Control (OAC) so the S3 bucket is not publicly accessible — only CloudFront can read from it
- Set `index.html` as the default root object so the site loads at the root URL
- Enabled HTTPS with HTTP-to-HTTPS redirect enforced at the CDN layer
- Learned how to create cache invalidations to force CloudFront to serve updated content after file changes

---

## Key Concepts Learned

**Origin Access Control (OAC)**
Secures the S3 bucket by ensuring only the CloudFront distribution can access its contents. Direct S3 URLs are blocked. This is the recommended approach over making S3 buckets public.

**Edge Caching**
CloudFront caches content at edge locations close to end users. This improves load times globally but means file updates in S3 are not immediately reflected. Cache invalidation is required to push updates.

**Cache Invalidation**
After updating a file in S3, a CloudFront invalidation (`/*`) clears the cached version at all edge locations, forcing CloudFront to fetch the latest file from S3 on the next request.

**HTTPS at the CDN Layer**
CloudFront handles SSL/TLS termination, meaning HTTPS is enforced without needing to configure certificates on the origin (S3). All HTTP requests are automatically redirected to HTTPS.

---

## Steps to Reproduce

1. Create an S3 bucket with default settings (block all public access)
2. Upload `index.html` to the bucket
3. Create a CloudFront distribution:
   - Set the S3 bucket as the origin
   - Enable Origin Access Control
   - Set viewer protocol policy to "Redirect HTTP to HTTPS"
   - Set default root object to `index.html`
4. After deployment, visit the CloudFront domain name in a browser
5. To push updates: re-upload files to S3, then create a CloudFront invalidation with path `/*`

---

## Files

```
/
└── index.html       # Static webpage served via CloudFront
```

---

## Cost

Virtually free for low-traffic test projects. Main cost drivers if scaled:

- **S3:** $0.023 per GB stored + $0.0004 per 1,000 PUT requests
- **CloudFront:** $0.0085 per GB transferred (North America/Europe)

A simple test page with minimal traffic costs fractions of a cent per month.

---

## Next Steps

- **Project 02:** Serverless contact form using API Gateway + Lambda + SES
- Add a custom domain via Route 53
- Explore S3 versioning for file history and rollback
