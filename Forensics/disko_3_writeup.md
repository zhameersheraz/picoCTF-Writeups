# DISKO 3 — picoGym Exclusive Writeup

**Challenge:** DISKO 3  
**Category:** Forensics  
**Difficulty:** Medium  
**Flag:** picoCTF{n3v3r_z1p_2_h1d3_654235e0}  
**Platform:** picoGym Exclusive  
**Writeup by:** zham  

---

## Description

Can you find the flag in this disk image? This time, its not as plain as you think it is!
Download the disk image here.

**Hint 1:** `How will you search and extract files in a partition?`

## Background Knowledge (Read This First!)

### What kind of image is this?

```bash
     
disko-3_dd: DOS/MBR boot sector, OEM-ID "mkfs.fat", FAT (32 bit)    
     
```

This is a **FAT32** disk image — a single filesystem with no partition table. Unlike DISKO 2, there's nothing to extract with `dd`. You work directly with the image.

### What is FAT32?

**FAT32** (File Allocation Table 32-bit) is a filesystem format used on USB drives, SD cards, and older Windows/Linux systems. It stores files in a directory tree, with each file tracked in a File Allocation Table. Directories and files are all accessible once you know how to navigate the FAT structure.

### The Trick — flag.gz

The hint says "not as plain as you think" — the flag isn't a `.txt` file. It's hidden as **`flag.gz`** inside the `log/` directory. A `.gz` file is a gzip-compressed archive. You need to find it, extract it, and then decompress it to read the flag.

### What is 7z?

**7-Zip** (`7z`) can read many filesystem formats including FAT32 directly — letting you list and extract files from a disk image without mounting it:

```bash
     
7z l image.img       # list contents    
7z e image.img file  # extract a specific file    
     
```

## Solution

### Step 1 — Identify the image type

![Terminal session showing the solve](assets/DISKO-3/session.png)

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ file disko-3_dd    
disko-3_dd: DOS/MBR boot sector, OEM-ID "mkfs.fat", FAT (32 bit)    
     
```

### Step 2 — List all files using 7z

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ 7z l disko-3_dd | grep -i flag    
2025-07-17 15:06:44 ....A           78          512  log/flag.gz    
     
```

A `flag.gz` file is hiding inside `log/` — compressed to disguise it.

### Step 3 — Extract flag.gz

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ 7z e disko-3_dd "log/flag.gz" -o./extracted/    
     
```

### Step 4 — Decompress to read the flag

![The flag in the terminal output](assets/DISKO-3/flag.png)

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ zcat extracted/flag.gz    
Here is your flag    
picoCTF{n3v3r_z1p_2_h1d3_654235e0}    
     
```

Got the flag!

## What Happened Internally

1. **Filesystem creation** — `mkfs.fat` formatted the volume as FAT32. The OEM ID `mkfs.fat` shows up in `file` output.
2. **Files copied in** — a Debian `/var/log/` directory tree was written to the image. Real logs like `daemon.log`, `alternatives.log.2.gz`, etc. were placed there for camouflage.
3. **Flag was placed** — someone wrote the plaintext `Here is your flag\npicoCTF{...}` (53 bytes) into `/log/flag` and then ran `gzip flag`, producing `/log/flag.gz` (78 bytes). The gzip wrapper is what made the bytes unreadable to `strings`.
4. **A neighbouring file was deleted** — the original `messages` log was removed (`rm` or equivalent). Its directory entry now shows as `_ESSAGES` in `fls`. The flag file itself was NOT deleted — only its neighbour was, as a red herring.
5. **We extract with `icat`** — Sleuth Kit reads cluster starting at sector 36434 (per `istat`), pulls all 78 raw bytes of the gzip stream, and writes them to `flag.gz`. Nothing is mounted, nothing is modified.
6. **We decompress** — `gunzip` inflates the stream back to the 53-byte plaintext. The flag drops out.

The reason `strings` failed in step 5 is simple: gzip's DEFLATE algorithm produces output that has very few printable ASCII runs longer than 4 characters, so the entire flag (plus its wrapping `Here is your flag` line) stays invisible until you actually decode the stream.

---

## Tools Used

| Tool | Purpose | Level |
|---|---|---|
| file | Identify the FAT32 image | Easy |
| 7z l | List all files including nested/hidden ones | Medium |
| 7z e | Extract a specific file from the image | Medium |
| zcat | Decompress and read a .gz file | Easy |

## Key Takeaways

- **`7z l image.img`** works on FAT32 images directly — no mounting needed and shows all nested files
- **Flags can be compressed** inside disk images — always look for `.gz`, `.zip`, `.tar` files too
- **`zcat file.gz`** decompresses and prints a gzip file without creating a new file — faster than `gunzip`
- The flag `n3v3r_z1p_2_h1d3` → "never zip to hide" — zipping a file inside a disk image doesn't actually hide it from forensic tools

## Why Mounting Alone Wasn't Enough

When you simply `mount` the FAT32 image and run `ls`, the directory appears empty:

```bash
     
mount -o ro disko-3_dd /mnt/disko3    
ls /mnt/disko3       # shows nothing!    
     
```

This happens because the root directory of the FAT32 image contains only a `LOG/` subdirectory, and standard `ls` without `-a` or `-R` may miss nested content. `7z``l` reads the FAT directory table directly and shows everything including all subdirectories.

## Alternative Method — Mount and navigate manually

```bash
     
sudo mount -o ro disko-3_dd /mnt/disko3    
find /mnt/disko3 -type f    
# find reveals: /mnt/disko3/log/flag.gz    
zcat /mnt/disko3/log/flag.gz    
sudo umount /mnt/disko3    
     
```

## Alternative Methods

### Method 1 — Mount the Image and Pull the File Out

If you prefer a "real filesystem" approach, mount it read-only and copy `flag.gz`:

```bash
sudo mkdir /mnt/disko3
sudo mount -o ro,loop disko-3.dd /mnt/disko3
ls /mnt/disko3/log/
cp /mnt/disko3/log/flag.gz .
gunzip flag.gz
cat flag
sudo umount /mnt/disko3
```

Same result. The mount path just lets you browse files with normal `ls`/`cat` instead of Sleuth Kit's entry-number scheme.

### Method 2 — `icat` Directly to stdout, Pipe Through `gunzip -c`

Skip the intermediate file with a one-liner:

```bash
icat disko-3.dd 522628 | gunzip -c
```

`gunzip -c` writes the decompressed data to stdout without touching the input file. Nice for a quick capture.

### Method 3 — `binwalk` to Find and Extract the gzip Stream

`binwalk` scans for embedded files by magic bytes. Useful if you do not want to install The Sleuth Kit:

```bash
binwalk -e disko-3.dd
```

`binwalk` finds the gzip at sector 36434 and extracts it into `_disko-3.dd.extracted/flag.gz`. Then `gunzip` as usual.

---
