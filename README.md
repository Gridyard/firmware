# gridyard firmware

Signed firmware images for the gridyard meter reader. The
[Home Assistant integration](https://github.com/Gridyard/home-assistant) installs them over your local network. The
source code is not public.

There is no release yet.

## How updates will work

- The reader comes in hardware variants. Each has its own firmware image and its own manifest in a release, for example
  `smartmeter-8mb-v1.0.0.bin` and `smartmeter-8mb.json`.
- The manifest names the version, the variant, the download address of the image with its size and SHA-256 checksum,
  the version of the local API that a client needs to work with it, and the release notes.
- Home Assistant reads the manifest for the variant of your reader from the latest release, downloads the image, checks
  size and checksum, and sends the image to the reader on your network.
- The reader accepts only images signed with the gridyard key. It checks the signature itself, whichever way the image
  arrives, and returns to the previous version if the new one does not start properly.

## Suggest a meter

Is your meter missing in the list? Create your own meter profile in Home Assistant, check its values against the display
of the meter, then choose **Suggest your meter for the list** in the options of the device. It opens a filled-in form
here. The suggestion contains no readings, no meter number and nothing about your device. Once the meter is in the
firmware, the reader recognizes it by itself.

## Security issues

Report security issues to [security@gridyard.de](mailto:security@gridyard.de) instead of opening a public issue.

## License

The firmware is proprietary. You may download the images and install them on gridyard devices, see [LICENSE](LICENSE).
[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt) lists the open-source components in the images and their licenses.
