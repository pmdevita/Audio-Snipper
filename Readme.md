# Audio Snipper

Quickly record system audio using Pipewire and FFmpeg

## Install

There's a PKGBUILD here for Arch to build, might add this to the AUR later. Other 
distros can find another way to install the `audio-snipper` script on their path.

## Usage

Run `audio-snipper` in your terminal to start recording, and again to stop recording. 
May be most useful to use as a keybind. Files are saved to current user's Desktop
by default.

```
usage: audio-snipper [-h] [--clipboard] [--directory DIRECTORY] [--prefix PREFIX]

Quickly record system audio using Pipewire and FFmpeg

options:
  -h, --help            show this help message and exit
  --clipboard, -c
  --directory, -d DIRECTORY
                        Output directory for the audio file
  --prefix PREFIX       Prefix for the the audio file name
  ```