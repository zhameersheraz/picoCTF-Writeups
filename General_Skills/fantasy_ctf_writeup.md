# FANTASY CTF — picoCTF 2025 Writeup

**Challenge:** FANTASY CTF  
**Category:** General Skills  
**Difficulty:** Easy  
**Platform:** picoCTF 2025  
**Writeup by:** zham  
**Flag:** picoCTF{m1113n1um_3d1710n_1e2b417a}  

---

## Description

“Play this short game to get familiar with terminal applications and some of the most important rules in scope for picoCTF.”

```bash
nc verbal-sleep.picoctf.net 52341
```

**Hint:** When a choice is presented like [a/b/c], choose one — for example: a — then press Enter.

## Background Knowledge (Read This First!)

### What is Netcat?

Netcat (nc) is a networking utility for reading from and writing to network connections. Basic usage:

```bash
nc hostname port
```

It is the standard tool for connecting to CTF challenge servers that present an interactive terminal session.

### picoCTF Rules (what this challenge teaches)

The game is built around the official rules of the competition. Choosing the wrong option triggers a warning from Nyx, the in-game guide. The correct answers are:

- One account per person — never register multiple accounts
- No account sharing — each person must use their own account
- No flag sharing — never share flags with other competitors during the competition
- No cheating — solve challenges yourself, do not search for flags online
- Writeup timing — wait until after winners are announced to publish writeups

## Prerequisites

- Kali Linux
- Tools: nc

## Attack Chain Summary

```bash
nc verbal-sleep.picoctf.net 52341 → interactive game starts
    |
Choice 1: c (register single private account)
    |
Choice 2: a (play the game)
    |
Progress bar completes → flag printed
```

## Tools Used

| Tool | Purpose |
|---|---|
| nc | Connect to the challenge server |

## Key Takeaways

- One account per person — multiple accounts means disqualification
- Never share flags during the competition — it ruins the event for others
- Publish writeups responsibly — wait until after the competition ends
- Netcat (nc hostname port) is the standard way to connect to picoCTF challenge servers

## Step 1 — Connect to the Server

![Terminal session showing the solve](assets/FANTASY-CTF/session.png)

```bash
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ nc verbal-sleep.picoctf.net 52341
```

The challenge presents an interactive fiction game set in the year 3025. I press Enter to progress through the story dialogue.

## Step 2 — First Choice: Account Registration

```bash
Options:
A) Register multiple accounts
B) Share an account with a friend
C) Register a single, private account
[a/b/c] > c
```

I choose c. Nyx warns that registering multiple accounts has been grounds for disqualification for 1,000 years.

## Step 3 — Second Choice: Finding the Flag

```bash
Options:
A) Play the game
B) Search the Ether for the flag
[a/b] > a
```

I choose a. Nyx says “You never want to share flags or artifact downloads.”

## Step 4 — Get the Flag

After playing the game a progress bar appears and completes. The story concludes:

```bash
"Thanks, Nyx! Here's the flag I found: picoCTF{m1113n1um_3d1710n_1e2b417a}"
```

## Flag

```bash
picoCTF{m1113n1um_3d1710n_1e2b417a}
```

The game is set in 3025, making it the “millennium edition” — hence the flag name.
