# The Numbers — Writeup

**Challenge:** The Numbers  
**Category:** Cryptography  
**Difficulty:** Easy                                                                                                                               Platform: picoCTF 2019  
**Writeup by:** zham  
**Flag:** PICOCTF{THENUMBERSMASON}  

---

## Description

> The numbers… what do they mean?
Download the file: numbers.png

**Hint shown in challenge:** The flag is in the format PICOCTF{}

## Background Knowledge (Read This First!)

### What is the A1Z26 Cipher?

The A1Z26 cipher is one of the simplest ciphers — it replaces each letter with its position number in the alphabet:

```bash
A=1, B=2, C=3, D=4 ... Z=26
```

No keys, no math, just a direct number-to-letter mapping. The hint in the challenge that the flag is PICOCTF{} is a big clue — you can immediately verify P=16, I=9, C=3 and confirm the encoding.

## Solution

### Step 1 — Open the image

I downloaded numbers.png and opened it. The image showed a series of numbers arranged in rows:

```bash
16 9 3 15 3 20 6 { 20 8 5
14 21 13 2 5 18 19 13 1
19 15 14 }
```

The { and } characters are there literally — they are not encoded. This confirmed the flag follows the PICOCTF{...} format.

### Step 2 — Decode the numbers using A1Z26

Each number maps directly to its alphabet position:

```bash
16 -> P
9  -> I
3  -> C
15 -> O
3  -> C
20 -> T
6  -> F
20 -> T
8  -> H
5  -> E
14 -> N
21 -> U
13 -> M
2  -> B
5  -> E
18 -> R
19 -> S
13 -> M
1  -> A
19 -> S
15 -> O
14 -> N
```

I used dcode.fr to decode it quickly: https://www.dcode.fr/letter-number-cipher

Output: PICOCTFTHENUMBERSMASON

### Step 3 — Add the brackets

Adding the { and } as shown in the image:

```bash
PICOCTF{THENUMBERSMASON}
```

Got the flag.

## Tools Used

| Tool | Purpose |
|---|---|
| Image Viewer | Open and read numbers.png |
| dcode.fr | Decode the A1Z26 number cipher |

## Key Takeaways

- A1Z26 is a simple substitution cipher where numbers replace letters (A=1, B=2 … Z=26)
- The { and } in the image were literal characters — not encoded — which is a useful anchor for confirming you have the right cipher
- The hint “PICOCTF{}” is basically giving away P=16, I=9, C=3 for free — always check those first before trying other ciphers
- dcode.fr is a very useful online tool for identifying and decoding many types of ciphers when you are not sure which one is being used
- “THE NUMBERS MASON” is a reference to the interrogation scene in Call of Duty: Black Ops

## Alternative Methods

**Method 1 — Python**

```bash
numbers = [16,9,3,15,3,20,6,20,8,5,14,21,13,2,5,18,19,13,1,19,15,14]
flag = ''.join([chr(n + 64) for n in numbers])
print(f"PICOCTF{{{flag}}}")
```

**Method 2 — Manual decoding**

Use the alphabet directly: A=1, B=2, C=3 ... Z=26 and count each number to its letter. Slow but works fine for a short flag.

**Method 3 — CyberChef**

Paste the numbers into CyberChef and use the “A1Z26 Cipher Decode” recipe. Note: CyberChef cannot handle the literal { and } characters, so strip those out first and add them back manually after.
