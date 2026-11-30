# B64V — Base64 Visualizer

B64V is a lightweight desktop app for decoding, previewing, and composing Base64-encoded images. Built with Python and Flet, it supports multiple images, adjustable zoom, and a floating always-on-top preview.

## Tech Stack

<p align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Flet-Desktop_UI-7C3AED?style=for-the-badge" alt="Flet desktop UI" />
  <img src="https://img.shields.io/badge/Pillow-Image_Processing-306998?style=for-the-badge" alt="Pillow image processing" />
  <img src="https://img.shields.io/badge/Tkinter-Picture--in--Picture-2C3E50?style=for-the-badge" alt="Tkinter picture-in-picture overlay" />
</p>

![B64V demo](src/assets/demo.gif)

## Features

- Preview multiple Base64 images in a responsive grid
- Add or remove image inputs as needed
- Zoom in and out
- Import images from files or paste an image from the clipboard
- Compose the images and copy the result to the clipboard
- Open an always-on-top picture-in-picture window

## Run from source

Requirements: Python, Flet, Pillow, and pyperclipimg.

```bash
python -m pip install flet pillow pyperclipimg
cd src
python main.py
```

## Build an executable

From the `src` directory, run:

```bash
flet pack main.py --icon assets/icon.ico --name "Base64Visualizer"
```

Clipboard image support on Linux requires `xclip` to be installed. Clipboard support on macOS uses `osascript`.
