# Implementing-S3-Object-Storage-Operations-Using-AWS-CLI-from-Local-Machine

# AWS S3 Project using CLI

## Project Overview

This project demonstrates the use of the AWS Command Line Interface (CLI) to interact with Amazon S3. It covers the complete workflow of creating a bucket, uploading a file, verifying the upload, and managing storage resources.

---

## Objectives

* Understand the fundamentals of Amazon S3
* Learn to configure and use AWS CLI
* Perform file upload and retrieval operations
* Manage cloud storage resources using command line tools

---

## Tools and Technologies

* AWS CLI
* Amazon S3
* IAM (Identity and Access Management)
* Windows Command Prompt

---

## IAM User Configuration

An IAM user was created with programmatic access. The user was assigned the AmazonS3FullAccess policy to enable full interaction with S3 services. Access Key ID and Secret Access Key were generated for CLI configuration.

---

## AWS CLI Configuration

```bash
aws configure
```

Provide the following details:

* Access Key ID
* Secret Access Key
* Default region: ap-south-1
* Default output format: json

---

## Creating an S3 Bucket

```bash
aws s3 mb s3://your-unique-bucket-name --region ap-south-1
```

The bucket name must be globally unique.

---

## Uploading a File to S3

```bash
aws s3 cp your-file.txt s3://your-unique-bucket-name/
```

---

## Verifying File Upload

```bash
aws s3 ls s3://your-unique-bucket-name/
```

---

## Downloading a File

```bash
aws s3 cp s3://your-unique-bucket-name/your-file.txt .
```

---

## Deleting Resources

```bash
aws s3 rb s3://your-unique-bucket-name --force
```

This command removes the bucket along with all its contents.

---

## Conclusion

This project demonstrates how to configure AWS CLI and perform essential S3 operations such as bucket creation, file upload, verification, and deletion using command line tools.

---

## YouTube Demonstration

https://youtu.be/8x1XvlLipzo


---
