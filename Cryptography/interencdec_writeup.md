# interencdec — Writeup

**Challenge:** interencdec  
**Category:** Cryptography  
**Difficulty:** Easy                                                                                                                               Platform: picoCTF 2024  
**Writeup by:** zham  
**Flag:** picoCTF{caesar_d3cr9pt3d_890d2379}  

---

## Description

> Can you get the real meaning from this file? Download the file here.

**Hint shown in challenge:** Engaging in various decoding processes is of utmost importance

## Background Knowledge (Read This First!)

### What is Base64?

Base64 converts binary data into readable ASCII text. It is not encryption — it is encoding, and it is trivially reversible. Common indicators: the string ends with = or ==, and only uses the characters A-Z, a-z, 0-9, +, /.

### What is Caesar Cipher?

The Caesar cipher shifts each letter by a fixed number of positions. This challenge uses a shift of 7. The caesar command from the bsdgames package tries all 25 possible shifts at once and prints each result — you just read off the one that makes sense.

### The Encoding Layers in This Challenge

```bash
enc_flag → Base64 → Python bytes literal → Base64 → Caesar cipher → Flag
```

There are two Base64 layers and a Caesar cipher layer. Each layer has to be peeled off one at a time.

## Solution

### Step 1 — Examine the File

I downloaded the file and checked what it was.

![Terminal session showing the solve](assets/interencdec/session.png)

```bash
┌──(zham㉿kali)-[~]
└─$ cd /media/sf_downloads

┌──(zham㉿kali)-[/media/sf_downloads]
└─$ exiftool enc_flag
File Name                       : enc_flag
File Type                       : TXT
MIME Type                       : text/plain
```

### Step 2 — Read the File Contents

```bash
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ strings enc_flag
YidkM0JxZGtwQlRYdHFhR3g2YUhsZmF6TnFlVGwzWVROclh6ZzVNR3N5TXpjNWZRPT0nCg==
```

The trailing == is a dead giveaway for Base64.

### Step 3 — First Base64 Decode

```bash
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ echo "YidkM0JxZGtwQlRYdHFhR3g2YUhsZmF6TnFlVGwzWVROclh6ZzVNR3N5TXpjNWZRPT0nCg==" | base64 -d
b'd3BqdkpBTXtqaGx6aHlfazNqeTl3YTNrXzg5MGsyMzc5fQ=='
```

That output is a Python bytes literal — the b'...' wrapper is just Python syntax. The actual Base64 string to decode is the content inside the quotes.

### Step 4 — Second Base64 Decode

```bash
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ echo "d3BqdkpBTXtqaGx6aHlfazNqeTl3YTNrXzg5MGsyMzc5fQ==" | base64 -d
wpjvJAM{jhlzhy_k3jy9wa3k_890k2379}
```

The structure wpjvJAM{...} looks a lot like picoCTF{...} — the format is right but the letters are shifted. That means Caesar cipher.

### Step 5 — Caesar Cipher Decode

![The flag in the terminal output](assets/interencdec/flag.png)

```bash
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ sudo apt install bsdgames

┌──(zham㉿kali)-[/media/sf_downloads]
└─$ echo "wpjvJAM{jhlzhy_k3jy9wa3k_890k2379}" | caesar
picoCTF{caesar_d3cr9pt3d_890d2379}
```

Got the flag.

## Tools Used

| Tool | Purpose |
|---|---|
| exiftool | Check file type and metadata |
| strings | Read file contents |
| base64 -d | Decode Base64 strings |
| caesar (bsdgames) | Brute-force all 25 Caesar shifts at once |

## Key Takeaways

- Always look for multiple layers of encoding — one decode is rarely enough in CTF challenges
- b'...' in output means Python bytes literal — strip the wrapper and decode the inner string separately
- Base64 is not encryption, it is encoding, and it is trivially reversible
- The caesar command from bsdgames prints all 25 ROT shifts at once — just read which one gives readable output
- The hint “engaging in various decoding processes” is a direct signal that there are multiple layers

## Decoding Summary

| Layer | Input | Output |
|---|---|---|
| 1 | Raw file | Base64 string |
| 2 | Base64 decode | Python bytes b'...' wrapping another Base64 string |
| 3 | Base64 decode (inner) | Caesar-ciphered text |
| 4 | Caesar decode | picoCTF{caesar_d3cr9pt3d_890d2379} |
