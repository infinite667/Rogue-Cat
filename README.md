<h1 align="center">Rogue-Cat</h1>

<div align="center">

![Language: Python](https://img.shields.io/badge/Language-Python-3776AB?style=flat-square) ![Target: Windows](https://img.shields.io/badge/Target-Windows-0078D6?style=flat-square) ![Project: Security Research](https://img.shields.io/badge/Project-Security%20Research-5B6CFF?style=flat-square)

*A Python Windows reverse-shell research project for authorized security labs.*

**Developed by [Murat Mehmeti — infinite667](https://github.com/infinite667)**

</div>

---

## Table of Contents

- [Overview](#overview)
- [How It Works](#how-it-works)
- [Prerequisites](#prerequisites)
- [Usage](#usage)
- [Researcher](#researcher)

---

---

> A Python Windows reverse-shell research project for authorized security labs.

</div>

## Overview

**Rogue-Cat** is a multi-threaded reverse shell payload written in Python. It establishes a socket connection back to a specified listener IP and port, spawning an interactive `cmd.exe` instance on the target Windows system with redirected standard input, output, and error streams.

---

## How It Works

1. **Socket Connection:** The script attempts to connect back to a hardcoded listener (`192.168.178.118` on port `33413`).
2. **Process Spawn:** It launches `cmd.exe` using Python's `subprocess` module with pipes attached to `stdin`, `stdout`, and `stderr`.
3. **Multi-threading:** 
   - Background threads continuously read output and error streams from the command shell and pipe them back through the socket.
   - The main loop reads incoming commands from the socket and feeds them directly into the shell's standard input.

---

## Prerequisites

- Python 3.x installed on the target machine.
- Network access/routing to the listener IP.

---

## Usage

> **⚠️ Warning:** This tool is intended strictly for educational purposes, authorized security testing, and CTF challenges. 

1. **Set up a listener** on your machine (e.g., using Socat):
   ```bash
   socat -d -d TCP-LISTEN:33413,reuseaddr STDOUT

## Researcher

<div align="center">

### Murat Mehmeti

**Cybersecurity Research | Penetration Testing | IT & Security**

[![GitHub](https://img.shields.io/badge/GITHUB-INFINITE667-181717?style=for-the-badge&logo=github&logoColor=white&labelColor=555555)](https://github.com/infinite667)

</div>
