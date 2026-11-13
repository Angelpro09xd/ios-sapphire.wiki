# Before you install

## You need
| | |
|---|---|
| **Phone** | Redmi Note 13 4G — codename **sapphire** or **sapphiren** (NFC model). Not the 5G / Pro models. |
| **Bootloader** | **Unlocked** (Xiaomi's official unlock tool). |
| **Recovery** | **OrangeFox Recovery** installed. |
| **Android** | A working Android (HyperOS or a custom ROM) with **USB debugging** on (*Developer options*). |
| **PC** | Windows 10 (1903+) or 11, **or** a Linux PC with `adb`, `fastboot` and `python3`. A good USB cable. Internet. |
| **iOS** | The IPSW **`iPhone10,3,iPhone10,6_16.7.16_20H392_Restore.ipsw`** (iPhone X, iOS 16.7.16, ~6 GB). You download it yourself — search for the exact file name; Apple serves it from its own servers. Any other IPSW is refused. |
| **Time** | About 30 minutes, plus a slow first boot. |

## What the installer changes
- **The storage is split in two:** Android's `userdata` and a new `iosroot` partition.
  - **The first install shrinks Android's data partition, which ERASES ANDROID** — apps, photos, messages,
    everything. **Back up first.**
  - Installing again later with the **same split** leaves Android alone (only iOS is reinstalled).
  - Changing the split later erases Android again.
- **iOS's boot slot** (the A/B slot Android is not using) gets Sapphire's kernel.
- **Nothing else.** The installer never writes `persist`, the modem, RPMB or other partitions. It only **reads**
  your phone's sensor and fingerprint calibration from `persist` so iOS can use it.

## How much space
| | Minimum | Good default |
|---|---|---|
| iOS | 24 GB (the system takes ~14 GB) | **40 GB** |
| Android | 16 GB | the rest |

## Back up
Copy your photos, WhatsApp/Telegram backups and anything else off the phone before a **first** install.
If iOS is already installed and you keep the same split, Android's data stays — but a backup never hurts.

Next: **[Installing on Windows](Installing-on-Windows)** or **[Installing on Linux](Installing-on-Linux)**.
