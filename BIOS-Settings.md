# BIOS Settings
## Bios settings you need to modify to avoid issues

| **Option**            | **Status**           |
| --------------------- | -------------------- |
| SATA Mode             | AHCI                 |
| Above 4G Decoding     | Enabled <sup>1</sup> |
| EHCI/XHCI Hand-off    | Enabled              |
| SVM                   | Enabled              |
| CSM                   | Disabled             |
| Resizable BAR Support | Disabled             |
| Secure Boot           | Disabled             |
| Serial Port           | Disabled             |
| Parallel Port         | Disabled             |

<sup>1</sup> If you don't have this option in BIOS you must also add `npci=0x3000` in your `boot-args` in your configuration file.

**Some of these options may not exist in your firmware, just try to match it as closely as possible.**
