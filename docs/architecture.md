# Architecture

![Architecture diagram](../https://github.com/804ahmedkhan07-oss/aws-distributed-video-pipeline/blob/main/docs/architecture.png)

## Components

| Component | Responsibility |
|---|---|
| Web server (EC2 + Flask) | Accepts uploads, stores the source file, creates the video record |
| IAM role (instance profile) | Gives both EC2 instances temporary credentials for S3, SQS and DynamoDB |
| Input bucket | Holds raw MP4 files and publishes `ObjectCreated` events |
| `VideoQueue` (SQS) | Holds jobs until the worker is ready |
| Worker (EC2 + Python + FFmpeg) | Transcodes to HLS, uploads output, updates status |
| Output bucket | Holds the playlist and segments |
| `VideoCatalog` (DynamoDB) | One item per video, partition key `video_id` |

S3, SQS and DynamoDB are regional managed services, so they sit outside the VPC. Only the EC2 instances run inside the public subnet.

## Request lifecycle

```mermaid
sequenceDiagram
    actor U as User
    participant W as Web server
    participant I as Input S3
    participant D as DynamoDB
    participant Q as SQS
    participant K as Worker
    participant O as Output S3
    U->>W: Upload MP4
    W->>I: Store raw file
    W->>D: Save record (Queued)
    I-->>Q: ObjectCreated event
    K->>Q: Poll for job
    Q-->>K: Message
    K->>D: Set Processing
    K->>I: Download source
    K->>K: FFmpeg to HLS
    K->>O: Upload .m3u8 and .ts
    K->>D: Set Ready
    K->>Q: Delete message
    U->>O: Stream HLS
```

## Status lifecycle

`Queued` → `Processing` → `Ready`
