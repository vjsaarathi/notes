---
tags: [az-900, storage, migration]
---

# Storage and Migration

## Azure Storage account

A storage account is the top-level namespace and management boundary for supported Azure Storage services. Account configuration affects redundancy, security, networking, performance and access.

Common storage services:

| Service | Data model | Typical use |
|---|---|---|
| Blob Storage | Object storage | Images, backups, logs, documents, unstructured data. |
| Azure Files | Managed file shares | SMB/NFS file shares, lift-and-shift file workloads. |
| Queue Storage | Message queues | Simple asynchronous messaging between components. |
| Table Storage | NoSQL key/attribute store | Flexible semi-structured key-value data. |
| Managed Disks | Block storage for VMs | VM operating system and data disks. |

### Blob access tiers

For block blobs, know the broad use pattern:
- **Hot:** frequently accessed data.
- **Cool:** infrequently accessed data, stored for at least a short retention period; lower storage cost but higher access cost than Hot.
- **Cold:** rarely accessed data, with longer minimum retention and higher retrieval costs than Hot/Cool.
- **Archive:** offline/very rarely accessed data; lowest storage cost but retrieval requires rehydration and can take time.

Exact prices and minimum retention/early deletion charges vary. Select tiers based on access frequency and retrieval latency, not storage price alone.

## Redundancy options

| Option | Concept |
|---|---|
| LRS | Locally redundant storage: multiple copies within one physical location in the primary region. |
| ZRS | Zone-redundant storage: synchronously replicates across availability zones in the primary region. |
| GRS | Geo-redundant storage: replicates to a secondary region. |
| GZRS | Zone redundancy in primary region plus geo-replication to a secondary region. |
| RA-GRS / RA-GZRS | Read-access variants that permit read access to the secondary region. |

Think in failure domains:
- local hardware failure → LRS can help;
- zone failure → ZRS;
- regional disaster → geo-redundancy such as GRS/GZRS.

Do not assume all storage account types, regions or services support every redundancy option. Check current service documentation for production design.

## Data transfer and migration tools

| Tool | Purpose |
|---|---|
| AzCopy | Command-line utility to copy data to/from Azure Storage. |
| Azure Storage Explorer | GUI for managing and transferring data across Azure Storage accounts. |
| Azure File Sync | Synchronizes Windows Server file shares with Azure Files; supports cloud tiering. |
| Azure Migrate | Discover, assess and migrate servers, databases and applications to Azure. |
| Azure Data Box | Physical appliance for moving large data volumes when network transfer is impractical. |

### Choosing a migration path

- Many terabytes/petabytes and limited bandwidth → consider Data Box.
- Assess/migrate servers to Azure → Azure Migrate.
- Copy blobs/files with command-line automation → AzCopy.
- Browse/manage storage through a GUI → Storage Explorer.
- Keep on-premises Windows file servers synchronized with Azure Files → Azure File Sync.

## Storage security basics

- Use identity-based authorization where supported and least privilege.
- Protect keys and secrets; rotate credentials and avoid embedding account keys in code.
- Use encryption at rest and in transit.
- Restrict network access with firewalls, virtual network rules and private endpoints where appropriate.
- Apply lifecycle management and retention controls based on data requirements.

## Common traps

- Blob = object data; Files = file shares; Queue = messages; Table = NoSQL key/attribute data.
- Archive is not ideal for data that must be retrieved immediately.
- ZRS addresses zone failure; GRS/GZRS add regional replication.
- Azure Data Box is a physical transfer appliance, not a network copy utility.
