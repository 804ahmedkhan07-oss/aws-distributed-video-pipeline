# Troubleshooting

Common failure modes for this architecture.

| Symptom | Check |
|---|---|
| Status stays `Queued` | Is the worker running? Are messages visible in the queue? |
| No messages in SQS | Queue access policy must allow S3; check the bucket notification and any prefix or suffix filter |
| Worker crashes on its first message | S3 sends an `s3:TestEvent` with no `Records`; skip and delete it |
| `NoSuchKey` for names with spaces | Decode the event key with `urllib.parse.unquote_plus` |
| Same video processed twice | Visibility timeout is shorter than the job, or the message is not deleted after success |
| `AccessDenied` | Compare the instance role policy with the denied action in the error |
| `NoCredentialsError` | Instance profile is not attached to the EC2 instance |
| `ffmpeg: not found` | Install FFmpeg on the worker |
| Playlist loads, segments return `403` | See private playback in [security.md](security.md) |
| CORS error in the browser | Apply the CORS rules to the output bucket with the exact web origin |
| Player downloads the file instead of playing | Set `Content-Type`: `application/vnd.apple.mpegurl` for `.m3u8`, `video/mp2t` for `.ts` |
| No playback in some browsers | Use `hls.js` where native HLS is not supported |
