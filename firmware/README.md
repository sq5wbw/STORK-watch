# STORK° Watch firmware

Compiled firmware for the STORK° Watch (M5Stack StopWatch) is published in this folder.

## Updating

Open the watch's setup page (`http://watch.local`, or the watch's address) → **Firmware**. The page checks `latest.json` in this folder; if a newer version is listed, it shows it with a short list of changes and installs it with one tap. Your browser downloads the file and sends it to the watch, so the watch itself does not need internet access.

You can also download a `.bin` file here and install it under **Firmware → Install from file**.

First install, or if an update fails: flash over USB-C (hold the red button for about 2 s on a switched-off watch until the green LED lights, to enter download mode).

## latest.json

```json
{
  "version": "0.5.0",
  "date": "2026-12-20",
  "file": "STORK-Watch-0.5.0.bin",
  "size": 1720000,
  "md5": "32 hex characters",
  "notes": ["One line per change"]
}
```

- `file` is a plain file name in this folder, ending in `.bin`.
- `size` is the exact size in bytes. The setup page rejects a download of a different size.
- `md5` is the MD5 checksum of the file. The watch checks it before switching to the new firmware.

## License

The firmware is free to use under the [STORK° Watch Firmware License](../LICENSE). It includes open-source components listed in [THIRD-PARTY-NOTICES.md](../THIRD-PARTY-NOTICES.md).
