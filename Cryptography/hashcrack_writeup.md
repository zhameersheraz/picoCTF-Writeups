# hashcrack — Writeup

**Challenge:** hashcrack  
**Category:** Cryptography  
**Difficulty:** Easy                                                                                                                               Platform: picoCTF 2025  
**Writeup by:** zham  
**Flag:** picoCTF{UseStr0nG_h@shEs_&PaSswDs!_5b836723}  

---

## Description

> A company stored a secret message on a server which got breached due to the admin using weakly hashed passwords. Can you gain access to the secret stored within the server? Access the server using nc verbal-sleep.picoctf.net 49490

**Hint shown in challenge:** Understanding hashes is very crucial. Read more here.

## Background Knowledge (Read This First!)

### What are Password Hashes?

A hash is a one-way function — you can hash a password, but you cannot reverse it directly. However, if the password is weak and common, it will exist in a pre-computed database of hashes called a **rainbow table**. Paste the hash in, get the password out.

### Common Hash Types

| Hash | Length | Example |
|---|---|---|
| MD5 | 32 chars | 482c811da5d5b4bc6d497ffa98491e38 |
| SHA-1 | 40 chars | b7a875fc1ea228b9061041b7cec4bd3c52ab3ce3 |
| SHA-256 | 64 chars | 916e8c4f79b25028... |

### What is CrackStation?

CrackStation (https://crackstation.net/) maintains a massive database of pre-computed hashes. If the password behind a hash is weak and common, CrackStation cracks it instantly with no setup required.

## Solution

### Step 1 — Connect to the Server

![Terminal session showing the solve](assets/hashcrack/session.png)

```bash
┌──(zham㉿kali)-[~]
└─$ nc verbal-sleep.picoctf.net 49490
Welcome!! Looking For the Secret?
We have identified a hash: 482c811da5d5b4bc6d497ffa98491e38
Enter the password for identified hash:
```

### Step 2 — Crack the First Hash (MD5)

I pasted 482c811da5d5b4bc6d497ffa98491e38 into CrackStation.

- **Type:** MD5
- **Password:** password123
```bash
Enter the password for identified hash: password123
Correct! You've cracked the MD5 hash with no secret found!
Flag is yet to be revealed!! Crack this hash: b7a875fc1ea228b9061041b7cec4bd3c52ab3ce3
```

### Step 3 — Crack the Second Hash (SHA-1)

I pasted b7a875fc1ea228b9061041b7cec4bd3c52ab3ce3 into CrackStation.

- **Type:** SHA-1
- **Password:** letmein
```bash
Enter the password for the identified hash: letmein
Correct! You've cracked the SHA-1 hash with no secret found!
Almost there!! Crack this hash: 916e8c4f79b25028c9e467f1eb8eee6d6bbdff965f9928310ad30a8d88697745
```

### Step 4 — Crack the Third Hash (SHA-256)

I pasted 916e8c4f79b25028c9e467f1eb8eee6d6bbdff965f9928310ad30a8d88697745 into CrackStation.

- **Type:** SHA-256
- **Password:** qwerty098
```bash
Enter the password for the identified hash: qwerty098
Correct! You've cracked the SHA-256 hash with a secret found.
The flag is: picoCTF{UseStr0nG_h@shEs_&PaSswDs!_5b836723}
```

Got the flag.

## Tools Used

| Tool | Purpose |
|---|---|
| nc (netcat) | Connect to the server |
| CrackStation | Online hash cracker |
| hashcat (alternative) | Command-line hash cracker |

## Key Takeaways

- Hashing is not encryption — hashes are one-way, encryption is two-way and reversible with a key
- Weak passwords are vulnerable regardless of which hash algorithm is used
- Rainbow tables make cracking common passwords instant
- Always add a salt (random data appended before hashing) to prevent rainbow table attacks
- Common weak passwords that show up constantly: password123, letmein, qwerty, 123456, admin

## Alternative Method — hashcat

```bash
┌──(zham㉿kali)-[~]
└─$ echo "482c811da5d5b4bc6d497ffa98491e38" > hash.txt

┌──(zham㉿kali)-[~]
└─$ hashcat -m 0 hash.txt /usr/share/wordlists/rockyou.txt
# -m 0    = MD5
# -m 100  = SHA-1
# -m 1400 = SHA-256
```
