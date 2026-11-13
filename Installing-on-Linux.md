# Installing on Linux

> Read **[Before you install](Before-you-install)** first. **The first install erases Android.**

The Linux installer is a shell script that does exactly what the Windows app does.

## 1. Requirements
```sh
# Arch
sudo pacman -S android-tools python
# Debian / Ubuntu
sudo apt install adb fastboot python3
```
Make sure your user can talk to the phone over USB (udev rules for Android devices; `adb devices` must list it).

## 2. Get the files
Download **`Sapphire-v0.1.8-test-linux.zip`** from the
[latest release](https://github.com/Angelpro09xd/ios-sapphire/releases) and unzip **everything** into one folder.
It contains `sapphire-install.sh`, the recovery ZIP, Sapphire's files (`sapphire-overlay.tar.gz`), the kernel, the
Android app and the release's update (`.supdate`).

## 3. Install
Connect the phone with Android running and USB debugging on, then:
```sh
cd Sapphire-v0.1.8-test-linux
bash sapphire-install.sh /path/to/iPhone10,3,iPhone10,6_16.7.16_20H392_Restore.ipsw
```
The script asks the same questions as the Windows app (how to split the storage, what to boot at the end) and shows
each step. **Do not unplug the cable** while it runs (~15 minutes).

### Update an existing install instead
```sh
bash sapphire-install.sh --update
```
(See [Updating](Updating) — for 0.1.8 a clean install is recommended.)

## Notes
- `fastboot` on some Linux setups is flaky: if a step says the phone does not support slots or is not found,
  unplug and plug the cable back and run the script again — it resumes safely.
- A graphical front-end for this script is being made by a tester (Qt6, AppImage); until it is published in a
  release, the script is the supported way.

Next: **[The first boot](First-boot)**.
