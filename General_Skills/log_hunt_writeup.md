# Log Hunt — picoMini by CMU-Africa Writeup

**Challenge:** Log Hunt  
**Category:** General Skills  
**Difficulty:** Easy  
**Platform:** picoMini by CMU-Africa  
**Writeup by:** zham  
**Flag:** picoCTF{us3_y0urlinux_sk1lls_cedfa5fb}  

---

## Description

“This challenge provides a server log file that contains scattered pieces of a flag. The flag fragments are repeated throughout the log and need to be extracted and reconstructed.”

Download: server.log

## Background Knowledge (Read This First!)

### What is grep?

grep is a Linux command that searches for a pattern inside a file or stream. Combined with cat and pipes (|), it is one of the most powerful text filtering tools available. For log analysis, it lets you cut through thousands of lines to find exactly what you need.

## Prerequisites

- Kali Linux
- Tools: cat, grep

## Attack Chain Summary

```bash
cat server.log → many log lines
    |
grep INFO → narrows to INFO entries
    |
grep FLAGPART → four flag fragments visible in timestamp order
    |
Concatenate fragments → full flag
```

## Tools Used

| Tool | Purpose |
|---|---|
| cat | Display file contents |
| grep | Search for patterns in text |
| | (pipe) | Chain commands together |

## Key Takeaways

- Progressive filtering with grep cuts through large log files efficiently — go from thousands of lines to the exact entries you need in two commands
- Log analysis often requires reconstructing information from scattered fragments
- The fragments appeared in chronological order by timestamp, making reconstruction straightforward
- cat file | grep pattern is a fundamental forensics one-liner worth memorising

## Step 1 — Download the Log File

I download server.log from the challenge page.

## Step 2 — View the Log Structure

![Terminal session showing the solve](assets/Log-Hunt/session.png)

```bash
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ cat server.log
```

The log contains many entries with timestamps, log levels, and various messages. There are too many lines to read manually.

## Step 3 — Filter INFO Messages

```bash
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ cat server.log | grep INFO
```

I notice some entries contain FLAGPART in them among the INFO lines.

## Step 4 — Search for Flag Fragments

![The flag in the terminal output](assets/Log-Hunt/flag.png)

```bash
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ cat server.log | grep FLAGPART
[1990-08-09 10:00:10] INFO FLAGPART: picoCTF{us3_
[1990-08-09 10:02:55] INFO FLAGPART: y0urlinux_
[1990-08-09 10:05:54] INFO FLAGPART: sk1lls_
[1990-08-09 10:10:54] INFO FLAGPART: cedfa5fb}
```

Four distinct fragments appear in chronological order by timestamp.

## Step 5 — Reconstruct the Flag

I read the fragments in order and concatenate them:

```bash
picoCTF{us3_ + y0urlinux_ + sk1lls_ + cedfa5fb}
```

## Flag

```bash
picoCTF{us3_y0urlinux_sk1lls_cedfa5fb}
```
