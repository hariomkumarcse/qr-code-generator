<div align="center">

# QR Scribe

### Text to QR Code Generator

Write anything, press **Generate**, and scan it back exactly as you wrote it.<br>
Every letter, space, tab and line break is kept.

[![Live Demo](https://img.shields.io/badge/Live_Demo-Open_App-0b6e63?style=for-the-badge)](https://hariomkumarcse.github.io/qr-code-generator/)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![No Backend](https://img.shields.io/badge/Backend-None-blue?style=flat-square)

</div>

---

## About

QR Scribe is a free, browser-based QR code generator. Many generators trim spaces or lose line breaks. QR Scribe encodes your text exactly as typed, then scans its own QR code to confirm the result matches before you download it.

Everything runs in your browser. Your text is never uploaded or stored.

## Features

| Feature | Details |
|---|---|
| Exact text | Keeps letters, spaces, tabs, blank lines, symbols and any language (UTF-8) |
| Self check | The page reads its own QR code back and shows a green confirmation when it matches |
| Live counter | Characters, lines and bytes while you type (limit about 2,900 bytes) |
| Scan strength | Compact, Balanced or Sturdy error correction |
| Download | PNG, JPG, WebP, SVG or PDF |
| Size and name | Choose image size (512 to 4096 px) and set your own file name |
| Shortcuts | Ctrl + Enter generates, Use example loads sample text |
| Themes | Light and dark mode follow your device |
| Responsive | Works on phone, tablet and desktop |

## How to use

1. Open the [live app](https://hariomkumarcse.github.io/qr-code-generator/).
2. Type or paste your text in the **Your text** box.
3. Press **Generate QR code**.
4. Check the green confirmation, then pick a format and size under **Download**.
5. Scan with any phone camera to see your exact text.

## Download formats

| Format | Best for |
|---|---|
| PNG | General use, chats, documents |
| JPG | Smaller files |
| WebP | Small, modern web images |
| SVG | Vector, sharp at any size, design tools |
| PDF | Printing (A4 page, code centered) |

## Run locally

No install or build step.

```bash
git clone https://github.com/hariomkumarcse/qr-code-generator.git
cd qr-code-generator
# open index.html in your browser
```

## Project structure

```text
qr-code-generator/
├── index.html    # the complete app (HTML, CSS and JavaScript)
├── README.md
├── LICENSE
└── .gitignore
```

## Built with

- HTML5, CSS3 and vanilla JavaScript
- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) (MIT) to create the QR code
- [jsQR](https://github.com/cozmo/jsQR) (Apache-2.0) to verify the code by scanning it back
- Google Fonts: Space Grotesk, Inter, JetBrains Mono

## Notes

- One QR code holds about 2,900 bytes. Hindi and other non-English letters use more bytes each, so they reach the limit sooner.
- Use **Sturdy** strength when printing small codes. Use **Compact** for very long text.

## Author

**Hariom Kumar**, B.Tech CSE student, aspiring Java and Spring Boot backend developer.

[![GitHub](https://img.shields.io/badge/GitHub-hariomkumarcse-181717?style=flat-square&logo=github)](https://github.com/hariomkumarcse)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-hariom--kumar--cse-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/hariom-kumar-cse/)

## License

Copyright (c) 2026 Hariom Kumar.

<div align="center">

If this project helped you, please give it a star.

</div>
