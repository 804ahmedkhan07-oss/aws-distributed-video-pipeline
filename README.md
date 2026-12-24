<div align="center">

# Event-Driven Video Processing & HLS Streaming Platform

**Upload an MP4, transcode it asynchronously on AWS, and stream it as HLS.**

![AWS](https://img.shields.io/badge/AWS-EC2%20%7C%20S3%20%7C%20SQS%20%7C%20DynamoDB-232F3E)
![Python](https://img.shields.io/badge/Python-Flask-3776AB?logo=python&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-HLS-007808?logo=ffmpeg&logoColor=white)
![Project](https://img.shields.io/badge/Type-Learning%20Project-FF9900)

[Architecture](docs/architecture.md) · [Deployment](docs/deployment.md) · [Design decisions](docs/engineering-decisions.md) · [Security](docs/security.md) · [Troubleshooting](docs/troubleshooting.md)

</div>

## Overview

Video transcoding is slow and CPU-heavy, so it should not run inside a web request. In this project the web server only accepts the upload. A separate worker does the processing, and **Amazon SQS** connects the two.

## Architecture

![Architecture diagram](https://github.com/804ahmedkhan07-oss/aws-distributed-video-pipeline/blob/main/docs/architecture.png)

## How it works

| Step | What happens |
|:---:|---|
| 1 | The user uploads an MP4 to the Flask web server on EC2 |
| 2 | The web server stores the raw file in the input S3 bucket |
| 3 | It saves the video record in DynamoDB with status `Queued` |
| 4 | S3 sends an `ObjectCreated` event to `VideoQueue` |
| 5 | The worker EC2 instance polls the queue |
| 6 | The worker downloads the source video |
| 7 | FFmpeg converts it to HLS (`.m3u8` + `.ts`), which is uploaded to the output bucket |
| 8 | The status moves from `Processing` to `Ready` |
| 9 | The browser plays the HLS stream |

## AWS services

| Service | Role |
|---|---|
| Amazon EC2 | Runs the web server and the worker as separate instances |
| Amazon S3 | Stores source videos and HLS output in separate buckets |
| Amazon SQS | Buffers processing jobs and decouples upload from transcoding |
| Amazon DynamoDB | Tracks each video and its status (`video_id` partition key) |
| AWS IAM | Gives EC2 temporary credentials through an instance role |

## Engineering highlights

- **Decoupled:** uploads can be accepted while the worker is busy or restarting.
- **Event-driven:** S3 creates the job; the web server never calls the worker.
- **No stored access keys:** EC2 uses an IAM instance role.
- **Independent scaling path:** more workers can consume the same queue.

## Repository structure

```text
├── architecture/      Architecture diagram
├── docs/              Architecture, deployment, decisions, security, troubleshooting
└── infrastructure/    IAM and S3 configuration templates
```

> Application source code is not included in this version yet.

## Getting started

Follow the [deployment guide](docs/deployment.md) to create the AWS resources.

## Lab vs. production

This is a **learning project**, not a production deployment. It uses a public subnet and simplified access rules. The [security notes](docs/security.md) explain what should change for production.

## Roadmap

- [ ] Dead-letter queue and a `Failed` status
- [ ] Least-privilege IAM, one role per server
- [ ] CloudFront with Origin Access Control for private playback
- [ ] Private subnets and HTTPS behind a load balancer
- [ ] CloudWatch alarms and worker Auto Scaling based on queue depth
- [ ] Multiple renditions for adaptive bitrate streaming

~ AHMED MATEEN KHAN , https://www.linkedin.com/in/ahmed-mateen-khan-7148613a4/
