# Server Deployment

**LAMPP** [here](https://github.com/oliguo/Server_Deployment/blob/master/LAMPP.md)

**XAMPP** [here](https://github.com/oliguo/Server_Deployment/blob/master/XAMPP.md)

**Docker** [here](https://github.com/oliguo/Server_Deployment/tree/master/docker)

## Change Server Time

<pre>
sudo apt-get install ntp
</pre>
then,edit file
<pre>
sudo nano /etc/ntp.conf
</pre>
add below:
<pre>
server ntp.ubuntu.com
server pool.ntp.org
</pre>
restart
<pre>
sudo service ntp stop
sudo service ntp start
</pre>
Check server time and set timezone:
<pre>
sudo dpkg-reconfigure tzdata
</pre>
will show:
<pre>
Current default time zone: 'Asia/Hong_Kong'
Local time is now:      Wed Feb 22 20:16:02 HKT 2017.
Universal Time is now:  Wed Feb 22 12:16:02 UTC 2017.
</pre>

## Check File/Folder Size

<pre>
df -h /path/xxx
du -sh xxxx.file
#list file maximun size
du -lh --max-depth=1 --block-size=M | sort -nr
</pre>

## Rename,Copy file/folder

<pre>
*rename
mv old.file new file

*if move file to some directory
mv /path/a.file /target/a.file

*copy
cp -r /path/folder/xxx /target/folder/xxx

*Recursive, Non-Overwriting File Copy
sudo cp -vnpr /xxx/* /yyy

xxx = source

yyy = destination

v = verbose

n = no clobber (no overwrite)

p = preserve permissions

r = recursive
</pre>

## Server BandWidth Speed Test

**reference** [here](http://askubuntu.com/questions/104755/how-to-check-internet-speed-via-terminal)

<pre>
*speedtest
wget -O speedtest-cli-newest https://raw.githubusercontent.com/sivel/speedtest-cli/master/speedtest.py
sudo chmod +x speedtest-cli-newest
sudo ./speedtest-cli-newest
</pre>

## Locale Language Setting
<pre>
perl: warning: Setting locale failed.
perl: warning: Please check that your locale settings:
    LANGUAGE = (unset),
    LC_ALL = (unset),
    LC_MESSAGES = "zh_CN.UTF-8",
    LANG = "zh_CN.UTF-8"
    are supported and installed on your system.
perl: warning: Falling back to the standard locale ("C").
</pre>

Then exec:
<pre>
sudo apt-get install localepurge
</pre>

Choose **en_US.UTF-8**,if want change again and print it to check:
<pre>
sudo dpkg-reconfigure localepurge
sudo locale-gen en_US.UTF-8

export LANGUAGE=en_US.UTF-8
export LANG=en_US.UTF-8
export LC_ALL=en_US.UTF-8
locale-gen en_US.UTF-8
dpkg-reconfigure locales
</pre>

Or mapping local locate to server like below:
<pre>
LC_ALL=en_US.UTF-8 ssh name@host
</pre>

## External Package

**reference** [here](http://askubuntu.com/questions/307/how-can-ppas-be-removed)

Use the **--remove** flag, similar to how the PPA was added:
<pre>
sudo add-apt-repository --remove ppa:whatever/ppa
</pre>
As a safer alternative, you can install ppa-purge:
<pre>
sudo apt-get install ppa-purge
</pre>
And then remove the PPA, downgrading gracefully packages it provided to packages provided by official repositories:
<pre>
sudo ppa-purge ppa_name
</pre>
Note that this will uninstall packages provided by the PPA, but not those provided by the official repositories. If you want to remove them, you should tell it to apt:
<pre>
sudo apt-get purge package_name
</pre>
You can also remove PPAs by deleting the .list files from /etc/apt/sources.list.d directory.


## Check Services or Ports,then Stop and Remove

<pre>
*service
service --status-all
sudo service xxxx stop
sudo apt-get remove xxx
sudo apt-get --purge remove xxx
*port
sudo netstat -tunap | grep LISTEN
sudo kill xxxx
</pre>

## How To Add, Resize, or Remove Swap

> Compatible with **Ubuntu 24.10 / 26.04 LTS** as well as older releases (20.04 / 22.04 / 24.04).

### 1. Check Current Swap, RAM & Disk Space

```bash
sudo swapon --show
free -h
df -h
```

- If no swap is configured, `swapon --show` returns empty output and `free -h` shows `0B` under `Swap`.
- If swap already exists, note the `NAME` (commonly `/swapfile` or `/swap.img` on default Ubuntu Server installs) and `TYPE` (`file` vs `partition`).
  - To **resize** an existing swap file, jump to **Step 7**.
  - To **remove** an existing swap file completely, jump to **Step 8**.

### 2. Create a New Swap File

Adjust `4G` to your desired swap size (standard ext4 filesystems):

```bash
sudo fallocate -l 4G /swapfile
```

> If `fallocate` fails on your filesystem, use `dd` instead:
> ```bash
> sudo dd if=/dev/zero of=/swapfile bs=1M count=4096 status=progress
> ```

Verify the file size:

```bash
ls -lh /swapfile
```

### 3. Set Secure Permissions

Restrict access so only `root` can read and write the swap file:

```bash
sudo chmod 600 /swapfile
ls -lh /swapfile
```

Expected permissions: `-rw-------`.

### 4. Format and Enable Swap

```bash
sudo mkswap /swapfile
sudo swapon /swapfile
```

### 5. Verify Swap Is Active

```bash
sudo swapon --show
free -h
```

### 6. Make Swap Permanent Across Reboots

Add the entry to `/etc/fstab` only if it does not already exist:

```bash
grep -qE '^/swapfile[[:space:]]' /etc/fstab || echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
tail -n 3 /etc/fstab
```

### 7. Resize an Existing Swap File (Grow or Shrink)

> These steps apply when `swapon --show` lists `TYPE` as `file` (not `partition`). Replace `/swapfile` with your actual path (for example, `/swap.img`) if different.

1. **Check available RAM and disk space first:**

   ```bash
   sudo swapon --show
   free -h
   df -h
   ```

   Before turning swap off, ensure `available` RAM is greater than currently used `Swap` so `swapoff` does not run out of memory. Also confirm your root partition has enough free space for the new size.

2. **Disable the active swap file:**

   ```bash
   sudo swapoff /swapfile
   ```

3. **Remove and recreate the file with the new size (example: `8G`):**

   Removing the file first ensures both **growing and shrinking** work cleanly (`fallocate` cannot shrink an existing file):

   ```bash
   sudo rm /swapfile
   sudo fallocate -l 8G /swapfile
   ```

   > If `fallocate` fails on your filesystem, use `dd` instead (example for `8G`):
   > ```bash
   > sudo dd if=/dev/zero of=/swapfile bs=1M count=8192 status=progress
   > ```

4. **Set permissions, format, and re-enable swap:**

   ```bash
   sudo chmod 600 /swapfile
   sudo mkswap /swapfile
   sudo swapon /swapfile
   ```

5. **Verify the new size and `/etc/fstab`:**

   ```bash
   sudo swapon --show
   free -h
   grep -i swap /etc/fstab
   ```

   If the filename did not change, `/etc/fstab` does not need to be modified.

### 8. Remove an Existing Swap File Completely

> These steps apply when `swapon --show` lists `TYPE` as `file` (not `partition`). Replace `/swapfile` with your actual path (for example, `/swap.img`) if different.

1. **Check available RAM and active swap first:**

   ```bash
   sudo swapon --show
   free -h
   ```

   Ensure `available` RAM is greater than currently used `Swap` before disabling swap, or the system may run out of memory during `swapoff`.

2. **Disable the active swap file:**

   ```bash
   sudo swapoff /swapfile
   ```

3. **Back up `/etc/fstab`, remove the swap entry, and reload systemd:**

   ```bash
   sudo cp /etc/fstab /etc/fstab.bak
   sudo sed -i '\|^/swapfile[[:space:]]|d' /etc/fstab
   sudo systemctl daemon-reload
   ```

   Verify the entry is gone before rebooting (so boot does not hang waiting for a missing file):

   ```bash
   grep -i swap /etc/fstab
   ```

   If your `/etc/fstab` used a UUID or a different path, edit it manually with `sudo nano /etc/fstab` and comment out or remove that line.

4. **Delete the swap file to reclaim disk space:**

   ```bash
   sudo rm /swapfile
   ```

5. **(Optional) Reset custom `vm.swappiness` if no other swap remains:**

   On Ubuntu 24.10 / 26.04, remove the drop-in config, restore the runtime default (`60`), and reload sysctl rules:

   ```bash
   sudo rm -f /etc/sysctl.d/99-swappiness.conf
   sudo sysctl -w vm.swappiness=60
   sudo sysctl --system
   ```

   > On older Ubuntu releases (20.04 / 22.04 / 24.04), if you previously added `vm.swappiness` to `/etc/sysctl.conf`, remove that line there as well.

6. **Verify swap is completely removed:**

   ```bash
   sudo swapon --show
   free -h
   ls -lh /swapfile
   ```

   Expected results: `swapon --show` returns empty output, `free -h` shows `0B` under `Swap`, and `ls` reports `No such file or directory`. Once verified, you can optionally delete `/etc/fstab.bak` (`sudo rm /etc/fstab.bak`).

### 9. Tune `vm.swappiness` (Recommended for Servers)

Check the current value:

```bash
cat /proc/sys/vm/swappiness
```

`vm.swappiness` ranges from `0` to `200` (default `60`). It controls the kernel's preference between reclaiming file cache and swapping out application memory—it is **not** a RAM usage percentage threshold. Setting it to `10` reduces unnecessary disk I/O while keeping swap available as a buffer.

> Starting in **Ubuntu 24.10 / 26.04**, `/etc/sysctl.conf` is no longer provided or loaded at boot. Always place custom parameters in `/etc/sysctl.d/`.

Create a persistent config file and reload all sysctl rules:

```bash
echo "vm.swappiness = 10" | sudo tee /etc/sysctl.d/99-swappiness.conf
sudo sysctl --system
```

Confirm the updated value:

```bash
cat /proc/sys/vm/swappiness
```

Expected output: `10`.


## Helpful visual to check traffic
```
sudo apt-get install slurm

slurm -s -i eth0
```

## Mount the drive
[Reference 1](https://yq.aliyun.com/articles/225380)

[Reference 2](https://www.cyberciti.biz/faq/mount-drive-from-command-line-ubuntu-linux/)
### list the drives
```
$ fdisk -l
```
### example result
```
root@abcd:~# fdisk -l
Disk /dev/vda: 40 GiB, 42949672960 bytes, 83886080 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0x6c740fc2

Device     Boot Start      End  Sectors Size Id Type
/dev/vda1  *     2048 83886046 83883999  40G 83 Linux


Disk /dev/vdb: 40 GiB, 42949672960 bytes, 83886080 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
```
### To mount the drive:/dev/vdb
```
$ fdisk /dev/vdb
```
### following the steps
```
root@abcd:~# fdisk /dev/vdb

Welcome to fdisk (util-linux 2.31.1).
Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.

Device does not contain a recognized partition table.
Created a new DOS disklabel with disk identifier 0xaa3faf38.

Command (m for help): n ->Here
Partition type
   p   primary (0 primary, 0 extended, 4 free)
   e   extended (container for logical partitions)
Select (default p): p ->Here
Partition number (1-4, default 1): 1
First sector (2048-xxx, default 2048): ->click 'enter;
Last sector, +sectors or +size{K,M,G,T,P} (2048-xxx, default xxx): ->click 'enter;

Created a new partition 1 of type 'Linux' and of size 40 GiB.

Command (m for help): wq ->Here
The partition table has been altered.
Calling ioctl() to re-read partition table.
Syncing disks.
```
### list the drive
```
$ fdisk -l
```
### format the drive
```
$ mkfs.ext3 /dev/vdb1  
```
### create mount folder
```
$ mkdir /data_drive_0
```
### automatic mount at boot time
```
$ echo '/dev/vdb1 /data_drive_0 ext3 defaults 0 0' >> /etc/fstab 
```
### mount all drive
```
$ mount -a
```
### view the mounted list
```
$ df -h
-> /dev/vdb1      39G   73M  39G   1% /data_drive_0
```

### Log htop log
```
ps auxf > `date +\%Y\%m\%d\%H\%M\%S`.csv
```

### Apache && PHPMyAdmin setting
php.ini, upload size
```
max_execution_time = 5000
max_input_time = 5000
memory_limit = 1000M
post_max_size = 750M
upload_max_filesize = 750M
```
phpmyadmin/libraries/config.default.php, timeout limit
```
$cfg['ExecTimeLimit'] = 0;
```

# resize ubuntu disk
```
ref: 
https://arstech.net/resize-linux-partition-command-line/
https://community.spiceworks.com/topic/2325763-how-can-i-make-ubuntu-vg-ubuntu-lv-consume-the-entire-disk-space-available
```
### sudo fdisk -l
### take snapshot or back whole disk first
### sudo fdisk /dev/sda
```
1.type: p
2.type: d
3.remove /dev/sda3 by type 3
4.type: n
5.add new /dev/sda3 by type 3
6.type default enter for First sector,Last sector
7.type: w
8.sudo reboot
9.sudo pvresize /dev/sda3
10.sudo lvresize -l +100%FREE /dev/mapper/ubuntu--vg-ubuntu--lv
11.sudo resize2fs /dev/mapper/ubuntu--vg-ubuntu--lv
12.sudo reboot
```
