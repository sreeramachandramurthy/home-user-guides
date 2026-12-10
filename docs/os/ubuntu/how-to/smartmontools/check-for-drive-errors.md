# Check for Drive Errors

## Identify the Drive

List drives to confirm the device name (like `/dev/sdb` or `/dev/sdc`):

```bash
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINT,MODEL
```

Check recent kernel messages for I/O errors, cable drops or read/write timeouts:

```bash
sudo dmesg -T | grep -iE "i/o error|ata|sd[a-z]|nvme|blk_update" | tail -n 30
```

## Check SMART Health and Run Self-Tests

> Install smartmontools if needed (`sudo apt install smartmontools`).

> Replace `/dev/sdX` with actual drive.

Inspect the drive's health. View overall health and key error counters (look for reallocated sectors, pending sectors or uncorrectable errors):

```bash
sudo smartctl -a /dev/sdX
```

Run a quick test (~1-2 minutes):

```bash
sudo smartctl -t short /dev/sdX
```

Check the test result once finished:

```bash
sudo smartctl -l selftest /dev/sdX
```

## Rescue Data Before Heavy Checks

If SMART shows failing attributes or `dmesg` shows repeated read errors, prioritize copying important files off the drive. Use `ddrescue` (from the `gddrescue` package) rather than normal file copies because it skips bad spots cleanly and logs progress instead of stalling on unreadable sectors. Note that even a tiny read test like `sudo dd if=/dev/sdX of=/dev/null count=1` hitting an immediate I/O error points to a severe hardware or connection problem.

## Check the Filesystem (Only on Unmounted Partitions)

If SMART looks healthy and the error seems like filesystem corruption rather than dying hardware.

Unmount the partition first

```bash
sudo umount /dev/sdX1
```

Run `fsck` on Linux filesystems (such as ext4):

```bash
sudo fsck -f /dev/sdX1
```

For NTFS partitions, `ntfsfix` can do a basic check/repair, though full repairs are safest in Windows.

Also double-check loose SATA/USB cables and ports. Bad cables and underpowered USB enclosures frequently trigger I/O errors that look like a dead drive.

## Check the Filesystem (On Bootable Partitions)

To safely check the filesystem where Ubuntu is installed, boot from an Ubuntu Live USB so the system partition is unmounted. Back up important files before performing any actions. Running a filesystem repair (`fsck`) on a currently booted drive or on a drive with physical `UNC` bad sectors, can corrupt files on the drive or make the OS unbootable.

### Identify Ubuntu Root Partition

Run this command in terminal to see which partition holds `/` (root) filesystem:

```bash
lsblk -f
```

Look for the partition with / under `MOUNTPOINTS` (for example, `/dev/sda2` or `/dev/nvme0n1p2`) and confirm its `FSTYPE` (usually `ext4`).

### Safely Check from a Live USB (Recommended)

1. Boot into an Ubuntu Live USB and choose Try Ubuntu.
2. Open a terminal (`Ctrl + Alt + T`) and confirm Ubuntu partition name again using `lsblk -f`(make sure it is **not** mounted).
3. Run a read-only check first to inspect for errors without modifying the failing disk:

    ```bash
    sudo fsck -n -f /dev/sdXY
    ```

    > Replace `/dev/sdXY` with actual Ubuntu partition, such as `/dev/sda2`.

4. Repair errors only if needed (and only after backing up data):

    ```bash
    sudo fsck -y -f /dev/sdXY
    ```

If Live USB is unavailable, perform a read-only check during the next Ubuntu startup before the drive mounts:

```bash
sudo touch /forcefsck
sudo reboot
```

> NOTE: On modern systemd-based Ubuntu systems, adding `fsck.mode=force` to GRUB kernel parameters at boot is the most reliable way to trigger a boot-time check.
