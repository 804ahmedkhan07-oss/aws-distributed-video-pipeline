# Security

## Lab vs. production

| Area | Learning lab | Production |
|---|---|---|
| IAM | Broad policies | Separate least-privilege role per server |
| SSH | Open rules | No open SSH; use SSM Session Manager |
| Network | Public subnet | Private subnets, load balancer in public subnets, VPC endpoints |
| Transport | HTTP | HTTPS with an ACM certificate |
| Uploads | Basic | Authentication, size limits, file validation |
| Delivery | Direct from S3 | CloudFront with Origin Access Control |
| Failures | Manual checks | Dead-letter queue, CloudWatch alarms |

## Private video playback

S3 buckets are private by default, so the browser needs an authorized way to read the HLS files.

Presigning only `playlist.m3u8` is **not enough**: the relative `.ts` segment URLs inside it carry no signature and return `403`. Either rewrite the playlist with a presigned URL for every segment, or use CloudFront with signed cookies.

## IAM templates

The files in [`infrastructure/iam`](../infrastructure/iam) are recommended least-privilege starting points. Adjust them to the API calls your application actually makes.
