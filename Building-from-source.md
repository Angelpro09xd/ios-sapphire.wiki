# Building from source

Everything is in the [`sapphire` branch](https://github.com/Angelpro09xd/ios-sapphire/tree/sapphire). Builds run on
Linux (WSL works).

| Part | Where | Build |
|---|---|---|
| Kernel (XNU + Sapphire drivers) | `xnu/patches/NNNN-*.patch` over darwin-xnu | `bash tools/xnu-linux/kernel.sh OUT.img BASE.img` (clang 18 + cctools, see `tools/xnu-linux`) |
| Boot image | `shim/`, `tools/sapphire-repack.py` | repack a kernel into the UEFI boot image with boot-args / ADT changes |
| iOS userland (daemons, bridges, tweaks) | `userland/` | each subdirectory has a `build.sh` (iOS 16.5 SDK, clang 18, ldid) |
| Installer | `installer/` | `windows/build.sh` (SapphireInstaller.exe), `recovery/build-zip.sh`, `overlay/make-overlay.sh`, `update/make-update.sh VERSION` |
| Android app | `android/dualboot/` | `build.sh` → SapphireDualBoot.apk |

Release assets: `SapphireInstaller.exe`, `sapphire-recovery.zip`, `sapphire-overlay.tar.gz`, `sapphire-kernel.img`,
`SapphireDualBoot.apk`, `sapphire-update-VERSION.supdate`, `sapphire-install.sh`. The installer takes the newest
GitHub release (pre-releases included) that has `sapphire-recovery.zip`.

**Rules:** never commit or redistribute Apple's files (everything from Apple comes from the user's IPSW); never write
`persist`, the modem or RPMB; no personal or per-phone data in the overlay (`installer/overlay/scrub.py`).

Credits: Sapphire — Angelpro09_Dev and contributors. XNU (Apple, APSL). HackiOS (Metal driver, MIT/APSL). OrangeFox.
Magisk (libbootctl, GPLv3). Procursus, ElleKit, Sileo, Zebra. apfs-fuse. hfsprogs. libheif, libde265. Mesa (freedreno).
