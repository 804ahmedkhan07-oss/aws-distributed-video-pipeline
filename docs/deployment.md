# Deployment

Requirements: an AWS account and a configured AWS CLI. Run the commands from the repository root in one shell session. AWS resources may incur charges.

## 1. Variables and templates

```bash
export AWS_REGION=us-east-1
export AWS_DEFAULT_REGION=$AWS_REGION
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export INPUT_BUCKET=video-input-$ACCOUNT_ID
export OUTPUT_BUCKET=video-output-$ACCOUNT_ID

mkdir -p build
for f in infrastructure/iam/*.json infrastructure/s3/*.json; do
  sed -e "s/<REGION>/$AWS_REGION/g" -e "s/<ACCOUNT_ID>/$ACCOUNT_ID/g" \
      -e "s/<INPUT_BUCKET>/$INPUT_BUCKET/g" -e "s/<OUTPUT_BUCKET>/$OUTPUT_BUCKET/g" \
      "$f" > "build/$(basename "$f")"
done
```

## 2. Storage, table and queue

```bash
aws s3 mb s3://$INPUT_BUCKET
aws s3 mb s3://$OUTPUT_BUCKET

aws dynamodb create-table --table-name VideoCatalog \
  --attribute-definitions AttributeName=video_id,AttributeType=S \
  --key-schema AttributeName=video_id,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST

export QUEUE_URL=$(aws sqs create-queue --queue-name VideoQueue \
  --attributes VisibilityTimeout=900 --query QueueUrl --output text)
```

## 3. Connect S3 to SQS

The queue policy must exist before the bucket notification is created.

```bash
python3 -c 'import json;print(json.dumps({"Policy":open("build/sqs-queue-policy.json").read()}))' > build/queue-attributes.json
aws sqs set-queue-attributes --queue-url $QUEUE_URL --attributes file://build/queue-attributes.json
aws s3api put-bucket-notification-configuration --bucket $INPUT_BUCKET \
  --notification-configuration file://build/notification.json
```

## 4. IAM roles

The lab shares one instance role across both servers. This guide creates two separate roles, which is the recommended setup.

```bash
for role in web worker; do
  aws iam create-role --role-name video-$role-role \
    --assume-role-policy-document file://build/ec2-trust-policy.json
  aws iam put-role-policy --role-name video-$role-role --policy-name video-$role \
    --policy-document file://build/$role-role-policy.json
  aws iam create-instance-profile --instance-profile-name video-$role-role
  aws iam add-role-to-instance-profile --instance-profile-name video-$role-role \
    --role-name video-$role-role
done
```

## 5. EC2 instances

Launch two Ubuntu instances and attach the matching instance profile to each.

- Web: allow the app port and SSH from your IP only.
- Worker: no inbound access except SSH from your IP.

```bash
sudo apt update && sudo apt install -y python3-venv git
sudo apt install -y ffmpeg                 # worker only
python3 -m venv venv && source venv/bin/activate
pip install boto3 flask                    # flask is needed on the web server only
```

Copy your application code to each instance, set the bucket, queue, table and region values, then start it.

Example HLS conversion run by a worker:

```bash
ffmpeg -i input.mp4 -c:v libx264 -c:a aac -hls_time 10 \
  -hls_playlist_type vod -hls_segment_filename 'segment_%03d.ts' playlist.m3u8
```

## 6. CORS for browser playback

```bash
export WEB_ORIGIN=http://YOUR_WEB_SERVER_IP:5000
sed -i "s|<WEB_ORIGIN>|$WEB_ORIGIN|g" build/cors.json
aws s3api put-bucket-cors --bucket $OUTPUT_BUCKET --cors-configuration file://build/cors.json
```

CORS does not grant read access. See [private video playback](security.md#private-video-playback).

## 7. Clean up

```bash
aws s3 rb s3://$INPUT_BUCKET --force
aws s3 rb s3://$OUTPUT_BUCKET --force
aws sqs delete-queue --queue-url $QUEUE_URL
aws dynamodb delete-table --table-name VideoCatalog
```

Also terminate both EC2 instances and delete the IAM roles and instance profiles.
