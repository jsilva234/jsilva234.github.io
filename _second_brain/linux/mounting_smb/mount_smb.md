---
title: Mount SMB
topic: Linux
subtopic: Mounting SMB
order: 24
---

### Mount point

An empty directory where a mounted filesystem shows up.  
`/mnt` is the convention for manual mounts. It is system-wide, so services and containers can reach it (unlike a path under your home).

```bash
sudo mkdir -p /mnt/nas    # -p: no error if it already exists
```

### SMB client

Mounting an SMB share needs the CIFS client tools (Samba is the server side, not needed here).

```bash
sudo apt install cifs-utils    # Debian/Ubuntu
```

### Mount an SMB share

```bash
sudo mkdir -p /mnt/nas
sudo mount -t cifs //nas.home.arpa/share /mnt/nas \
  -o username=user,vers=3.0,uid=$(id -u),gid=$(id -g)
# asks for the password
# vers=3.0: force SMB3
# uid/gid: files appear owned by your user
```

`share` is the shared folder's name, not its path on the server.

### Unmount

```bash
sudo umount /mnt/nas
lsof +f -- /mnt/nas    # if "target is busy": what is using it
```
