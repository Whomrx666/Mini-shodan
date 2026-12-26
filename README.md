# mini-shodan
![mini-shodan preview](mini-shodan.jpg)

<p align="center">
  <strong>Mini shodan – Advanced Network Scanner Framework</strong><br>
  <em>"Lightweight, async, no-root scanner for authorized testing." – Mr.X</em>
</p>

## Introduction
mini-shodan is a powerful network scanner and intelligence framework. It performs asynchronous multi-threaded probing of IP ranges for common services like HTTP(S), SSH, FTP, VNC, MQTT, RTSP, SMTP, LDAPS, RDP, Telnet, and generic TCP. It fingerprints open services using weighted regex rules, stores data in an SQLite WAL DB, and features a rich terminal UI dashboard plus cyberpunk neon styled HTML reports. The tool is designed for authorized security testing and runs on Termux (Android), Linux, Windows, and macOS without requiring root privileges.

## Features
- **Async Multi-threaded Scanner** for fast network discovery with configurable ports.
- **Protocol-aware Probes** with detailed banner grabbing (HTTP, SSH, FTP, SMTP, VNC, RTSP, MQTT, RDP, LDAPS, Telnet, TCP).
- **Weighted Fingerprinting Rules** to identify vendor, product, version, and confidence.
- **SQLite Database Storage** with history tracking and scan state management.
- **Thermal Governor** to regulate CPU load and avoid overheating, especially on Termux.
- **Rich Terminal UI Dashboard** via `rich` displaying live stats, recent discoveries, and status.
- **Cyberpunk Neon HTML Reports** with visually striking data tables and network analytics.
- **Export Formats**: TXT, JSON, HTML (cyberpunk styled), CSV, or all at once.
- **Interactive CLI Commands** like `/scan`, `/stop`, `/settings`, `/export`, `/about`, `/help`, `/guide`, and `/exit`.
- **Runs without Root** on Android Termux and desktops.
- **Includes Extensive Tests** covering integration, unit, probes, and exports.

## Installation
```bash
$ pkg update -y && pkg upgrade -y
$ pkg install git python -y
$ git clone https://github.com/Whomrx666/Mini-shodan.git
$ cd Mini-shodan
$ python3 install.py
```
## Run manually
```
$ python3 mini-shodan.py
```

### Main Commands:
| Command    | Description                                        |
|------------|--------------------------------------------------|
| `/scan`    | Start scanner engine and open rich dashboard.    |
| `/stop`    | Stop scanner, export results, and clean session. |
| `/export`  | Export scan results interactively (TXT/JSON/HTML/CSV). |
| `/settings`| Configure scan parameters: target CIDR, ports, speed, export path. |
| `/about`   | Display tool info and author details.             |
| `/guide`   | Step-by-step usage tutorial with best practices. |
| `/help`    | Full command reference and troubleshooting tips. |
| `/exit`    | Quit the application gracefully.                   |

### Settings:
- Target Network CIDR (e.g. `45.55.0.0/16`)
- Power Level (10-100%) controls thermal limit and max concurrency.
- Scan Speed (threads, 100-1000 recommended).
- Export path for saved reports.
- Comma-separated list of ports for scanning.

### Scanning:
- Scanner runs in background subprocess with live dashboard.
- Dashboard displays hosts count, open services, pending jobs, and recent discoveries.
- Use Ctrl+C in dashboard to return to main menu without stopping scan.
- Use `/stop` to terminate scan and export gathered data.

### Export:
Supports multiple formats, saved to user-defined export directory:

- Plain Text (TXT)
- Structured JSON
- Cyberpunk Neon Themed HTML Report
- CSV Spreadsheet
- Export all formats at once

## Legal and Ethics
 **Important:** Only run mini-shodan with explicit permission on networks you own or are authorized to test. Unauthorized scanning is illegal and unethical. The author is not responsible for misuse or damage.

### Original Author
<a href="https://github.com/Whomrx666"><img src="https://img.shields.io/badge/Original-Author-brightgreen.svg" alt=""/></a>

### <<< If you copy, then give me the credits >>>

## CONNECT WITH ME :

[![Website](https://img.shields.io/badge/WEBSITE-VISIT-red?style=for-the-badge&logo=blogger)](https://whomrx.pages.dev)
[![Blog](https://img.shields.io/badge/BLOG-VISIT-red?style=for-the-badge&logo=blogger)](https://whomrxhackers.blogspot.com)
[![Twitter](https://img.shields.io/badge/TWITTER-FOLLOW-red?style=for-the-badge&logo=x)](https://twitter.com/whomrx666)
[![WhatsApp](https://img.shields.io/badge/WHATSAPP-CHATME-red?style=for-the-badge&logo=whatsapp)](https://wa.me/6285926601133?text=Halo%2C%20Mr.X)
[![Facebook](https://img.shields.io/badge/FACEBOOK-LIKE-red?style=for-the-badge&logo=facebook)](https://www.facebook.com/whomrx.666)
[![Telegram](https://img.shields.io/badge/TELEGRAM-CONNECT-red?style=for-the-badge&logo=telegram)](https://t.me/Whomr_X)
[![Gmail](https://img.shields.io/badge/GMAIL-CONTACT-red?style=for-the-badge&logo=gmail)](mailto:whomrx666@gmail.com)
[![TikTok](https://img.shields.io/badge/TIKTOK-FOLLOW-red?style=for-the-badge&logo=tiktok)](https://www.tiktok.com/@whomr.x)

**If you want to donate, click on the button**
<a href="https://saweria.co/whomrx"><img title="Donate" src="https://img.shields.io/badge/Donate-Mini%20shodan-yellow?style=for-the-badge&logo=github"></a>

---

<p align="left">
  <img src="https://img.shields.io/badge/Thank_you_for_visiting!-808080?style=for-the-badge&logo=github" alt="Thanks badge"/>
</p>