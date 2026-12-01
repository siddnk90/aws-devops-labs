# Lesson 4: EBS (Elastic Block Store)

## What I built
- Created a 1 GiB gp3 EBS volume in the same Availability Zone as the instance and attached it
- Found the new disk with lsblk (nvme1n1), formatted it with XFS (mkfs -t xfs) and mounted it on /data
- Wrote a file to /data, unmounted and remounted the volume, and the data was still there (it lives on the volume, not the server)
- Made the mount permanent with an /etc/fstab entry using the UUID and the nofail option, after backing up fstab
- Tested the fstab entry with umount and mount -a before any reboot
- Created a snapshot of the volume as a backup
- Restored a volume from a snapshot and mounted it with the nouuid option, because XFS refuses to mount two filesystems with the same UUID

## Key concepts
- An EBS volume is network-attached block storage; it must be in the same AZ as the instance
- A new volume has no filesystem: format it first, then mount it
- Use the UUID in fstab, not the device name, because device names can change
- nofail lets the instance boot even if the volume is missing
- tee -a appends to a file; plain tee would overwrite fstab and can break booting
- Snapshots are point-in-time backups stored in S3 and can be used to create new volumes