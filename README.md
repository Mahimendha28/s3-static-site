# Secure Static Website Hosting with Amazon S3 and CloudFront

A static website served through **Amazon CloudFront** from a **private Amazon S3 bucket**. The bucket is never made public. CloudFront reads the files using **Origin Access Control (OAC)**, so the only way to reach the content is through the CDN over HTTPS.

**Live demo:** https://d27b74m3yie82t.cloudfront.net/

![Architecture](screenshots/architecture.png)

## Objective

- Host a static website without making the S3 bucket public
- Deliver content globally over HTTPS with CloudFront caching
- Restrict bucket access to one specific CloudFront distribution
- Serve a custom error page instead of raw S3 errors
- Verify caching behaviour and update content with cache invalidation

## Architecture

```text
Visitor --HTTPS--> CloudFront (edge cache) --signed request (OAC)--> Private S3 bucket
                                                                       |-- index.html
                                                                       |-- error.html
                                                                       '-- css / js / images
```

| Component | Purpose |
|---|---|
| Amazon S3 | Stores the website files. Block Public Access is ON. |
| Amazon CloudFront | CDN: HTTPS, edge caching, custom error pages |
| Origin Access Control (OAC) | CloudFront signs its requests to S3 (SigV4) |
| S3 bucket policy | Allows `s3:GetObject` only from this CloudFront distribution |

**Region:** ap-south-1 (Mumbai) for the bucket. CloudFront is global.

## Configuration summary

| Setting | Value |
|---|---|
| Bucket access | Private, Block Public Access enabled |
| S3 static website hosting | Disabled (CloudFront uses the S3 REST endpoint) |
| CloudFront origin type | S3 with Origin Access Control |
| Default root object | `index.html` |
| Viewer protocol | HTTPS |
| Price class | Use all edge locations |
| Custom error responses | 403 and 404 return `/error.html` |
| Plan | CloudFront free plan |

## Implementation steps

### 1. Create the S3 bucket
- Created a bucket and uploaded `index.html`, `error.html` and the site assets
- Left **Block Public Access** enabled
- Did **not** enable static website hosting

### 2. Create the CloudFront distribution
- Origin: the bucket's S3 REST endpoint
- Origin access: **Origin access control settings (recommended)**
- Default root object: `index.html`
- Redirect HTTP to HTTPS

### 3. Apply the bucket policy
CloudFront generates the policy. It allows the CloudFront service principal to read objects, but only when the request comes from this distribution:

```json
{
  "Version": "2008-10-17",
  "Id": "PolicyForCloudFrontPrivateContent",
  "Statement": [
    {
      "Sid": "AllowCloudFrontServicePrincipal",
      "Effect": "Allow",
      "Principal": { "Service": "cloudfront.amazonaws.com" },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::mahi-devops-demo-bucket/*",
      "Condition": {
        "StringEquals": {
          "AWS:SourceArn": "arn:aws:cloudfront::<ACCOUNT_ID>:distribution/<DISTRIBUTION_ID>"
        }
      }
    }
  ]
}
```

The `AWS:SourceArn` condition prevents the confused-deputy problem: another CloudFront distribution, even in another account, cannot read this bucket.

### 4. Configure custom error responses
Under **CloudFront > Error pages**, created responses for **403** and **404** that return `/error.html` with HTTP status 404.

### 5. Verify
- The site loads through the CloudFront URL
- Direct S3 access returns `AccessDenied`
- A non-existent path shows the custom 404 page
- Repeated requests are served from the edge cache

## Why OAC instead of OAI

Origin Access Identity (OAI) is the legacy method. OAC is the current recommendation because it:

- Uses the CloudFront **service principal** and a `SourceArn` condition instead of a special canonical user
- Signs requests with **SigV4**
- Supports SSE-KMS encrypted buckets and all AWS Regions
- Supports PUT and DELETE for dynamic content use cases

## Problems found and fixed

| Symptom | Root cause | Fix |
|---|---|---|
| Visiting `/abc` showed a raw XML `AccessDenied` instead of my error page | With OAC and no `s3:ListBucket` permission, S3 returns **403** (not 404) for missing keys, and CloudFront passed it through | Added CloudFront custom error responses for **403 and 404** pointing to `/error.html` |
| An S3 website-endpoint URL showed "403 Forbidden" with a custom error document message | Static website hosting was enabled on the bucket, but OAC only works with the REST endpoint | Disabled static website hosting and tested with the REST endpoint instead |
| Two `curl -I` requests both showed `Miss from cloudfront` | Requests reached different cache servers at the same edge location | Repeated the request until the object was cached, then confirmed `Hit` with an `Age` header |
| Bucket policy contained an old distribution ID | Policy was edited while recreating the distribution | Removed the stale statement so only the current distribution has access |

## CDN caching and invalidation

CloudFront keeps copies of objects at edge locations. If a file changes in S3, visitors can keep receiving the cached copy until its TTL expires.

**Proof of caching:** two requests show `X-Cache: Hit from cloudfront`, and the `Age` header increases between them.

![Cache hit headers](screenshots/cache-hit-headers.png)

**Invalidate after updating the site:**

```bash
# Upload changed files
aws s3 sync ./site s3://mahi-devops-demo-bucket --delete

# Invalidate only what changed
aws cloudfront create-invalidation \
  --distribution-id <DISTRIBUTION_ID> \
  --paths "/index.html"

# Or invalidate everything
aws cloudfront create-invalidation \
  --distribution-id <DISTRIBUTION_ID> \
  --paths "/*"
```

Invalidate specific paths when possible. `/*` is simpler but usually unnecessary. A file path that changes on every deploy (versioned filenames) avoids the need for invalidation.

## Screenshots

### Website served through CloudFront
![Live website](screenshots/website-live.png)

### Direct S3 access is denied
Requests that bypass CloudFront return `AccessDenied`. The bucket stays private.

![S3 access denied](screenshots/s3-access-denied.png)

### Custom error page
A non-existent path (`/abv`) returns the custom 404 page served from `error.html`.

![Custom 404 page](screenshots/custom-404-page.png)

### CloudFront distribution and origin
The origin is an S3 bucket with an Origin Access Control attached.

![CloudFront distribution](screenshots/cloudfront-distribution.png)
![CloudFront origins](screenshots/cloudfront-origins.png)

## Cost

- CloudFront is on the free plan ($0/month for this traffic level)
- S3 storage for a small static site costs a few cents per month at most
- No NAT gateways, load balancers or servers are involved

## Key learnings

- Keeping S3 private and delivering through CloudFront with OAC
- Writing bucket policies scoped with `AWS:SourceArn`
- Difference between the S3 REST endpoint and the website endpoint
- Why OAC buckets return 403 for missing objects, and how to handle it with custom error responses
- Reading `X-Cache`, `Age` and `Via` headers to verify caching
- Invalidation strategy and its trade-offs

## Next steps

- Provision everything with **Terraform** (bucket, distribution, OAC, policy)
- Deploy automatically with **GitHub Actions** using OIDC: `s3 sync`, then invalidation
- Add a custom domain with an **ACM** certificate

## Author

**Mahi Mendha**
GitHub: [Mahimendha28](https://github.com/Mahimendha28)

**Technologies:** Amazon S3 | Amazon CloudFront | Origin Access Control | S3 Bucket Policy | CDN | HTTPS
