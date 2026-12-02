# AWS Storage: EBS, EFS & EC2 Instance Store

## 1. Quick overview

AWS offers different storage models for different access patterns:

| Storage | Model | Simple analogy | Best for |
|---|---|---|---|
| **Amazon EBS** | Block storage | Network-attached disk | OS disks, databases, application data |
| **Amazon EFS** | Shared file storage | Shared network folder | Shared files across Linux EC2 instances |
| **EC2 Instance Store** | Local/ephemeral block storage | Disk physically attached to the host | Cache, buffers, temporary high-IOPS data |

**Remember:** EBS = disk for an instance; EFS = shared file system; Instance Store = very fast temporary local disk.

## 2. Understand the storage models

### Block storage (EBS)
Data is presented as blocks. The operating system formats the volume with a file system (for example, XFS or ext4) and mounts it.

### File storage (EFS)
Data is presented as files and directories through a network file protocol. Multiple supported clients can mount the same file system.

### Local instance storage
The disk is physically attached to the EC2 host. It offers very high performance, but data is temporary and can be lost when the instance stops, terminates, or the underlying hardware fails.

```mermaid
flowchart TD
    A[AWS storage requirement] --> B{What access pattern?}
    B -->|Dedicated disk for one EC2| C[EBS - Block]
    B -->|Shared files across instances| D[EFS - File]
    B -->|Temporary, very fast local data| E[Instance Store]
    C --> F[Persistent; AZ-scoped]
    D --> G[Shared; network-mounted]
    E --> H[Ephemeral; back up yourself]
```

## 3. Amazon EBS — Elastic Block Store

### What it is
- A persistent **network block device** attached to an EC2 instance.
- Data normally remains after the EC2 instance is stopped or terminated, subject to the volume's **Delete on termination** setting.
- An EBS volume is created in, and tied to, one Availability Zone (AZ).
- A volume can be detached and attached to another compatible EC2 instance in the **same AZ**.
- You provision capacity (GiB) and, depending on the volume type, performance (IOPS and throughput). You pay for provisioned resources.

**Analogy:** A USB disk connected over the network rather than physically plugged into the server.

### EBS attachment and AZ rule

```mermaid
flowchart LR
    subgraph AZ_A[Availability Zone A]
      EC2A[EC2 instance] --- EBS1[EBS volume]
      EC2B[Another EC2] 
    end
    subgraph AZ_B[Availability Zone B]
      EC2C[EC2 instance]
      EBS2[EBS volume]
    end
    EBS1 -. cannot attach directly across AZ .-> EC2C
    EBS1 -->|Snapshot then restore| SNAP[EBS snapshot]
    SNAP -->|Create volume in AZ B| EBS2
```

### Delete on termination
This EC2 block-device setting controls what happens to an attached EBS volume when the instance is terminated.

- **Root volume:** deletion is enabled by default for many launch configurations.
- **Additional data volumes:** deletion is commonly disabled by default.
- The setting can be changed during launch or later through supported management interfaces.
- If you need to preserve a root volume, verify and disable deletion before terminating the instance.

> Interview tip: Never assume that every attached EBS volume is automatically retained or deleted. Check the per-volume `DeleteOnTermination` setting.

### EBS snapshots
A snapshot is a point-in-time backup of an EBS volume, stored and managed by AWS.

- You do not have to detach a volume to create a snapshot; quiescing the application or filesystem may be important for application-consistent backups.
- Snapshots can be copied and used to create volumes in another AZ or Region.
- To move an EBS volume to another AZ: **snapshot → create/restore volume in target AZ → attach**.
- Snapshot archive offers lower-cost long-term retention, but restore takes time (the course slide describes approximately 24–72 hours).
- Recycle Bin retention rules can protect deleted snapshots from accidental deletion.
- Fast Snapshot Restore pre-initializes a snapshot-backed volume to avoid first-use initialization latency; it has an additional cost.

```mermaid
flowchart LR
    A[Source EBS volume] --> B[Create snapshot]
    B --> C{Where is the new volume needed?}
    C -->|Same AZ| D[Create volume]
    C -->|Different AZ or Region| E[Copy snapshot if required]
    E --> F[Create volume in target AZ]
    D --> G[Attach to EC2]
    F --> G
```

### AMI — Amazon Machine Image
An AMI is a reusable template for launching EC2 instances. It can contain the operating system, software, configuration and attached EBS-backed image data.

