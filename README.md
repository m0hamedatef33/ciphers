<div align="center">

# Classical Ciphers Lab

**Interactive, offline-capable web application (PWA) for experimenting with 9 classical encryption & decryption algorithms.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-Launch_App-34d399?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=0f172a)](https://m0hamedatef33.github.io/ciphers/)
[![License: MIT](https://img.shields.io/badge/License-MIT-38bdf8?style=for-the-badge&labelColor=0f172a)](LICENSE)
[![PWA Ready](https://img.shields.io/badge/PWA-Offline_Ready-818cf8?style=for-the-badge&labelColor=0f172a)](manifest.json)

</div>

---

## Live Application

Try it directly in your browser (works offline after first load):
**[https://m0hamedatef33.github.io/ciphers/](https://m0hamedatef33.github.io/ciphers/)**

## Included Ciphers

| # | Cipher | Type |
|---|---|---|
| 1 | **Caesar** | Shift substitution |
| 2 | **Monoalphabetic** | Arbitrary substitution |
| 3 | **Vigenere** | Polyalphabetic substitution |
| 4 | **Hill** | Matrix-based polygraphic |
| 5 | **Playfair** | Digraph substitution |
| 6 | **Vernam** | XOR stream cipher |
| 7 | **One-Time Pad** | Theoretical perfect-secrecy pad |
| 8 | **Row Transposition** | Columnar transposition |
| 9 | **Rail Fence** | Zigzag transposition |

## Features

- Encrypt & decrypt modes for every cipher
- Custom key input with one-click example generation
- Copy result, swap output back to input, and quick clear controls
- Visual step-by-step explanations for cipher operations
- Responsive dark UI with installable **Progressive Web App (PWA)** support (`manifest.json` + service worker `sw.js`)
- Zero backend or external dependencies — runs entirely in the browser

## Run Locally

```bash
git clone https://github.com/m0hamedatef33/ciphers.git
cd ciphers
# Open index.html in any modern browser (or serve via a local HTTP server for full PWA/service-worker support)
python -m http.server 8000
```

## Educational Notice

These are **classical historical ciphers** built for learning, experimentation, and information-security coursework. Do **not** use them to protect real-world sensitive data.

## Author

**Mohamed Atef** — [Portfolio](https://m0hamedatef33.github.io) · [GitHub](https://github.com/m0hamedatef33) · [Email](mailto:mohamedatefmohamed53@gmail.com)
