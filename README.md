# Free QR Code Generator

A small, responsive QR code generator that runs in your browser. Turn a website URL or plain text into a QR code, customize its appearance, and download it as a PNG.

**GetToolara website:** https://gettoolara.com/

**Hosted QR tool:** https://gettoolara.com/tools/qr-generator

## Explore all GetToolara tools

This repository contains a standalone QR code utility. The GetToolara website also provides these other free browser tools:

| Tool | What it does | Open tool |
| --- | --- | --- |
| Smart QR Studio | Create QR codes for websites, WhatsApp, Wi-Fi, contacts, social profiles, and payment requests | https://gettoolara.com/tools/qr-generator |
| WhatsApp QR Code Generator | Create a QR code that opens a WhatsApp chat, with an optional pre-filled message | https://gettoolara.com/tools/whatsapp-qr-generator |
| Smart UTM Builder | Build campaign URLs with UTM tracking parameters | https://gettoolara.com/tools/utm-builder |
| Invoice & Quotation Studio | Create invoices and quotations with automatic calculations and PDF downloads | https://gettoolara.com/tools/invoice-generator |

Browse the complete directory: https://gettoolara.com/tools

## Features

- Generate QR codes from website URLs or plain text
- Choose the output image size: 256, 384, or 512 pixels
- Choose an error-correction level: Low, Medium, Quartile, or High
- Customize QR foreground and background colors
- Download the generated QR code as a PNG
- Responsive layout for desktop and mobile
- No account or sign-up required
- No build step, package installation, or framework required

## Run it locally

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Enter a URL or text, adjust the options, and select **Generate QR code**.
4. Select **Download PNG** to save the result.

An internet connection is required to load the QRCode.js library from jsDelivr. The QR content is generated in the browser; this app does not send the entered text or URL to GetToolara or to an application server.

## Project files

| File | Purpose |
| --- | --- |
| `index.html` | Complete standalone app: structure, styles, and browser-side logic |
| `README.md` | Project overview and usage instructions |
| `LICENSE` | MIT license for this project |
| `CONTRIBUTING.md` | Guidelines for proposing improvements |

## Technology

- HTML
- CSS
- Vanilla JavaScript
- [QRCode.js](https://github.com/davidshimjs/qrcodejs) 1.0.0, loaded from jsDelivr

There is no build system or framework. The QR generation library is a third-party dependency and is loaded from its CDN at runtime.

## Privacy

The QR code is generated locally in your browser after the library has loaded. The text or URL you enter is not submitted to a GetToolara application endpoint by this project. As with any CDN-based app, your browser does make a network request to jsDelivr to load the QRCode.js library.

Avoid putting passwords, private tokens, or other sensitive information inside a QR code. Anyone who scans or obtains the image may be able to read its contents.

## Limitations

- This is a basic QR generator for links and text, not a branded QR design editor.
- The quality and maximum practical length depend on the QR content and selected error-correction level.
- A QR code should always be scanned and tested before printing or sharing it at scale.

## Contributing

Bug reports and focused improvements are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request.

## More free tools

Explore the free online tools and practical guides at [GetToolara](https://gettoolara.com/).