Typical workflow:

1. Launch and configure an EC2 instance.
2. Stop it when appropriate to help ensure data integrity.
3. Create an AMI; AWS creates the required EBS snapshots.
4. Launch repeatable EC2 instances from that AMI.

AMI types include AWS-provided public images, your own custom AMIs, and Marketplace images. AMIs are Region-specific but can be copied to other Regions.

```mermaid
flowchart TD
    A[Launch EC2] --> B[Install software and configure]
    B --> C[Stop / prepare instance]
    C --> D[Create AMI]
    D --> E[EBS snapshots created]
    E --> F[Launch consistent EC2 instances]
```

### EBS volume types

EBS performance is commonly discussed using **size, IOPS and throughput**.

| Family | Media | Intended workload | Key point |
|---|---|---|---|
| `gp3` / `gp2` | SSD | General-purpose workloads, boot volumes, dev/test, many databases | Balanced price/performance |
| `io1` / `io2` | SSD | I/O-intensive, latency-sensitive, mission-critical databases | Provisioned IOPS; high performance |
| `st1` | HDD | Frequently accessed, throughput-heavy workloads such as logs and big data | Throughput Optimized HDD; not bootable |
| `sc1` | HDD | Infrequently accessed data where low cost matters | Cold HDD; not bootable |

#### General Purpose SSD: gp3 vs gp2
- **gp3:** IOPS and throughput can be configured independently of volume size (within service limits). Course slide baseline: 3,000 IOPS and 125 MiB/s; performance can be provisioned higher.
- **gp2:** performance is tied to volume size; small volumes can burst. Increasing size also increases baseline IOPS.
- Choose gp3 as a common default for general-purpose workloads when its pricing and performance fit.

#### Provisioned IOPS SSD: io1 / io2
- For critical applications requiring sustained IOPS and low latency.
- Often suitable for demanding relational databases and other I/O-intensive workloads.
- `io2 Block Express` supports very high IOPS and sub-millisecond latency for supported configurations.
- EBS Multi-Attach is supported by eligible `io1`/`io2` configurations.

#### HDD: st1 / sc1
- `st1`: high-throughput workloads that read/write large sequential datasets.
- `sc1`: colder, less frequently accessed data where cost is the priority.
- HDD-backed EBS volumes cannot be used as boot volumes.

> **Exam caution:** Exact maximum sizes, IOPS and throughput depend on volume type, EC2 instance type, and current AWS limits. Learn the workload fit first; verify numeric limits in current AWS documentation.

### EBS Multi-Attach
- Eligible `io1`/`io2` volumes can be attached to multiple EC2 instances **within the same AZ**.
- The course material notes support for up to 16 instances for supported configurations.
- Multi-Attach does not make an ordinary file system safe for simultaneous writes.
- The application and file system must coordinate concurrent access; use a cluster-aware file system and appropriate locking.

### EBS encryption
EBS encryption uses AWS KMS keys and is designed to be transparent to applications.

It protects:
- Data at rest on the volume.
- Data moving between the EC2 instance and the EBS volume.
- Snapshots of encrypted volumes and volumes created from those snapshots.

To encrypt an existing unencrypted volume using the snapshot-copy route:

```mermaid
flowchart LR
    A[Unencrypted EBS] --> B[Create snapshot]
    B --> C[Copy snapshot with encryption enabled]
    C --> D[Create encrypted EBS volume]
    D --> E[Attach encrypted volume]
```

## 4. EC2 Instance Store

### What it is
- High-performance local storage physically attached to the EC2 host.
- Can provide very high I/O performance and low latency.
- **Ephemeral:** data is not durable. It can be lost when the instance is stopped, terminated, or the host hardware fails.
- Suitable for caches, buffers, scratch space, temporary processing files and reproducible intermediate data.
- You are responsible for backups, replication and rebuilding the data.

**Do not store the only copy of important business data on Instance Store.**

```mermaid
flowchart TD
    A[Application writes temporary data] --> B[EC2 Instance Store]
    B --> C{Instance / host lifecycle event?}
    C -->|No| D[Fast local reads and writes]
    C -->|Stop, terminate or hardware failure| E[Data may be lost]
    E --> F[Rebuild from durable source]
```

## 5. Amazon EFS — Elastic File System

