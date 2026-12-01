# MultiCode — picoCTF 2026 Writeup

**Challenge:** MultiCode  
**Category:** General Skills  
**Difficulty:** Easy  
**Platform:** picoCTF 2026  
**Writeup by:** zham  
**Flag:** picoCTF{nested_enc0ding_848a466b}  

---

## Description

“We intercepted a suspiciously encoded message, but it’s clearly hiding a flag. No encryption, just multiple layers of obfuscation. Can you peel back the layers and reveal the truth?”

Download: message.txt

**Hint:** The flag has been wrapped in several layers of common encodings such as ROT13, URL encoding, Hex, and Base64. Can you figure out the order to peel them back?

## Background Knowledge (Read This First!)

### What is encoding vs encryption?

This challenge is careful to say “no encryption, just obfuscation.” That distinction matters:

- Encryption uses a secret key — without the key, you cannot read the message
- Encoding is just a way of representing data in a different format — it has no key and is always fully reversible if you know the format
Base64, Hex, URL encoding, and ROT13 are all encodings — they look scrambled but anyone who knows the format can decode them instantly.

### Identifying each layer

| Clue in the data | Encoding |
|---|---|
| Ends with = or ==, uses A-Z/a-z/0-9/+/ | Base64 |
| Only characters 0-9 and a-f | Hex |
| Contains %XX sequences | URL encoding |
| Letters only, looks like shifted English | ROT13 |

The trick with multi-layer challenges is finding the correct order. The outermost layer must be removed first. Follow each output, identify what it looks like, and decode again.

## Prerequisites

- Kali Linux
- Tools: base64, xxd, python3

## Attack Chain Summary

```bash
cat message.txt → Base64 string (trailing =)
    |
base64 -d → Hex string (0-9 a-f only)
    |
xxd -r -p → URL encoded string (%7B %7D visible)
    |
urllib.parse.unquote → cvpbPGS{...} ROT13 ciphertext
    |
tr ROT13 → picoCTF{nested_enc0ding_848a466b}
```

## Tools Used

| Tool | Purpose |
|---|---|
| base64 -d | Decode the outermost Base64 layer |
| xxd -r -p | Decode the Hex layer |
| python3 urllib.parse.unquote | Decode URL-encoded characters |
| tr | Apply ROT13 |

## Key Takeaways

- Encoding is not encryption — Base64, Hex, URL, and ROT13 provide zero security; they just make data look scrambled
- Identify each layer by its visual signature before decoding — trailing = means Base64, %XX means URL encoding
- Order matters — always peel from the outside in; decoding the wrong layer first produces garbage
- CyberChef’s Magic recipe can auto-detect encoding layers — a time saver in CTFs

## Step 1 — Read the Message

![Terminal session showing the solve](assets/MultiCode/session.png)

```bash
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ cat message.txt
NjM3NjcwNjI1MDQ3NTMyNTM3NDI2MTcyNjY2NzcyNzE1ZjcyNjE3MDMwNzE3NjYxNzQ1ZjM4MzQzODZlMzQzNjM2NmYyNTM3NDQ=
```

The trailing = and the character set immediately identify this as Base64.

## Step 2 — Layer 1: Base64 Decode

```bash
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ echo "NjM3NjcwNjI1MDQ3NTMyNTM3NDI2MTcyNjY2NzcyNzE1ZjcyNjE3MDMwNzE3NjYxNzQ1ZjM4MzQzODZlMzQzNjM2NmYyNTM3NDQ=" | base64 -d
637670625047532537426172666772715f72617030717661745f3834386e3436366f253744
```

This output only contains characters 0-9 and a-f — that is Hex.

## Step 3 — Layer 2: Hex Decode

```bash
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ echo "637670625047532537426172666772715f72617030717661745f3834386e3436366f253744" | xxd -r -p
cvpbPGS%7Barfgrq_rap0qvat_848n466o%7D
```

Now I can see %7B and %7D — those are URL encoded curly braces { and }.

## Step 4 — Layer 3: URL Decode

```bash
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ python3 -c "import urllib.parse; print(urllib.parse.unquote('cvpbPGS%7Barfgrq_rap0qvat_848n466o%7D'))"
cvpbPGS{arfgrq_rap0qvat_848n466o}
```

This has the flag shape xxx{...} but the letters are shifted. The prefix cvpbPGS is picoCTF in ROT13.

## Step 5 — Layer 4: ROT13 Decode

![The flag in the terminal output](assets/MultiCode/flag.png)

```bash
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ echo "cvpbPGS{arfgrq_rap0qvat_848n466o}" | tr 'A-Za-z' 'N-ZA-Mn-za-m'
picoCTF{nested_enc0ding_848a466b}
```

## Flag

```bash
picoCTF{nested_enc0ding_848a466b}
```

## Decoding Summary

| Layer | Encoding | Clue |
|---|---|---|
| 1 | Base64 | Trailing =, A-Z/a-z/0-9 character set |
| 2 | Hex | Only 0-9 and a-f characters |
| 3 | URL | %7B and %7D visible |
| 4 | ROT13 | cvpbPGS prefix = picoCTF shifted |

## One-Shot Python Script

```bash
import base64, urllib.parse, codecs

msg = 'NjM3NjcwNjI1MDQ3NTMyNTM3NDI2MTcyNjY2NzcyNzE1ZjcyNjE3MDMwNzE3NjYxNzQ1ZjM4MzQzODZlMzQzNjM2NmYyNTM3NDQ='

l1 = base64.b64decode(msg).decode()
l2 = bytes.fromhex(l1).decode()
l3 = urllib.parse.unquote(l2)
l4 = codecs.decode(l3, 'rot_13')

print(l4)
```

## Alternative Method — CyberChef

CyberChef (https://gchq.github.io/CyberChef/) handles all four layers visually. Paste the message, add From Base64, From Hex, URL Decode, and ROT13 recipes in order. The Magic recipe can also auto-detect the encoding layers.

## The Message

```
NjM3NjcwNjI1MDQ3NTMyNTM3NDI2MTcyNjY2NzcyNzE1ZjcyNjE3MDMwNzE3NjYxNzQ1ZjM4MzQzODZlMzQzNjM2NmYyNTM3NDQ=
```

The trailing `=` and the character set immediately identify this as **Base64** — that's our starting point.

---

## Summary of Layers

| Layer | Encoding | Input (truncated) | Output (truncated) |
|-------|----------|-------------------|-------------------|
| 1 | Base64 | `NjM3Njcw...NDQ=` | `63767062...3744` |
| 2 | Hex | `63767062...3744` | `cvpbPGS%7B...%7D` |
| 3 | URL | `cvpbPGS%7B...%7D` | `cvpbPGS{...}` |
| 4 | ROT13 | `cvpbPGS{arfgrq...}` | `picoCTF{nested...}` |

---
