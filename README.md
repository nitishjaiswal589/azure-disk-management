# Azure VM Disk Management & Partitioning

## Overview
This project demonstrates disk management and partitioning inside an Azure Virtual Machine.

## Objectives
- Attach/add a managed disk to a VM.
- Identify the disk from the operating system.
- Initialize the disk where required.
- Create a partition/volume.
- Format the partition.
- Mount/use the storage.
- Verify disk and partition information.

## Workflow
```text
Azure VM
   ↓
Add / Attach Managed Disk
   ↓
Detect Disk in OS
   ↓
Initialize Disk
   ↓
Create Partition
   ↓
Format
   ↓
Mount / Assign Drive
   ↓
Verify Storage
```

## Linux Example Commands
Use only the commands that match the actual OS used:

```bash
lsblk
sudo fdisk -l
sudo fdisk /dev/sdX
sudo mkfs.ext4 /dev/sdX1
sudo mkdir /mnt/data
sudo mount /dev/sdX1 /mnt/data
df -h
```

## Windows Example
If the VM was Windows-based, document:
- Disk Management
- Initialize disk
- New Simple Volume
- Format
- Drive-letter assignment

## Screenshots
Add:
- Azure VM Disks page
- Attached managed disk
- Disk detected in OS
- Partition table
- Partition/volume creation
- Formatting
- Mounted volume or assigned drive
- Final disk verification

## Result
A managed disk was attached and configured through partitioning/formatting, and the resulting storage was successfully verified inside the VM.

## Key Learning Outcomes
- Azure managed disks
- Disk attachment
- Partitioning
- Formatting
- Mounting/drive assignment
- Storage verification
