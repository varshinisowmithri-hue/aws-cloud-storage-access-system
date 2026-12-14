# AWS Cloud Storage System — Architecture

## Architecture Overview

This project uses Amazon S3 as a private cloud storage service.

## Architecture Flow

User → Amazon S3 Bucket → Documents Folder → Stored Object

## Components

1. **User:** Uploads and manages project files.
2. **Amazon S3 Bucket:** Provides cloud-based object storage.
3. **Documents Folder:** Organizes stored files.
4. **SSE-S3:** Provides encryption at rest using Amazon S3 managed keys.
5. **Block Public Access:** Prevents public access to stored objects.

## Security Flow

- Files are stored in a private S3 bucket.
- Server-side encryption protects stored objects.
- Public access restrictions prevent anonymous access.
- Incognito browser testing returned `AccessDenied`.

## Result

The architecture demonstrates a basic secure cloud storage workflow using Amazon S3.
