# amacaah

Mount Amiga FFS compact flash cards on macOS.

macOS can't read Amiga filesystems, so this uses a lightweight Linux VM (UTM/QEMU) with USB passthrough to mount CF cards via NFS at `/Volumes/amacaah/DH0/`.

## Requirements

- macOS (Apple Silicon)
- [UTM](https://mac.getutm.app) (install the .dmg, not the App Store version)
- USB CF card reader (tested with Transcend TS-RDF8A, `8564:4000`)
- [Homebrew](https://brew.sh)

## Setup

```bash
./amacaah setup
```

Checks for UTM, installs `cdrtools` and `qemu` via Homebrew, and creates an Ubuntu 24.04 VM with AFFS support, amitools, and NFS server. Takes 2-3 minutes.

## Usage

```bash
./amacaah format              # wipe & format CF card (first time)
./amacaah mount               # mount CF card at /Volumes/amacaah/DH0/
cp game.lha /Volumes/amacaah/DH0/
./amacaah umount              # unmount and detach USB
./amacaah stop                # stop VM (optional)
```

### All commands

| Command | Description |
|---------|-------------|
| `setup` | Install deps and create VM (first time) |
| `format` | Wipe & format CF card as Amiga FFS |
| `mount` | Mount CF card at `/Volumes/amacaah/DH0/` |
| `umount` | Unmount and detach USB |
| `stop` | Stop VM |
| `ls [path]` | List files on CF card |
| `shell` | SSH into VM |
| `backup <file>` | Backup CF card to `file.img.gz` |
| `restore <file>` | Restore CF card from `file.img.gz` |
| `reset` | Delete VM and recreate from scratch |
| `status` | Show VM and mount status |

## How it works

1. UTM VM runs Ubuntu with the AFFS kernel module
2. USB card reader is passed through to the VM
3. CF card is mounted as Amiga FFS inside the VM
4. NFS exports the mount to macOS at `/Volumes/amacaah/`
5. Partition table uses Amiga RDB, created with `rdbtool` from [amitools](https://github.com/cnvogelg/amitools)
