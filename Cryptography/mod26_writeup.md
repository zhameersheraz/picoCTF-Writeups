# Mod 26 — Writeup

**Challenge:** Mod 26  
**Category:** Cryptography  
**Difficulty:** Easy                                                                                                                               Platform: picoCTF 2021  
**Writeup by:** zham  
**Flag:** picoCTF{next_time_I'll_try_2_rounds_of_rot13_45559abd}  

---

## Description

> Cryptography can be easy, do you know what ROT13 is?
Download the file: values.txt

**Hint shown in challenge:** This can be solved online if you don't want to do it by hand!

## Background Knowledge (Read This First!)

### What is ROT13?

ROT13 (Rotate by 13) is a special case of the Caesar cipher that shifts each letter by 13 positions in the alphabet. Since the alphabet has 26 letters, applying ROT13 twice returns the original text — making it its own inverse.

```bash
a -> n -> a  (shift 13, shift 13 again = back to start)
```

Example:

```bash
p -> c
i -> v
c -> p
o -> b

picoCTF becomes cvpbPGS
```

The challenge title “Mod 26” is the mathematical hint — ROT13 is just addition modulo 26, wrapping around after Z back to A.

### Note

No extra libraries needed — only built-in Linux commands are used.

## Solution

### Step 1 — Navigate to the file and check it

I downloaded values.txt and moved it to my downloads folder, then checked what kind of file it was.

![Terminal session showing the solve](assets/Mod-26/session.png)

```bash
┌──(zham㉿kali)-[~]
└─$ cd /media/sf_downloads

┌──(zham㉿kali)-[/media/sf_downloads]
└─$ exiftool values.txt
File Name                       : values.txt
File Type                       : TXT
MIME Type                       : text/plain
```

Plain text file, nothing unusual.

### Step 2 — Read the file contents

```bash
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ strings values.txt
cvpbPGS{arkg_gvzr_V'yy_gel_2_ebhaqf_bs_ebg13_45559noq}
```

The structure cvpbPGS{...} immediately looks like picoCTF{...} shifted — that is ROT13.

### Step 3 — Decode with ROT13 using the caesar command

![The flag in the terminal output](assets/Mod-26/flag.png)

```bash
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ echo "cvpbPGS{arkg_gvzr_V'yy_gel_2_ebhaqf_bs_ebg13_45559noq}" | caesar
picoCTF{next_time_I'll_try_2_rounds_of_rot13_45559abd}
```

Got the flag.

## Tools Used

| Tool | Purpose |
|---|---|
| exiftool | Check file type and metadata |
| strings | Read file contents |
| caesar (bsdgames) | Decode the ROT13 cipher |

## Key Takeaways

- ROT13 is a Caesar cipher with a fixed shift of 13 — applying it twice returns the original text
- The caesar command from bsdgames tries all 25 Caesar shifts, so ROT13 is just one option it shows
- The tr command is a quick built-in Linux way to apply ROT13 without installing anything extra
- The flag itself hints at the lesson: “2 rounds of rot13” would just bring you back to the ciphertext
- ROT13 is not real encryption — it offers zero security and is trivially reversible

## Alternative Methods

**Method 1 — tr command (Linux built-in)**

```bash
echo "cvpbPGS{arkg_gvzr_V'yy_gel_2_ebhaqf_bs_ebg13_45559noq}" | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

**Method 2 — Python**

```bash
import codecs
cipher = "cvpbPGS{arkg_gvzr_V'yy_gel_2_ebhaqf_bs_ebg13_45559noq}"
print(codecs.decode(cipher, 'rot_13'))
```

**Method 3 — CyberChef (online)**

Go to https://gchq.github.io/CyberChef/, paste the ciphertext, and add the “ROT13” recipe.