### What it is
- A fully managed, elastic **network file system** for shared file access.
- Uses NFS (the course material specifies NFSv4.1).
- Designed for Linux/POSIX clients; it is not the Windows-native shared file service.
- Multiple EC2 instances can mount the same EFS file system, including instances in different AZs in a Region.
- Capacity grows and shrinks automatically; pricing is based on usage and selected storage class.
- Network access is controlled using EFS mount targets and security groups.
- Encryption at rest can use AWS KMS; encryption in transit can also be enabled.

### Typical architecture

```mermaid
flowchart TB
    subgraph Region[AWS Region]
      subgraph AZ1[Availability Zone 1]
        EC1[Linux EC2] --> MT1[EFS mount target]
      end
      subgraph AZ2[Availability Zone 2]
        EC2[Linux EC2] --> MT2[EFS mount target]
      end
      subgraph AZ3[Availability Zone 3]
        EC3[Linux EC2] --> MT3[EFS mount target]
      end
      MT1 --> FS[(Shared EFS file system)]
      MT2 --> FS
      MT3 --> FS
    end
```

Common use cases:
- Shared website content and WordPress media/uploads.
- Content management systems.
- Shared application files and home directories.
- Workloads where multiple Linux servers need the same file tree.

### EFS performance modes
Choose the performance mode when creating the file system:

| Mode | Optimised for | Trade-off / example |
|---|---|---|
| **General Purpose** | Lower latency | Good default for latency-sensitive applications, web serving and CMS |
| **Max I/O** | Highly parallel workloads and higher aggregate throughput | Higher latency; consider big data and media processing where supported |

### EFS throughput modes
| Mode | How it works | When to consider |
|---|---|---|
| **Bursting** | Throughput is related to stored data and burst credits | Workloads with variable activity |
| **Provisioned** | Set throughput independently of the amount stored | Predictable throughput requirement |
| **Elastic** | Throughput automatically adjusts with workload | Unpredictable or changing workloads |

The course slides include illustrative throughput figures. Treat them as course-era examples, not universal limits; consult current AWS documentation for regional and workload-specific quotas.

### EFS storage classes and lifecycle management
EFS can move files between storage classes using lifecycle policies.

| Storage class | Access pattern | Cost consideration |
|---|---|---|
| **Standard** | Frequently accessed files | Higher storage cost, immediate access |
| **Infrequent Access (IA)** | Files accessed less often | Lower storage cost; retrieval charges apply |
| **Archive** | Rarely accessed files | Lower storage cost; retrieval/first-byte considerations apply |

A lifecycle policy can transition files after a configured period without access. This helps reduce cost when older content is rarely read.

### EFS availability options
- **Regional EFS (Standard storage):** data is stored redundantly across multiple AZs; suitable for production availability needs.
- **One Zone:** data is stored in one AZ; can reduce cost for workloads that can tolerate AZ-level dependency. AWS Backup integration is available, but a backup is not the same as live multi-AZ resilience.

## 6. EBS vs EFS vs Instance Store — interview comparison

| Feature | EBS | EFS | EC2 Instance Store |
|---|---|---|---|
| Storage model | Block | File | Local block |
| Connection | Network-attached to EC2 | Network file system (NFS) | Physically attached to EC2 host |
| Sharing | Usually one EC2 at a time; eligible io1/io2 Multi-Attach is an exception | Shared by many supported clients | Not a shared network file system |
| AZ scope | Volume belongs to one AZ | Regional options can be mounted across AZs; One Zone is single-AZ | Tied to the host/instance placement |
| Persistence | Persistent independently of instance lifecycle, subject to deletion settings | Managed persistent shared file system | Ephemeral; data may be lost on stop/termination/host failure |
| Scaling | Provision/modify volume size and performance | Elastic capacity | Fixed by selected instance type |
| Performance focus | Configurable IOPS/throughput; good for databases and boot disks | Shared file access and scalable throughput | Very high local I/O, low latency |
| Operating system | Linux and Windows, depending on use | Linux/POSIX clients | Depends on instance and OS support |
| Backup responsibility | Snapshots / AWS Backup | AWS Backup and other supported methods | Application must replicate or rebuild data |
| Typical use | Root disk, database volume, app data | Shared web content, shared app files | Cache, temp files, scratch data |
| Main caution | AZ-bound; check DeleteOnTermination | Higher cost than some block options; network and client compatibility | Never rely on it as the only durable copy |

## 7. How to choose — quick decision guide

