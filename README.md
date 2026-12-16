<div align="center">

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/neon-header.png">
  <img src="./assets/neon-header.gif" alt="0xFD (FDlucifer): reverse engineering, low-level systems, security, and code" width="900">
</picture>

<br/>

[![Blog](https://img.shields.io/badge/NETLOG-fdlucifer.github.io-090d16?style=for-the-badge&logo=ghost&logoColor=38d9f5&labelColor=131c31)](https://fdlucifer.github.io/)
[![Vault](https://img.shields.io/badge/VAULT-lowlevel--reverse--sources-090d16?style=for-the-badge&logo=bookstack&logoColor=e03aa8&labelColor=131c31)](https://github.com/FDlucifer/lowlevel-reverse-sources)
[![X](https://img.shields.io/badge/X-@fdlucifer11-090d16?style=for-the-badge&logo=x&logoColor=38d9f5&labelColor=131c31)](https://x.com/fdlucifer11)
[![Steam](https://img.shields.io/badge/STEAM-fdlucifer-090d16?style=for-the-badge&logo=steam&logoColor=e2eaf6&labelColor=131c31)](https://steamcommunity.com/id/fdlucifer)

<br/>

[`01 // SIGNAL`](#signal) &nbsp;·&nbsp; [`02 // ARSENAL`](#arsenal) &nbsp;·&nbsp; [`03 // DEPLOYMENTS`](#deployments) &nbsp;·&nbsp; [`04 // ARCHIVES & UPLINKS`](#archives)

<br/>

<img src="./assets/cyber-terminal.svg" alt="0xFD Cyberdeck Telemetry Terminal" width="900">

</div>

<br/>

<div align="center">
  <img src="./assets/cyber-divider.svg" alt="" width="900">
</div>

<a id="signal"></a>

## `01` // CURRENT SIGNAL

> **`0xFD` — Reverse engineer, kernel-level tinkerer, lifelong CTF addict, retro pixel-art wanderer.**  
> *My goal is simple: understand and control every byte on the silicon — like a ghost in the hardware (`[鬼上电脑]`).*

I work **from the bytes up**: start with a raw binary, crash dump, or execution trace, peel back what the hardware and OS kernel are *actually* doing, and crystallize the findings into research notes, PoCs, or sharp offensive/defensive tools.

| Vector | Active Research & Focus |
| :--- | :--- |
| **`RING 0 / EL2` · Kernel & Virtualization** | Windows / Linux / macOS / Android kernel internals, heap & pool exploitation, Cross-Cache / Page Spray, KVM / pKVM, SMMU & hardware/PCIe boundaries. |
| **`0xDEADBEEF` · Reversing & 0-Day Craft** | Binary analysis, disassembly, custom debuggers, code virtualization & deobfuscation, EDR telemetry & memory forensics. |
| **`HTB GURU` · CTF & Algorithmic Combat** | Competing across CTFs, Hack The Box (Guru), TryHackMe, Codeforces, LeetCode & Advent of Code — sharp math meets sharp exploitation. |
| **`EVM & PIXEL` · Next Vector / Off-Grid** | Exploring Ethereum execution, EVM bytecode/transaction traces & ZK circuits; recharging on Nintendo Switch, retro pixel games & neon cyberpunk worlds. |

<div align="center">
  <img src="./assets/cyber-divider.svg" alt="" width="900">
</div>

<a id="arsenal"></a>

## `02` // CYBERDECK ARSENAL

| Layer | Stack & Tooling |
| :--- | :--- |
| **Target Platforms** | ![Windows](https://img.shields.io/badge/WIN-Windows_NT-131c31?style=flat-square&labelColor=090d16) ![Linux](https://img.shields.io/badge/Linux-131c31?style=flat-square&logo=linux&logoColor=38d9f5) ![Kali](https://img.shields.io/badge/Kali_Linux-131c31?style=flat-square&logo=kalilinux&logoColor=38d9f5) ![macOS](https://img.shields.io/badge/macOS_%2F_iOS-131c31?style=flat-square&logo=apple&logoColor=e2eaf6) ![Android](https://img.shields.io/badge/Android_AOSP-131c31?style=flat-square&logo=android&logoColor=39ff88) |
| **Architectures** | ![x86_64](https://img.shields.io/badge/ISA-x86__64-131c31?style=flat-square&labelColor=090d16) ![ARM64](https://img.shields.io/badge/ARM64_%2F_AArch64-131c31?style=flat-square&logo=arm&logoColor=38d9f5) ![EVM](https://img.shields.io/badge/EVM_Bytecode-131c31?style=flat-square&logo=ethereum&logoColor=e03aa8) |
| **Languages** | ![C](https://img.shields.io/badge/C-131c31?style=flat-square&logo=c&logoColor=38d9f5) ![C++](https://img.shields.io/badge/C++-131c31?style=flat-square&logo=cplusplus&logoColor=38d9f5) ![Go](https://img.shields.io/badge/Go-131c31?style=flat-square&logo=go&logoColor=38d9f5) ![Python](https://img.shields.io/badge/Python-131c31?style=flat-square&logo=python&logoColor=f5b838) ![Rust](https://img.shields.io/badge/Rust-131c31?style=flat-square&logo=rust&logoColor=e03aa8) ![Kotlin](https://img.shields.io/badge/Kotlin-131c31?style=flat-square&logo=kotlin&logoColor=e03aa8) ![Java](https://img.shields.io/badge/Java-131c31?style=flat-square&logo=openjdk&logoColor=e2eaf6) |
| **Core Disciplines** | `0-Day Research` · `Pwn & Exploit Dev` · `Reverse Engineering` · `Deobfuscation` · `Hypervisors` · `EDR & Malware Analysis` |
| **Off-Grid Gear** | ![Nintendo Switch](https://img.shields.io/badge/CONSOLE-Nintendo_Switch-131c31?style=flat-square&labelColor=e60012) ![Steam](https://img.shields.io/badge/Steam-131c31?style=flat-square&logo=steam&logoColor=e2eaf6) ![Pixel Art](https://img.shields.io/badge/Retro_Pixel_Games-131c31?style=flat-square&logo=atari&logoColor=e03aa8) |

<div align="center">
  <img src="./assets/cyber-divider.svg" alt="" width="900">
</div>

<a id="deployments"></a>

## `03` // FEATURED DEPLOYMENTS

| Module | Stack | Brief |
| :--- | :---: | :--- |
| **[`lowlevel-reverse-sources`](https://github.com/FDlucifer/lowlevel-reverse-sources)** | `Vault` | Curated 234-resource library of OS kernel internals/exploitation, reverse engineering, virtualization, hardware/ARM/PCIe & malware/EDR books and papers. |
| **[`Proxy-Attackchain`](https://github.com/FDlucifer/Proxy-Attackchain)** | `Security` | Exchange Server vulnerability chain compendium — ProxyLogon, ProxyShell, ProxyOracle, ProxyToken & historical exploit chains. |
| **[`droidNeoread`](https://github.com/FDlucifer/droidNeoread)** | `Kotlin` | Local-first cyberpunk Android book & paper reader (PDF/EPUB/MOBI/MD/TXT) with 3-channel AI, NeoVim commands & KernelSU 8-bit hardware telemetry. |
| **[`FDlucifer.github.io`](https://github.com/FDlucifer/FDlucifer.github.io)** | `Blog` | Personal technical netlog — reverse engineering deep-dives, binary security notes & CTF write-ups. |
| **[`goendecoder`](https://github.com/FDlucifer/goendecoder)** | `Go` | Fast Go CTF cryptography & encoding/decoding toolkit supporting 65+ codecs and extensible cipher pipelines. |
| **[`goportscan`](https://github.com/FDlucifer/goportscan)** | `Go` | Multi-core concurrent TCP port scanner written in Go for high-throughput batch target sweeps. |
| **[`offensive-go-python-rust`](https://github.com/FDlucifer/offensive-go-python-rust)** | `Go / Py / Rust` | Offensive security scripts, prototypes & algorithm implementations across Go, Python and Rust. |
| **[`WinOptToolkit`](https://github.com/FDlucifer/WinOptToolkit)** | `PowerShell` | Zero-dependency Windows 10/11 hardware-adaptive performance tuning & safe cleanup toolkit with rollback. |

<div align="center">
  <img src="./assets/cyber-divider.svg" alt="" width="900">
</div>

<a id="archives"></a>

## `04` // ARCHIVES & UPLINKS

<details>
<summary><b><code>[+] EXPAND // LEARNING ARCHIVES &amp; EXPLOIT LABS</code></b></summary>
<br/>

- **[`Pwnkit-go`](https://github.com/FDlucifer/Pwnkit-go)** — Go exploit implementation for `CVE-2021-4034` (PwnKit) with extended features.
- **[`python-climb-learning-tutorial`](https://github.com/FDlucifer/python-climb-learning-tutorial)** — Python / C / C++ hands-on systems & security coding exercises.
- **[`python300-arithmetic`](https://github.com/FDlucifer/python300-arithmetic)** — 300 Python algorithm & competitive programming exercises for review.
- **[`CTFBackup`](https://github.com/FDlucifer/CTFBackup)** — Archived CTF challenge binaries & attachments.

</details>

<br/>

```text
> TRANSMISSION CHANNELS
  ├── NETLOG  :: https://fdlucifer.github.io/
  ├── VAULT   :: https://github.com/FDlucifer/lowlevel-reverse-sources
  ├── X.COM   :: https://x.com/fdlucifer11
  └── STEAM   :: https://steamcommunity.com/id/fdlucifer
```

<br/>

<div align="center">
  <img src="./assets/cyber-footer.svg" alt="EOF // 0xFD — Control every byte of hardware, ghost in the machine" width="900">
</div>
