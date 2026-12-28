# Linux RAID 5 Failure and Recovery Lab

**Environment:** VMware Workstation, Ubuntu Server, Linux software RAID (`mdadm`)  
**Lab dates:** December 26–28, 2026

## Objective

Practice diagnosing a degraded RAID 5 array, safely removing a failed member, restoring redundancy, and validating data integrity. The exercise uses virtual disks to simulate a storage incident without risking production hardware.

## Lab environment

| Component | Configuration |
| --- | --- |
| OS drive | 40 GiB virtual disk (excluded from RAID) |
| RAID member disks | Four 5 GiB virtual SCSI disks |
| RAID level | RAID 5 |
| Usable array capacity | Approximately 15 GiB |
| Filesystem | ext4 |
| RAID device | `/dev/md0` |
| Mount point | `/mnt/raid5` |
| Administration | SSH from Windows PowerShell |

The RAID 5 array was created with four member disks, formatted with ext4, mounted, and populated with a 64 MiB test file. A SHA-256 checksum was saved before the simulated failure.

## Incident and recovery procedure

> These device names apply to this lab only. Always verify the identity of storage devices before changing RAID membership. Do not run failure or removal commands on a production system without authorization.

### 1. Establish a healthy baseline

```bash
lsblk
cat /proc/mdstat
sudo mdadm --detail /dev/md0
```

Expected baseline: four active devices, zero failed devices, a clean array, and `[4/4] [UUUU]`.

![Healthy RAID array](01-healthy.webp)

### 2. Simulate a drive failure and diagnose the degraded array

```bash
sudo mdadm /dev/md0 --fail /dev/sdb
cat /proc/mdstat
sudo mdadm --detail /dev/md0
```

One failed member was identified. The RAID 5 array remained operational but had no remaining drive-failure tolerance.

![Degraded RAID array](02-degraded.webp)

### 3. Remove the faulty member

```bash
sudo mdadm /dev/md0 --remove /dev/sdb
sudo mdadm --detail /dev/md0
```

The array still expected four members, but only three were present. Even though the failed-device count returned to zero, the array remained degraded because the failed member had been removed.

![Faulty member removed](03-drive-removed.webp)

### 4. Restore RAID membership

```bash
sudo mdadm /dev/md0 --add /dev/sdb
cat /proc/mdstat
sudo mdadm --detail /dev/md0
```

The same virtual disk was reintroduced as a simulated replacement. Verification showed all four members active and synchronized, with no failed drives.

![Recovered RAID array](04-recovered.webp)

### 5. Verify data integrity

```bash
sha256sum -c ~/raid5.sha256
```

Observed result: `/mnt/raid5/test.bin: OK`.

![SHA-256 integrity verification](05-integrity-verified.webp)

## Results

| Check | Baseline | Failure | Member removed | Recovered |
| --- | ---: | ---: | ---: | ---: |
| Active devices | 4 | 3 | 3 | 4 |
| Failed devices | 0 | 1 | 0 | 0 |
| Total members | 4 | 4 | 3 | 4 |
| Array state | Clean | Degraded | Degraded | Clean |

The array returned to a healthy state, and the test file's checksum matched the original. I repeated the recovery process with different RAID members, including a final independent run.

## Key takeaways

- Identify the storage device and its RAID membership before modifying it.
- A degraded RAID 5 array can remain operational after a single member failure but is vulnerable to a second failure.
- Confirm successful recovery from array status, member state, and a data-integrity check.
- RAID redundancy is not a substitute for backups.

## Scope and limitations

This is a virtualized Linux software RAID exercise, not a physical server repair. The original healthy virtual disk was marked failed and re-added rather than exchanging a defective physical drive for new hardware. The array's write-intent bitmap may allow a fast re-addition; the exercise does not claim a full reconstruction onto a new disk.
