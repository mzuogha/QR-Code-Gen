# Password to QR Code

A single-page web tool that turns a password into a QR code in your browser.

## Features

- The code updates as you type
- Show or hide the password
- Clear the field and code with one button
- Light and dark mode

## Usage

1. Open the page.
2. Type your password.
3. Scan the QR code with the device that needs it.
4. Tap **Clear** when you're done.

## Privacy and security

- The page's code does not send or save the password; the code is generated on your device.
- Anyone who scans or photographs the QR code can read the password.
- The page loads a third-party script from cdnjs. For sensitive use, host a copy of the script yourself.

## Setup

Rename `password-qr.html` to `index.html`, then upload it to any static host.

**Netlify:** drag a folder containing the file onto app.netlify.com/drop.

**GitHub Pages:** upload the file to a repository, go to **Settings → Pages**, choose **Deploy from a branch**, and select your main branch.

## Built with

HTML, CSS, JavaScript and [QRCode.js](https://github.com/davidshimjs/qrcodejs) 1.0.0. An internet connection is needed to load the library.
