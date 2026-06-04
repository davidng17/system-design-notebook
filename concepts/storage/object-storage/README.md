# Object Storage

## What is it?

A storage architecture that manages data as objects (blob + metadata + unique ID) in a flat namespace, rather than files
in a hierarchy or blocks on a disk.

## Why do we need it?

- Store massive amounts of unstructured data (images, videos, backups)
- Virtually unlimited scalability
- Built-in durability (11 nines)
- Cost-effective for infrequently accessed data

## How does it work?

```
PUT object → Bucket/Container → Replicated across zones → GET by key
```

- **Flat namespace**: No directories, just bucket + key (path-like keys are convention)
- **Immutable**: Objects are replaced, not modified in place
- **Metadata**: Custom key-value pairs attached to each object
- **Eventual consistency**: Some operations (list after write) may lag

## Storage classes

| Class             | Access pattern  | Cost | Example                 |
|-------------------|-----------------|------|-------------------------|
| Standard          | Frequent access | $$$  | S3 Standard             |
| Infrequent Access | Monthly access  | $$   | S3 IA, GCS Nearline     |
| Archive           | Yearly access   | $    | S3 Glacier, GCS Archive |

## Key decisions

| Decision          | Options                 | Trade-off                       |
|-------------------|-------------------------|---------------------------------|
| Access pattern    | Direct vs CDN-fronted   | Latency vs cost                 |
| Lifecycle rules   | Auto-tier vs manual     | Cost optimization vs complexity |
| Naming convention | UUID vs meaningful keys | Collision-free vs debuggable    |
| Presigned URLs    | Direct upload vs proxy  | Server load vs control          |

## How is it different from...

| vs                     | Object Storage           | Other                                 |
|------------------------|--------------------------|---------------------------------------|
| Block storage (EBS)    | HTTP API, unlimited size | Mounted disk, fixed size, low latency |
| File storage (EFS/NFS) | Flat namespace, HTTP     | Hierarchical, POSIX, mountable        |
| Database (BLOB column) | Unlimited scale, cheap   | Size limits, expensive at scale       |

## Popular choices

| Service       | Strengths                           |
|---------------|-------------------------------------|
| AWS S3        | De facto standard, rich ecosystem   |
| GCS           | Strong consistency, GCP integration |
| Azure Blob    | Tiered storage, Azure integration   |
| MinIO         | S3-compatible, self-hosted          |
| Cloudflare R2 | No egress fees, S3-compatible       |

## When to use / when not to use

✅ Images/videos, backups, data lake, static website hosting, log archives
❌ Frequently updated data, low-latency random access, transactional data, small objects at high throughput
