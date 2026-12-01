# Glitch Cat — Beginner picoMini 2022 Writeup

**Challenge:** Glitch Cat  
**Category:** General Skills  
**Difficulty:** Easy  
**Platform:** Beginner picoMini 2022  
**Writeup by:** zham  
**Flag:** picoCTF{gl17ch_m3_n07_bda68f75}  

---

## Description

“Our flag printing service has started glitching!”

```bash
nc saturn.picoctf.net 53357
```

**Hint:** ASCII is one of the most common encodings used in programming.

## Background Knowledge (Read This First!)

### What went wrong with the flag printer?

Normally the service would print the flag as plain text. But it is “glitching” — instead of printing some characters directly, it is outputting them as Python chr() expressions. The flag is still there, just partially encoded.

### What is chr()?

chr() is a Python built-in that converts an integer (ASCII code) into its corresponding character. The numbers here are in hexadecimal with an 0x prefix:

| Expression | Hex | Decimal | Character |
|---|---|---|---|
| chr(0x62) | 62 | 98 | b |
| chr(0x64) | 64 | 100 | d |
| chr(0x61) | 61 | 97 | a |
| chr(0x36) | 36 | 54 | 6 |
| chr(0x38) | 38 | 56 | 8 |
| chr(0x66) | 66 | 102 | f |
| chr(0x37) | 37 | 55 | 7 |
| chr(0x35) | 35 | 53 | 5 |

Combined: bda68f75

## Prerequisites

- Kali Linux
- Tools: nc, python3

## Attack Chain Summary

```bash
nc → server prints glitched flag with chr() expressions
    |
Copy output → wrap in python3 -c "print(...)"
    |
Python evaluates chr() calls → full flag printed
```

## Tools Used

| Tool | Purpose |
|---|---|
| nc | Connect and receive the glitched flag output |
| python3 -c | Evaluate the chr() expressions |

## Key Takeaways

- chr(0x62) is just a character — hex ASCII values in chr() calls are trivially decoded with Python
- When the server output is valid Python, wrap it in python3 -c "print(...)" and run it directly
- The hint “ASCII is one of the most common encodings” pointed straight at the chr() / ASCII connection
- Recognising Python code embedded in server output is a useful skill for more complex CTF challenges

## Step 1 — Connect and Receive the Glitched Output

![Terminal session showing the solve](assets/Glitch-Cat/session.png)

```bash
┌──(zham㉿kali)-[~]
└─$ nc saturn.picoctf.net 53357
'picoCTF{gl17ch_m3_n07_' + chr(0x62) + chr(0x64) + chr(0x61) + chr(0x36) + chr(0x38) + chr(0x66) + chr(0x37) + chr(0x35) + '}'
```

The plain text portion is already readable. Only the last 8 characters are encoded as chr() calls. This output is valid Python string concatenation — I just need to evaluate it.

## Step 2 — Evaluate the Python Expression

I copy the output from the server and wrap it in python3 -c "print(...)":

![The flag in the terminal output](assets/Glitch-Cat/flag.png)

```bash
┌──(zham㉿kali)-[~]
└─$ python3 -c "print('picoCTF{gl17ch_m3_n07_' + chr(0x62) + chr(0x64) + chr(0x61) + chr(0x36) + chr(0x38) + chr(0x66) + chr(0x37) + chr(0x35) + '}')"
picoCTF{gl17ch_m3_n07_bda68f75}
```

## Flag

```bash
picoCTF{gl17ch_m3_n07_bda68f75}
```

Decoded: “glitch me not.”

## Alternative Methods

**Method 1 — Decode hex manually**

Each chr(0x??) is one character. Convert each hex value using the ASCII table:

```bash
0x62=98=b  0x64=100=d  0x61=97=a  0x36=54=6
0x38=56=8  0x66=102=f  0x37=55=7  0x35=53=5
```

Combine with the plain text: picoCTF{gl17ch_m3_n07_ + bda68f75 + }.

**Method 2 — Use Python****eval()**

Since the server output is valid Python, eval() executes it directly:

```bash
python3 -c "print(eval(\"'picoCTF{gl17ch_m3_n07_' + chr(0x62) + chr(0x64) + chr(0x61) + chr(0x36) + chr(0x38) + chr(0x66) + chr(0x37) + chr(0x35) + '}'\"))"
```

## What the Server Sends

```
┌──(zham㉿kali)-[~]
└─$ nc saturn.picoctf.net 53357
'picoCTF{gl17ch_m3_n07_' + chr(0x62) + chr(0x64) + chr(0x61) + chr(0x36) + chr(0x38) + chr(0x66) + chr(0x37) + chr(0x35) + '}'
```

This is valid Python string concatenation. The plain text parts are already readable — only the last 8 characters of the flag are encoded as `chr()` calls. To get the full flag, just evaluate it as Python.

---

## Alternative Method 1 — Decode hex manually

Since each `chr(0x??)` is just one character, you can decode them by hand using the ASCII table:

```
0x62 = 98  = b
0x64 = 100 = d
0x61 = 97  = a
0x36 = 54  = 6
0x38 = 56  = 8
0x66 = 102 = f
0x37 = 55  = 7
0x35 = 53  = 5
```

Combine with the plaintext prefix and suffix:
`picoCTF{gl17ch_m3_n07_` + `bda68f75` + `}` = `picoCTF{gl17ch_m3_n07_bda68f75}`

### Alternative Method 2 — Use Python `eval()`

Since the server output is valid Python, you can evaluate it directly:

```bash
python3 -c "print(eval(\"'picoCTF{gl17ch_m3_n07_' + chr(0x62) + chr(0x64) + chr(0x61) + chr(0x36) + chr(0x38) + chr(0x66) + chr(0x37) + chr(0x35) + '}'\"))"
```

`eval()` executes the string as Python code and returns the result.

### Alternative Method 3 — CyberChef

1. Open **CyberChef** → https://gchq.github.io/CyberChef/
2. For each hex value, use **From Hex** to convert manually
3. Or just use the Python method — it's faster

---
