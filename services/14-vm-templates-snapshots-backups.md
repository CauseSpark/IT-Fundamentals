# Lab 14: Templates, Snapshots and Tested Backups

**Track:** Virtualization  **Time:** 60 min  **Needs:** Proxmox host, Debian 13 cloud image or an installed Debian VM, backup storage (a second disk, NAS share or Proxmox Backup Server)

## Objective

Build a reusable VM template, clone from it in seconds, and learn the difference between a snapshot and a backup by restoring one.

## Concepts

- A **template** is a read-only VM you clone. Patch the template, not every clone.
- A **snapshot** is a point-in-time state stored **with the VM on the same storage**. Great for "undo this change", useless if the disk dies.
- A **backup** is a copy stored elsewhere. **A backup you have never restored is a hope, not a backup.**
- Use cloud-init to set hostname, user, SSH key and network on first boot instead of building each VM by hand.

## Steps

1. **Create the template from the Debian cloud image** (run on the Proxmox host; pick a free VM ID such as 9000):
   ```
   # cd /var/lib/vz/template/iso
   # wget https://cloud.debian.org/images/cloud/trixie/latest/debian-13-genericcloud-amd64.qcow2
   # qm create 9000 --name debian13-template --memory 2048 --cores 2 --net0 virtio,bridge=vmbr1,tag=30
   # qm importdisk 9000 debian-13-genericcloud-amd64.qcow2 local-lvm
   # qm set 9000 --scsihw virtio-scsi-pci --scsi0 local-lvm:vm-9000-disk-0 --ide2 local-lvm:cloudinit --boot order=scsi0 --serial0 socket --vga serial0 --agent enabled=1
   # qm set 9000 --ciuser labadmin --sshkeys ~/.ssh/lab_key.pub --ipconfig0 ip=dhcp
   # qm template 9000
   ```
   Adjust the storage name (`local-lvm`) to yours (`pvesm status`). If your Debian image URL has changed, browse `cloud.debian.org/images/cloud/`.
2. **Clone and boot:**
   ```
   # qm clone 9000 130 --name web01 --full
   # qm set 130 --ipconfig0 ip=10.99.30.30/24,gw=10.99.30.1 --nameserver 10.99.30.10 --searchdomain corp.lab.test
   # qm start 130
   ```
   Time how long it takes from clone to SSH login. Compare with a manual install.
3. **Snapshot, change, roll back:**
   ```
   # qm snapshot 130 before-change
   # ssh labadmin@10.99.30.30 'sudo rm -rf /etc/ssh/sshd_config.d && echo broken'
   # qm rollback 130 before-change
   # qm listsnapshot 130
   ```
4. **Back up** to your backup storage (create one under Datacenter > Storage if needed):
   ```
   # vzdump 130 --storage <backup-storage> --mode snapshot --compress zstd
   ```
   Then automate in Datacenter > Backup: nightly, keep-last 3, keep-weekly 4, notification on failure.
5. **Restore test. This is the lab.** Delete the VM and restore from the backup file:
   ```
   # qm stop 130 && qm destroy 130 --purge
   # qmrestore <path-to-vzdump-file> 130
   # qm start 130
   ```
   Also restore to a **new** VM ID (e.g. 131, change the IP first) and confirm the original is untouched.
6. **Document the schedule and retention** (keep-last 3, weekly 4) and note the 3-2-1 rule: 3 copies, 2 media types, 1 off-site. Mark which of those you meet today.

## Verify

- `qm list` shows template 9000 and web01.
- The restored VM boots, answers on SSH, and has the data you left in it before the backup (create a file like `/home/labadmin/marker.txt` before backing up).

## Break it

Fill the backup storage until a backup fails, then read the job log and the alert. Or: create a snapshot, then tell yourself it protects against disk failure and explain why that is wrong.

## Write-up

State RPO (how much data you can lose) and RTO (how long recovery takes) for `web01` based on what you measured, not what you hoped.
