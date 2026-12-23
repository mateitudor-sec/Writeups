# Storage

## Disk Layout

The server uses a single SSD (SSD0256S01) with a reported capacity of 238.5 GB.

| Partition | Size | Filesystem | Mountpoint |
|---|---:|---|---|
| `/dev/sda1` | 976 MB | vfat | `/boot/efi` |
| `/dev/sda2` | 225.2 GB | ext4 | `/` |
| `/dev/sda3` | 12.3 GB | swap | `[SWAP]` |

## Filesystems and Mounts

The server uses two mounted disk filesystems:

| Filesystem | Type | Size | Used | Available | Mountpoint |
|---|---|---:|---:|---:|---|
| `/dev/sda2` | ext4 | 221G | 97G | 113G | `/` |
| `/dev/sda1` | vfat | 975M | 9.1M | 966M | `/boot/efi` |

The root filesystem stores the operating system, applications, and server data. The EFI partition is used for booting.

## Data Directories
## Data Directories

My data is stored using two different methods:

1. Bind mounts
2. Docker volumes

The main difference is that with bind mounts, the data is managed by me, and I can choose its location. With Docker volumes, Docker manages the storage location for me.

For example, my Docker volumes are stored in `/var/lib/docker/volumes/`, while one of my bind mounts is located at `/home/mini-server/immich/library`.

## Storage Usage
Most of my storage is used by Immich, as I have lots of photos going all the way back to 2019. My SSD has a total capacity of 221 GB, of which 79 GB are used by Immich. This leaves me with 113 GB of free space. For now, this is more than enough, and I still have plenty of room for more photos and videos. However, in the future, I am thinking about upgrading my SSD to 1 TB. Not anytime soon, though.
