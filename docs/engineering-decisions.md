# Design decisions

## Why SQS?
Transcoding takes far longer than an HTTP request should. The queue keeps jobs while the worker is busy or down, and failed jobs can be retried.

## Why not process with Lambda?
A Lambda invocation is limited to 15 minutes, which long videos can exceed. An EC2 worker with FFmpeg has no such limit and shows how queue consumers work. AWS Elemental MediaConvert is the managed alternative.

## Why two S3 buckets?
- Output files can never trigger the input event again, which avoids a processing loop.
- Each bucket gets its own permissions, lifecycle rules and delivery settings.

## Why separate web and worker servers?
A heavy FFmpeg job cannot starve the web server of CPU, and each side can be sized and scaled separately.

## Why DynamoDB?
The access pattern is a simple lookup by `video_id`, with no joins.

## Why HLS?
The player fetches small segments over ordinary HTTP instead of one large file.

## Trade-offs and edge cases

| Case | Approach |
|---|---|
| The event reaches the worker before the web server writes `Queued` | Write the record before uploading, so a late write cannot overwrite a newer status |
| SQS delivers a message more than once | Make processing idempotent and use predictable output keys |
| A job runs longer than the visibility timeout | Raise the timeout or extend it while FFmpeg runs |
| A broken file fails repeatedly | Dead-letter queue and a `Failed` status |
| A single HLS rendition | Not adaptive yet; add multiple bitrates later |
