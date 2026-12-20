# Serverless Face Recognition on AWS

A serverless Python application that processes uploaded videos, extracts frames, recognizes faces, looks up student metadata, and can upload output files to Amazon S3.

## Features

- Downloads input videos from an S3 bucket
- Extracts video frames with FFmpeg
- Detects and compares faces using `face_recognition` and `dlib`
- Queries recognized names from a bundled encoding file
- Looks up student metadata in DynamoDB
- Packages the Lambda handler in a Docker container using the AWS Lambda Runtime Interface Client

## Project Structure

- `handler.py` - AWS Lambda entry point and video-processing logic
- `workload.py` - uploads test videos to S3 and clears output objects
- `Dockerfile` - container image for the Lambda function
- `entry.sh` - chooses local Runtime Interface Emulator or AWS Lambda runtime
- `encoding` - serialized known-face encodings
- `mapping` - test video metadata mapping
- `student_data.json` - student data used by the project
- `test_cases/` - sample videos and test workloads

## Prerequisites

- Docker
- AWS account and CLI credentials
- Python 3.8
- An S3 input bucket and output bucket
- A DynamoDB table containing student metadata
- An existing face-encoding pickle file

## AWS Configuration

Before deploying, update the resource names and table access in `handler.py` and `workload.py`:

- Input bucket: `cc-ss-input-2`
- Output bucket: `cc-ss-output-2`
- DynamoDB table: `cc-project-2-student-data`

The Lambda role needs permissions for:

- `s3:GetObject` and `s3:PutObject`
- `dynamodb:GetItem`

## Build the Container

```bash
docker build -t face-recognition-lambda .
```

## Run Locally with the Lambda Runtime Interface Emulator

```bash
docker run --rm -p 9000:8080   -e AWS_ACCESS_KEY_ID="$AWS_ACCESS_KEY_ID"   -e AWS_SECRET_ACCESS_KEY="$AWS_SECRET_ACCESS_KEY"   -e AWS_DEFAULT_REGION="$AWS_DEFAULT_REGION"   face-recognition-lambda
```

Invoke the handler in another terminal:

```bash
curl -XPOST "http://localhost:9000/2015-03-31/functions/function/invocations"   -d '{"Records":[]}'
```

## Run the Workload Generator

```bash
python workload.py
```

`workload.py` uses AWS credentials and the configured S3 buckets, and it clears the configured output bucket before uploading test videos.

## Notes

The image-processing and AWS integration code contains project-specific TODOs and hard-coded resource names. The output upload and face-information export paths should be completed before the implementation is production-ready.
