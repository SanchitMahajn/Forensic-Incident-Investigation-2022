# Forensic Incident Investigation (2022)

**A Linux server was compromised on 22 March 2004, around 7 PM EST.** We were handed a disk image and asked what happened. Working only from that image, we rebuilt the timeline, recovered a deleted rootkit archive, took apart its 13 executables, and wrote up how to clean the box and keep it from happening again.

![Kali Linux](https://img.shields.io/badge/Kali%20Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white)
![The Sleuth Kit](https://img.shields.io/badge/The%20Sleuth%20Kit-333?style=flat-square)
![log2timeline](https://img.shields.io/badge/log2timeline%20%2F%20plaso-333?style=flat-square)
![foremost](https://img.shields.io/badge/foremost-333?style=flat-square)

📄 **Full report:** [Forensic Investigation.pdf](Forensic%20Investigation.pdf)

---

## What happened: the reconstructed attack

```mermaid
sequenceDiagram
    autonumber
    actor A as Attacker
    participant S as sshd (OpenSSH 2.x)
    participant H as Linux server
    participant X as External mailbox

    A->>S: 18:45:54: SSH CRC32 compensation buffer overflow
    A->>H: Port sweep from 33902 upward
    A->>H: 18:57:14: connects on port 33902 (root shell)
    A->>H: Downloads & runs lk.tgz rootkit
    H->>H: Creates user + group "Jack"
    H->>H: Stashes files in /dev/ida/.drag-on, /dev/ida/".. ", /dev/rpm
    H->>H: Swaps in trojaned ps, netstat, top, ifconfig, ssh
    H->>H: Starts linsniffer, which logs passwords to tcp.log
    H->>X: Emails hostname, configs, CPU info ("computer" file)
```

## Investigation workflow

```mermaid
flowchart TD
    A[💽 Disk image of the<br/>compromised server] --> B[Share into Kali workstation<br/>VirtualBox shared folder]
    B --> C[Hash with md5sum<br/>chain of custody]
    C --> D[Extract partitions · mount<br/><code>ro, loop, noexec</code>]
    D --> E[Timeline analysis<br/>log2timeline + /var/log/messages]
    E --> F[Keyword list from<br/>suspicious entries]
    F --> G[Keyword search →<br/>byte & block offsets]
    G --> H[Sleuth Kit<br/>fsstat · blkstat · blkcat]
    H --> I[Carve deleted files<br/>foremost]
    I --> J[Block → inode<br/>blkcalc · ifind · istat]
    J --> K[Recover by inode<br/>icat → gzip/tar]
    K --> L[Name the file<br/>ffind → /lk.tgz]
    L --> L2[MD5 lookup in NIST NSRL<br/>known-rootkit match]
    L2 --> M[🧨 Rootkit unpacked to /last<br/>23 files, 13 executables]
    M --> N[Behaviour analysis +<br/>recommendations]
```

Mounting read-only, without exec, and checking hashes before and after keeps the evidence untouched and the findings defensible.

## Toolkit

| Stage | Tools | What they gave us |
|---|---|---|
| Acquisition | `md5sum`, `mount -o ro,loop,noexec` | Verified, read-only copy of each partition |
| Timeline | `log2timeline`, `/var/log/messages` | Every filesystem and log event around the attack, and the keywords to chase |
| File system | `fsstat`, `blkstat`, `blkcat` | Block size, allocation status, contents of unallocated blocks |
| Recovery | `foremost`, `ifind`, `istat`, `icat` | Deleted gzip archive carved and restored through its inode |
| Identification | `ffind`, NSRL hash lookup | Original filename (`/lk.tgz`) and a match against NIST's known-software database |

## The rootkit

The archive unpacked to `/last`: **23 files, 13 of them executables.** What each one does:

```mermaid
flowchart LR
    I[install<br/>main dropper] --> HIDE & SNIFF & ACCESS & CLEAN

    subgraph HIDE["Hide the intruder"]
        h1[ifconfig<br/>hides promiscuous mode]
        h2[ps · netstat · top<br/>trojaned replacements]
    end
    subgraph SNIFF["Steal credentials"]
        s1[linsniffer → tcp.log]
        s2[sense<br/>sorts out IMAP / Telnet / FTP passwords]
        s3[lsattr<br/>launches mkxfs + linsniffer from<br/>/dev/ida/.drag-on]
    end
    subgraph ACCESS["Keep access"]
        a1[ssh<br/>replacement binary]
        a2[last.cgi · mkxfs<br/>likely backdoors]
    end
    subgraph CLEAN["Cover tracks"]
        c1[cleaner<br/>scrubs logs]
        c2[logclear<br/>rotates tcp.log, restarts sniffer]
    end
```

| Binary | Role |
|---|---|
| `install` | Main script: creates directories, copies files, wires everything up |
| `cleaner` | Scrubs logs, looks for `.tar` / `.gz` traces |
| `ifconfig` | Replaces the system binary so promiscuous mode doesn't show |
| `linsniffer` | Packet sniffer; captured passwords go to `tcp.log` |
| `logclear` | Kills the sniffer, replaces `tcp.log`, starts it again |
| `sense` | Parses sniffer output for IMAP, Telnet, and FTP credentials |
| `lsattr` | Moves into `/dev/ida/.drag-on`, runs `mkxfs` and `linsniffer` |
| `ssh` | Replacement SSH binary |
| `ps`, `netstat`, `top` | Trojaned to hide the intruder's processes and connections |
| `mkxfs`, `last.cgi` | Probable trojans / backdoors |

Looking up the recovered archive's MD5 in NIST's NSRL database matched it to manufacturer **Dark Bay Ltd.**, product **Hacker's Handbook (v1999–2000)**.

**Way in:** the SSH CRC32 compensation-attack buffer overflow, which affects old OpenSSH releases (around 2.2.0).

## Recommendations

```mermaid
flowchart LR
    subgraph NOW["Contain (now)"]
        n1[Take the host offline]
        n2[Kill rootkit processes,<br/>delete the trojans]
        n3[Restore clean ifconfig,<br/>netstat, ps, top, ssh]
    end
    subgraph SOON["Fix (this week)"]
        s1[Upgrade OpenSSH]
        s2[Full system scan]
        s3[Close unused ports<br/>verify with nmap]
    end
    subgraph LATER["Prevent (ongoing)"]
        l1[Vulnerability scanning<br/>e.g. Nessus]
        l2[IDS / IPS]
        l3[Harden SSH access]
    end
    NOW --> SOON --> LATER
```
