 NetCalc — Network Subnet Calculator

> A clean, fast, browser-based subnet calculator and IP analysis tool — no libraries, no backend, pure HTML/CSS/JS.

[![Live Demo](https://img.shields.io/badge/Live_Demo-View_Tool-00d9ff?style=flat-square)](https://your-username.github.io/network-subnet-calculator)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)
![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

---




 Features

- **IP + CIDR or Dotted-Decimal Mask** input — accepts both formats (e.g. `/24` or `255.255.255.0`)
- **Instant Calculation** of:
  - Network address
  - Broadcast address
  - First & last usable host
  - Number of usable hosts
  - Total address space
- **Binary Breakdown** — visualizes IP, mask, network, and broadcast in bit-level detail
- **IP Class Detection** — identifies Class A / B / C / D / E
- **Private/Public Detection** — flags RFC 1918 private ranges
- **Address Space Bar** — visual proportion of usable vs reserved addresses
- **All Notations** — CIDR, dotted-decimal, wildcard mask, binary mask
- **Keyboard support** — press Enter to calculate
- **Zero dependencies** — no frameworks, no npm, no build step

---

 What I Learned Building This

- IPv4 address structure and how subnetting works at the binary level
- How CIDR notation maps to subnet masks using bitwise operations
- The difference between network, broadcast, and host addresses
- RFC 1918 private address ranges and why they exist
- JavaScript bitwise operators (`>>>`, `<<`, `|`, `&`) for IP manipulation

---

 How to Run

No setup needed. Just open `index.html` in any browser.

```bash
git clone https://github.com/Ekow-ux/NETCALC
cd network-subnet-calculator
open index.html      # macOS
start index.html     # Windows
xdg-open index.html  # Linux
```

Or visit the live GitHub Pages demo: **[Eddy-ux.github.io/NETCALC](https://.github.io/NETCALC)**
