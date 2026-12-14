# AWS Cloud Storage & Access Management System

## Project Overview
A hands-on cloud computing project built using Amazon Web Services (AWS). This project demonstrates secure object storage, encryption at rest, and private access management using Amazon S3.

## Objectives
- Create and configure an Amazon S3 bucket.
- Organize files using S3 folders.
- Upload and manage objects.
- Enable server-side encryption.
- Maintain private storage using Block Public Access.
- Verify access restrictions.

## AWS Services Used
- Amazon S3
- Server-Side Encryption (SSE-S3)

## Implementation
1. Created an Amazon S3 bucket.
2. Configured private access settings.
3. Created a `documents` folder.
4. Uploaded `project-details.txt`.
5. Verified server-side encryption using SSE-S3.
6. Tested the Object URL in an incognito browser.
7. Confirmed that public access was denied.

## Security Configuration
| Feature | Configuration |
|---|---|
| Object Ownership | ACLs disabled |
| Block Public Access | Enabled |
| Encryption | SSE-S3 |
| Public Object Access | Denied |

## Project Outcome
Successfully configured private cloud storage using Amazon S3, verified encryption at rest, and tested that unauthorized public access is denied.

## Evidence
Screenshots documenting the implementation will be added to the `screenshots/` folder.

## Author
Varshini Sowmithri

B.Tech Computer Science and Engineering

SR University

## Skills Demonstrated
AWS S3, Cloud Storage, Cloud Security, Server-Side Encryption, Access Management, Technical Documentation.
## Project Screenshots

### 1. S3 Bucket Overview
![S3 Bucket](screenshots/2026/Screenshot%202026-12-14%20150019.png)

### 2. File Upload
![File Upload](screenshots/2026/Screenshot%202026-12-14%20150002.png)

### 3. Bucket Permissions
![Bucket Permissions](screenshots/2026/Screenshot%202026-12-14%20150234.png)

### 4. Server-Side Encryption
![SSE-S3 Encryption](screenshots/2026/Screenshot%202026-12-14%20150127.png)
