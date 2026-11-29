<div align="center">

```
██████╗  █████╗ ███████╗███████╗██╗    ██╗ ██████╗ ██████╗ ██████╗
██╔══██╗██╔══██╗██╔════╝██╔════╝██║    ██║██╔═══██╗██╔══██╗██╔══██╗
██████╔╝███████║███████╗███████╗██║ █╗ ██║██║   ██║██████╔╝██║  ██║
██╔═══╝ ██╔══██║╚════██║╚════██║██║███╗██║██║   ██║██╔══██╗██║  ██║
██║     ██║  ██║███████║███████║╚███╔███╔╝╚██████╔╝██║  ██║██████╔╝
╚═╝     ╚═╝  ╚═╝╚══════╝╚══════╝ ╚══╝╚══╝  ╚═════╝ ╚═╝  ╚═╝╚═════╝
                                               R E C O V E R
```

**[ ZIP · PDF · BRUTE-FORCE · WORDLIST · MULTI-THREADED ]**

[![Python](https://img.shields.io/badge/Python-3.8%2B-58a6ff?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![License](https://img.shields.io/badge/License-MIT-3fb950?style=flat-square)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-d29922?style=flat-square)](#)
[![GUI](https://img.shields.io/badge/GUI-Tkinter%20Dark%20UI-161b22?style=flat-square&logo=python)](#)
[![Status](https://img.shields.io/badge/Status-Operational-3fb950?style=flat-square)](#)

*A cyberpunk-themed multi-threaded password recovery terminal for encrypted ZIP archives and PDF documents.*

</div>

---

```
> SYSTEM BOOT — PASSWD_RECOVER v1.0.0 ............... [OK]
> Loading attack modules ............................... [OK]  
> Initializing thread pool ............................. [OK]
> Awaiting target acquisition .......................... READY
```

---

## ◈ OVERVIEW

**PasswordRecover** is a sleek, dark-themed desktop application for recovering lost passwords from encrypted **ZIP** and **PDF** files. Built with a multi-threaded engine and a cyberpunk aesthetic, it supports brute-force generation, wordlist attacks, mutation variants, and cartesian combination attacks — all from a single pane of glass.

> *"The lock is not the obstacle. The obstacle is not knowing the key."*

---

## ◈ FEATURE MATRIX

| Module | Status | Description |
|---|---|---|
| `ZIP cracker` | `● ONLINE` | AES-encrypted & standard ZIP via `pyzipper` + `zipfile` fallback |
| `PDF cracker` | `● ONLINE` | Owner/user password recovery via `pikepdf` |
| `Wordlist engine` | `● ONLINE` | Line-by-line dictionary attack with mutation pipeline |
| `Brute-force engine` | `● ONLINE` | Iterable charset × length space traversal |
| `Cartesian combinator` | `● ONLINE` | Wordlist A × Wordlist B with configurable separator |
| `Suffix bruteforcer` | `● ONLINE` | Wordlist words extended with brute-force suffixes |
| `Mutation engine` | `● ONLINE` | l33tspeak, reverse, capitalize, year-append, and more |
| `Thread pool` | `● ONLINE` | Up to 64 worker threads, CPU-aware defaults |
| `Dark GUI` | `● ONLINE` | Full Tkinter interface with real-time log and stats |

---

## ◈ ATTACK MODES

```
┌─────────────────────────────────────────────────────────────┐
│  MODE 1 ▸  Single Wordlist                                  │
│            Iterate a dictionary file, one candidate/line    │
│                                                             │
│  MODE 2 ▸  Wordlist + Suffix Brute                         │
│            word + all brute-force suffixes up to N chars    │
│                                                             │
│  MODE 3 ▸  Wordlist ✕ Wordlist (Cartesian)                 │
│            Every pair from list A and list B + separator    │
│                                                             │
│  MODE 4 ▸  Pure Brute-Force                                 │
│            Charset × length range, no dictionary needed     │
└─────────────────────────────────────────────────────────────┘
```

---

## ◈ MUTATION ENGINE

Each wordlist candidate can be transformed before testing:

| Variant | Example (`hunter`) |
|---|---|
| `None` | `hunter` |
| `Lowercase` | `hunter` |
| `Uppercase` | `HUNTER` |
| `Capitalize` | `Hunter` |
| `l33tspeak` | `hunt3r` |
| `Reverse` | `retnuh` |
| `Append 123` | `hunter123` |
| `Append year` | `hunter2023`, `hunter2024`, `hunter2025` |
| `All variants` | All of the above in one pass |

---

## ◈ INSTALLATION

**Clone the repository:**

```bash
git clone https://github.com/yourname/passwordrecover.git
cd passwordrecover
```

**Install dependencies:**

```bash
pip install pyzipper pikepdf
```

> `pyzipper` — Required for ZIP attack support (AES + standard)  
> `pikepdf` — Required for PDF attack support

**Launch:**

```bash
python passwordrecover.py
```

---

## ◈ SYSTEM REQUIREMENTS

```
Python     ≥ 3.8
OS         Windows / Linux / macOS
tkinter    Bundled with standard CPython
pyzipper   pip install pyzipper
pikepdf    pip install pikepdf
RAM        ~50 MB base + wordlist size
CPU        Multi-core recommended (thread scaling)
```

---

## ◈ INTERFACE TOUR

```
┌─ PasswordRecover ───────────────────────────────────────────────────┐
│ 🔓  PasswordRecover       ZIP & PDF brute-force / wordlist cracker  │
├─────────────────────────────┬───────────────────────────────────────┤
│  TARGET FILE                │  ● Running…             4,821 pw/s   │
│  [ /path/to/secret.zip ]    │  ════════════════════════════════════ │
│  ○ Auto  ○ ZIP  ● PDF       │  Tried      Elapsed     Rate         │
│                             │  12,500     3s          4,821/s      │
│  ATTACK MODE                │                                       │
│  [ Single wordlist      ▾ ] │  ACTIVITY LOG                        │
│                             │  [14:22:01] Starting attack...        │
│  WORDLISTS                  │  [14:22:01] Mode: Wordlist | T: 8    │
│  Wordlist A: [ rockyou… ]   │  [14:22:04] Trying: 'pass123'        │
│                             │  [14:22:07] ✓ Password found: h4x0r  │
│  WORD MUTATION              │                                       │
│  Variant: [ All variants ▾] │  Result:  h4x0r            [ Copy ]  │
│                             │                                       │
│  PERFORMANCE                │                                       │
│  Threads: [ 8 ] (CPUs: 12)  │                                       │
│                             │                                       │
│  [ ▶ Start Attack ] [ ■ Stop]│                                      │
└─────────────────────────────┴───────────────────────────────────────┘
```

---

## ◈ CHARSETS

| Label | Characters |
|---|---|
| `Lowercase (a-z)` | `abcdefghijklmnopqrstuvwxyz` |
| `Uppercase (A-Z)` | `ABCDEFGHIJKLMNOPQRSTUVWXYZ` |
| `Digits (0-9)` | `0123456789` |
| `Special (!@#…)` | All `string.punctuation` |
| `Lowercase + Digits` | a-z + 0-9 |
| `Alphanumeric` | a-z + A-Z + 0-9 |
| `Full Printable` | All printable ASCII (stripped) |

---

## ◈ ARCHITECTURE

```
passwordrecover.py
│
├── CrackJob          — dataclass holding all attack parameters + runtime state
│
├── Crackers
│   ├── try_zip()     — pyzipper AES + stdlib zipfile fallback
│   └── try_pdf()     — pikepdf password probe
│
├── Generators
│   ├── gen_wordlist()               — dictionary line reader + mutation
│   ├── gen_brute()                  — itertools.product charset × length
│   ├── gen_wordlist_suffix_brute()  — word + brute suffix combinator
│   └── gen_cartesian()              — wordlist A × wordlist B with separator
│
├── run_crack()       — thread pool: Queue-fed N-worker pipeline
│
└── App (tk.Tk)
    ├── _build_left()   — attack config panel
    ├── _build_right()  — log, stats, result panel
    └── _poll()         — 200ms Tkinter event loop for queue draining
```

---

## ◈ PERFORMANCE TIPS

- Use **8–16 threads** for I/O-bound targets (most encrypted ZIPs/PDFs)
- Keep wordlists in **SSD-accessible paths** to avoid disk bottlenecks
- For short numeric PINs, **Pure Brute-Force + Digits** is faster than any wordlist
- **Cartesian mode** is memory-efficient: it loads both lists once, then streams pairs
- The mutation **"All variants"** generates ~9× candidates per word — use selectively on large lists

---

## ◈ LEGAL DISCLAIMER

```
╔══════════════════════════════════════════════════════════════════╗
║  This tool is intended for AUTHORIZED use only.                 ║
║  Only use PasswordRecover on files you own or have explicit      ║
║  permission to test. Unauthorized access to encrypted data       ║
║  may violate local, national, and international laws.            ║
║  The author assumes NO liability for misuse.                     ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## ◈ CONTRIBUTING

```bash
# Fork → branch → hack → pull request
git checkout -b feature/your-idea
git commit -m "feat: add <thing>"
git push origin feature/your-idea
```

Ideas welcome: RAR/7z support, GPU acceleration, remote hash modes, resume/checkpoint, CLI mode.

---

## ◈ LICENSE

Distributed under the **MIT License**. See `LICENSE` for details.

---

<div align="center">

```
> SESSION TERMINATED
> GOODBYE, OPERATOR
```

*Built with Python · Runs anywhere · Zero telemetry*

</div>
