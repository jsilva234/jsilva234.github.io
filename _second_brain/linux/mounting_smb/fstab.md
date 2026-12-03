---
title: fstab
topic: Linux
subtopic: Mounting SMB
order: 25
---

### fstab

`/etc/fstab` ("file systems table"): a plain text config file listing what to mount, where, and with which options.  
The system reads it at boot and mounts every entry.  
One entry per line, six fields:

```
<source>  <mount point>  <type>  <options>  <dump>  <pass>
```

### /etc

Where Linux keeps system-wide configuration files. Editing them needs `sudo`.

```bash
ls /etc/fstab /etc/hosts /etc/ssh/sshd_config
```

### Credentials file

A file holding the SMB login, so the password is not in `fstab` or in the command.  
`chmod 600`: only the owner (root) can read it.

```bash
sudo tee /etc/smb-cred-nas > /dev/null <<'EOF'
username=service_server_smb
password=YOUR_PASSWORD
EOF
sudo chmod 600 /etc/smb-cred-nas
```

### SMB entry in fstab

```bash
# append one line to /etc/fstab
echo "//nas.home.arpa/video /mnt/nas-home-arpa/video cifs credentials=/etc/smb-cred-nas,vers=3.0,uid=1000,gid=1000,_netdev,nofail 0 0" | sudo tee -a /etc/fstab
```

```
credentials=   file with username and password
vers=3.0       force SMB3
uid, gid       local user and group the files appear owned by (not the NAS's)
_netdev        wait for the network before mounting
nofail         boot anyway if the share is unreachable
0 0            dump and fsck pass, not used for network mounts
```

### Test fstab

Mounts every entry in `/etc/fstab` now. An error here is better than a failed boot.

```bash
sudo mount -a
findmnt /mnt/nas-home-arpa/video    # shows it if mounted
```
