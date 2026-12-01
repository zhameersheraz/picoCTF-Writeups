# 13 — Writeup

**Challenge:** 13  
**Category:** Cryptography  
**Difficulty:** Easy                                                                                                                               Platform: picoCTF 2019  
**Writeup by:** zham  
**Flag:** picoCTF{not_too_bad_of_a_problem}  

---

## Description

> Cryptography can be easy, do you know what ROT13 is? cvpbPGS{abg_gbb_onq_bs_n_ceboyrz}

## Background Knowledge (Read This First!)

### What is ROT13?

ROT13 is a substitution cipher that shifts every letter by 13 positions in the alphabet. Since the alphabet has 26 letters, ROT13 is its own inverse — you apply it once to encode, and again to decode, and you get back the original.

```bash
c → p
v → i
p → c
b → o
P → C
G → T
S → F
```

So cvpbPGS becomes picoCTF.

### Note

No extra libraries needed for this one — a single built-in Linux command is enough.

## Solution

### Step 1 — Identify the Cipher

The ciphertext was given directly in the challenge description:

```bash
cvpbPGS{abg_gbb_onq_bs_n_ceboyrz}
```

The challenge title is **13** and it mentions ROT13 in the description — the cipher is ROT13, no guessing needed.

### Step 2 — Decode with ROT13

I opened a terminal and ran:

![Terminal session showing the solve](assets/13/session.png)

```bash
┌──(zham㉿kali)-[~]
└─$ echo "cvpbPGS{abg_gbb_onq_bs_n_ceboyrz}" | caesar
picoCTF{not_too_bad_of_a_problem}
```

Got the flag.

## Tools Used

| Tool | Purpose |
|---|---|
| caesar (bsdgames) | Decode the ROT13 cipher |

## Key Takeaways

- ROT13 is a Caesar cipher with a fixed shift of 13
- Applying ROT13 twice returns the original text — it is its own inverse
- The challenge title “13” directly hints at the shift value
- cvpbPGS decoding to picoCTF is the classic ROT13 giveaway in picoCTF challenges
- The tr command is a quick built-in Linux approach without needing extra packages

## Alternative Methods

**Method 1 — tr command (Linux)**

```bash
echo "cvpbPGS{abg_gbb_onq_bs_n_ceboyrz}" | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

**Method 2 — Python**

```bash
import codecs
cipher = "cvpbPGS{abg_gbb_onq_bs_n_ceboyrz}"
print(codecs.decode(cipher, 'rot_13'))
```

**Method 3 — Online Tool**

Go to CyberChef (https://gchq.github.io/CyberChef/) and use the ROT13 recipe.
