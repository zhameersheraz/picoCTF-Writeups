# HashingJobApp — Beginner picoMini 2022 Writeup

**Challenge:** HashingJobApp  
**Category:** General Skills  
**Difficulty:** Easy  
**Platform:** Beginner picoMini 2022  
**Writeup by:** zham  
**Flag:** picoCTF{4ppl1c4710n_r3c31v3d_3eb82b73}  

---

## Description

“If you want to hash with the best, beat this test!”

```bash
nc saturn.picoctf.net 64790
```

**Hint:** You can use a commandline tool or web app to hash text.

## Background Knowledge (Read This First!)

### What is MD5?

MD5 is a hash function that takes any input and produces a fixed 32-character hex string. It is a one-way function — you cannot reverse it. It is fast to compute, which is why this challenge uses it as a speed test.

Example: leeches → 1719980de08011881ae8f13c90baaa92

### What is echo -n + md5sum?

On Linux, you can hash any string from the terminal:

```bash
echo -n 'sometext' | md5sum
```

The -n flag is critical — without it, echo adds a newline character at the end of the string which changes the hash entirely. Always use -n when hashing strings.

### Why can’t you solve this manually?

The server has a very short timer. By the time you read the word, switch terminal, run md5sum, copy the hash, and paste it back — the timer has already expired. The server also asks multiple rounds in a row. Automation with a script is required.

### What is a Python socket?

A socket is a connection between two computers over a network. Python’s socket library lets you open a TCP connection the same way nc does, but you can read data, process it, and send a response all in code — in milliseconds.

## Prerequisites

- Kali Linux
- Tools: nc, python3, nano

## Attack Chain Summary

```bash
nc → timer expires before manual answer is possible
    |
Write Python socket script → connects, reads word, hashes instantly, sends answer
    |
Script loops through multiple rounds → picoCTF flag printed
```

## Tools Used

| Tool | Purpose |
|---|---|
| nc | Initial test connection |
| python3 socket | Automate the TCP connection |
| python3 hashlib.md5 | Hash each word instantly |
| nano | Save the multi-line script |

## Key Takeaways

- When a netcat challenge has a timer, automate it — Python’s socket library replicates nc and responds in milliseconds
- Always use echo -n when hashing strings — without -n, the trailing newline changes the hash
- hashlib.md5(word.encode()).hexdigest() is the standard Python one-liner for MD5 hashing
- data.split("'")[1] is a clean way to extract text between quotes — a useful pattern for parsing CTF server output

## Step 1 — Try Manually to Understand What is Happening

![Terminal session showing the solve](assets/HashingJobApp/session.png)

```bash
┌──(zham㉿kali)-[~]
└─$ nc saturn.picoctf.net 64790
Please md5 hash the text between quotes, excluding the quotes: 'leeches'
Answer:
Time's up. Press Ctrl-C to disconnect.
```

The timer expires before I can hash and paste. I need a script.

## Step 2 — Write the Solve Script

```bash
┌──(zham㉿kali)-[~]
└─$ nano solve.py
```

I paste this inside:

```bash
import socket, hashlib

s = socket.socket()
s.connect(('saturn.picoctf.net', 64790))
s.settimeout(10)

while True:
    try:
        data = s.recv(1024).decode()
        print(data)
        if 'picoCTF' in data:
            break
        if "'" in data:
            word = data.split("'")[1]
            hash = hashlib.md5(word.encode()).hexdigest()
            print('Sending:', hash)
            s.send((hash + '\n').encode())
    except:
        break
```

I save with Ctrl+X, Y, Enter.

How the script works:

- data.split("'")[1] — splits on the single quote character and takes index 1, which is the word between the quotes
- hashlib.md5(word.encode()).hexdigest() — hashes the word using MD5 and returns the 32-character hex string
- s.send((hash + '\n').encode()) — sends the hash back with a newline, same as pressing Enter
- The loop breaks when picoCTF appears in the server response

## Step 3 — Run the Script

![The flag in the terminal output](assets/HashingJobApp/flag.png)

```bash
┌──(zham㉿kali)-[~]
└─$ python3 solve.py
Please md5 hash the text between quotes, excluding the quotes: 'a morgue'
Answer:
Sending: 1c5d1684ae8cd2f62a070044e5fc40c7
Correct.
Please md5 hash the text between quotes, excluding the quotes: 'assembly lines'
Answer:
Sending: f8ad2642937fc973fb27821a6c047e7e
Correct.
Please md5 hash the text between quotes, excluding the quotes: 'jelly beans'
Answer:
Sending: cb7d86ece76c57eac5ed18420ca67ea0
Correct.
picoCTF{4ppl1c4710n_r3c31v3d_3eb82b73}
```

## Flag

```bash
picoCTF{4ppl1c4710n_r3c31v3d_3eb82b73}
```

Decoded: “application received” — you passed the hashing job application.

## Alternative — Manual Hash Command (too slow but good to know)

```bash
echo -n 'word' | md5sum
```

This works fine for understanding MD5 but is too slow for this challenge due to the timer.

## How the Script Works

```python
word = data.split("'")[1]
```
Splits the server response on the `'` character and takes index `[1]` — the word between the quotes.

```python
hash = hashlib.md5(word.encode()).hexdigest()
```
Hashes the word using MD5 and returns the 32-character hex digest.

```python
s.send((hash + '\n').encode())
```
Sends the hash back to the server with a newline (equivalent to pressing Enter).

```python
if 'picoCTF' in data:
    break
```
Stops the loop once the flag appears in the server response.

---

## Alternative Method — One-liner manual hash (too slow but good to know)

```bash
echo -n 'word' | md5sum
```

This is how you would hash a single word manually. It works fine for understanding MD5, but is too slow for this challenge due to the timer.

---