```mermaid
flowchart TD
    A[Choose AWS storage] --> B{Need shared files from many EC2s?}
    B -->|Yes| C{Linux / NFS workload?}
    C -->|Yes| D[EFS]
    C -->|No| E[Evaluate FSx for Windows or another file service]
    B -->|No| F{Need durable disk for one EC2?}
    F -->|Yes| G[EBS]
    F -->|No| H{Temporary data and highest local I/O?}
    H -->|Yes| I[Instance Store]
    H -->|No| J[Re-check access pattern and durability needs]
```

### Practical examples
- **A Linux web tier of 20 EC2 instances serving the same uploaded images:** EFS.
- **A Windows or Linux EC2 database needing a persistent low-latency disk:** EBS, with a suitable volume type.
- **A batch job generating temporary intermediate files that can be recreated:** Instance Store (if the selected instance supports it).
- **Move an EBS volume from AZ-A to AZ-B:** snapshot, then create a new volume in AZ-B.
- **Preserve an EC2 root disk after termination:** check and change `DeleteOnTermination` before terminating.

## 8. Interview questions and short answers

**Q1. What is the main difference between EBS and EFS?**  
EBS is block storage generally attached to one EC2 instance; EFS is a shared network file system that multiple supported Linux clients can mount.

**Q2. Can an EBS volume be attached to an EC2 instance in another AZ?**  
Not directly. Create a snapshot and create a volume from it in the target AZ.

**Q3. What happens to Instance Store data when an instance stops?**  
Instance Store is ephemeral; data may be lost. Keep durable data on EBS, EFS, S3 or another durable service.

**Q4. When would you choose gp3 over io2?**  
Choose gp3 for general-purpose workloads with balanced cost and performance. Choose io2 when the workload needs sustained, high provisioned IOPS and very low latency.

**Q5. Can EFS be mounted by multiple EC2 instances across AZs?**  
Yes, using the appropriate mount targets and network/security configuration in a Regional EFS design.

**Q6. How do you migrate an EBS volume across AZs?**  
Create a snapshot, create a volume from it in the target AZ, and attach the new volume.

**Q7. What is EBS Multi-Attach?**  
A capability for eligible io1/io2 volumes to be attached to multiple EC2 instances in the same AZ. Concurrent writes need cluster-aware software and coordination.

**Q8. How do you reduce EFS cost?**  
Use lifecycle management to transition less frequently accessed files to IA or Archive where access patterns and retrieval costs make sense.

**Q9. Is an EBS snapshot the same as an AMI?**  
No. A snapshot backs up a volume. An AMI is an EC2 launch template/image that can include references to the snapshots needed for its EBS-backed volumes.

**Q10. What should you check before terminating an EC2 instance?**  
Review each attached volume's DeleteOnTermination setting and ensure important data is backed up.

## 9. One-minute revision

- **EBS:** persistent block disk; AZ-specific; snapshot to move across AZs.
- **EFS:** managed shared NFS file system; multiple Linux clients; Regional or One Zone options.
- **Instance Store:** fastest local temporary storage; ephemeral; replicate/rebuild important data.
- **gp3:** general-purpose SSD with independently configurable IOPS and throughput.
- **io2:** high-performance provisioned IOPS SSD for demanding workloads.
- **st1 / sc1:** HDD for throughput-heavy / colder low-cost data; not boot volumes.
- **Snapshot:** point-in-time EBS backup.
- **AMI:** reusable EC2 machine image.
- **Multi-Attach:** eligible io1/io2, same AZ, cluster-aware coordination required.
- **EFS lifecycle:** Standard → IA / Archive for less frequently accessed files.

## 10. Source scope and further reading

These notes simplify and reorganise the supplied course slides, **pages 94–118**. Page 94 introduces EC2 Instance Store; pages 95–112 cover EBS, snapshots, AMIs, volume types, Multi-Attach and encryption; pages 113–118 cover EFS and the EBS/EFS comparison.

For current service limits and pricing, use official AWS documentation:
- [Amazon EBS volume types](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html)
- [Amazon EBS snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-snapshots.html)
- [Amazon EFS User Guide](https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html)
- [Amazon EC2 instance store](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/InstanceStorage.html)

---
*Revision note: Numeric limits and pricing change over time. The concepts and workload-selection guidance are the key interview takeaways; validate exact limits against current AWS documentation before an architecture decision.*
