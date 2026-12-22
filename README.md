# gridyard firmware

Signed firmware images for the gridyard meter reader. The
[Home Assistant integration](https://github.com/Gridyard/home-assistant) installs them over your local network. The
source code is not public.

There is no release yet.

## How updates will work

- Each release contains the firmware image and a `manifest.json` with the version, a SHA-256 checksum and the release
  notes.
- Home Assistant reads the manifest of the latest release, downloads the image, checks the checksum and sends the
  image to the reader on your network.
- The reader accepts only images signed with the gridyard key. It checks the signature itself, whichever way the image
  arrives, and returns to the previous version if the new one does not start properly.

## Security issues

Report security issues to [security@gridyard.de](mailto:security@gridyard.de) instead of opening a public issue.

## License

The firmware is proprietary. You may download the images and install them on gridyard devices, see [LICENSE](LICENSE).
[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt) lists the open-source components in the images and their licenses.
