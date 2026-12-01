# Glory of the Garden — Writeup

**Challenge:** Glory of the Garden  
**Category:** Forensics  
**Difficulty:** Easy                                                                                                                               Platform: picoCTF 2019  
**Writeup by:** zham  
**Flag:** picoCTF{more_than_m33ts_the_3y339cbe6dc}  

---

## Description

> This file contains more than it seems. Get the flag from garden.jpg.

**Hint shown in challenge:** What is a hex editor?

## Background Knowledge (Read This First!)

### How can text hide inside an image?

Image files (JPEG, PNG, etc.) are binary files. Text can be appended or embedded inside the binary data **without affecting how the image looks** when opened. The strings command extracts all printable ASCII strings from any file — revealing hidden messages.

### What is Steganography?

Steganography is the practice of hiding data inside other files. In this challenge, text was simply appended to the end of a JPEG image — a basic but effective hiding technique.

## Solution

### Step 1 — Download and Check the File

![Terminal session showing the solve](assets/Glory-of-the-Garden/session.png)

```bash
┌──(zham㉿kali)-[~]
└─$ cd /media/sf_downloads

┌──(zham㉿kali)-[/media/sf_downloads]
└─$ file garden.jpg
garden.jpg: JPEG image data, JFIF standard 1.01
```

It’s a valid JPEG image file.

### Step 2 — Use strings Command

![The flag in the terminal output](assets/Glory-of-the-Garden/flag.png)

```bash
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ strings garden.jpg | grep "picoCTF"
Here is a flag: picoCTF{more_than_m33ts_the_3y339cbe6dc}
```

Got the flag!

## Tools Used

| Tool | Purpose |
|---|---|
| file | Check file type |
| strings | Extract printable strings from binary files |
| Hex editor (optional) | View raw binary data |

## Key Takeaways

- Image files can contain hidden text data that is invisible when the image is opened normally
- The strings command is essential for forensics challenges
- Always check files for embedded text even if they appear to be just images
- Steganography often hides data at the end of files
- Always try basic commands (strings, file, exiftool) before complex tools
- The flag name references “more than meets the eye” — also a Transformers reference

## Alternative Method — Hex Editor

As the hint suggests, you could also use a hex editor:

- Open garden.jpg in a hex editor (https://hexed.it/)
- Scroll to the **bottom** of the file
- Look for readable ASCII text near the end
- Find: Here is a flag: picoCTF{more_than_m33ts_the_3y339cbe6dc}
```bash
# Using hexedit
hexedit garden.jpg
# Press Ctrl+E to go to the end and look for readable text
```
