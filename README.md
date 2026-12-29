# QR Code Generator

A single-page web tool that turns any text, link or password into a QR code in your browser.

## Features

- The code updates as you type
- Show or hide what you type
- Clear the field and code with one button
- Download the code as a PNG
- Light and dark mode button that remembers your choice
- Custom background image
- Version history on the page

## Usage

1. Open the page.
2. Type your text, link or password.
3. Scan the QR code with the device that needs it.
4. Tap **Clear** when you're done.

## Privacy and security

- The page's code does not send or save what you type; the code is generated on your device.
- Anyone who scans or photographs the QR code can read its contents.
- The page loads a third-party script from jsDelivr. For sensitive use, host a copy of the script yourself.

## Setup

Upload `index.html` to any static host. The background image is built into the file.

**Live site:** https://mzuogha.github.io/QR-Code-Gen/

## Version history

- **1.10:** Aligned the privacy note with the QR code box.
- **1.9:** Made the two-column layout the default.
- **1.8:** Placed the Hide text and Clear buttons side by side.
- **1.7:** Turned the theme and version history controls into icons.
- **1.6:** Added a background image.
- **1.5:** Added a light and dark mode button.
- **1.4:** Added version history to the page.
- **1.3:** Added a PNG download option.
- **1.2:** Switched to EasyQRCodeJS.
- **1.1:** Became a general QR code generator.
- **1.0:** First release as a password to QR code tool.

## Built with

HTML, CSS, JavaScript and [EasyQRCodeJS](https://github.com/ushelp/EasyQRCodeJS) 4.6.2. An internet connection is needed to load the library.
