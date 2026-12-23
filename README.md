# TarponHub10 Remote OTA

Encrypted over-the-air update channel for the TarponHub10 10-inch display.

- `manifest.json` lists the current firmware version, sizes, and SHA-256 checksums.
- `firmware.bin.enc` is the firmware image encrypted with AES-256-GCM (12-byte IV, ciphertext, 16-byte tag). Only a TarponHub10 holding the matching key can decrypt and install it.

No plaintext firmware or secrets are published here.
