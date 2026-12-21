---
title: Filesystem Hierarchy Standard (FHS)
topic: Linux
subtopic: Filesystem Hierarchy Standard (FHS)
order: 1
---

Everything hangs from one tree starting at `/`. There are no drive letters, other disks are mounted somewhere inside it.

| Directory | Purpose |
| --- | --- |
| `/` | The root of the tree. Every path starts here. |
| `/home` | One folder per user for their personal files and settings. |
| `/etc` | System-wide configuration files (`fstab`, `passwd`, `hosts`). |
| `/var` | Data that changes while the system runs: logs (`/var/log`), caches, mail, spools. |
| `/usr` | Most installed programs, libraries and docs. Read-only in normal use. |
| `/tmp` | Temporary files. Usually cleared on reboot. |
| `/bin` | Essential commands needed by every user (`ls`, `cp`, `cat`). |
| `/sbin` | Essential commands for system administration (`fdisk`, `reboot`). |
| `/dev` | Device files. Hardware shows up as files (`/dev/sda`, `/dev/null`). |
| `/root` | Home folder of the `root` user. Not under `/home`. |
| `/proc` | Virtual files exposing running processes and kernel info. Not on disk. |
| `/boot` | Kernel and bootloader files needed to start the system. |
| `/opt` | Optional, self-contained third-party software. |
| `/mnt` | Convention for manually mounted filesystems. |
| `/lib` | Shared libraries needed by `/bin` and `/sbin`. |
| `/sys` | Virtual files exposing hardware and kernel settings. Not on disk. |
| `/media` | Automatically mounted removable media (USB drives, discs). |
| `/run` | Runtime data since boot (PID files, sockets). Not on disk. |
| `/srv` | Data served by this machine (web, FTP). |
