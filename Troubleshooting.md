# Troubleshooting

### The installer cannot find the phone
Use another USB port and cable. In Android check *Developer options → USB debugging* and accept the prompt on the phone.
On Linux, check that `adb devices` lists the phone (udev rules).

### "This IPSW is for …" / "is iOS …"
Only `iPhone10,3,iPhone10,6_16.7.16_20H392_Restore.ipsw` works.

### The install stopped with an error
Android is not affected (unless it was erasing it for a new split). The phone stays in OrangeFox: run the install again.
If it keeps failing, copy the log from the installer's window into a [bug report](Reporting-bugs).

### The phone boots to the Xiaomi logo / fastboot instead of iOS
Put the phone in fastboot (Power + Volume down) and run:
```
fastboot getvar current-slot
fastboot set_active a      # the Android slot (usually a)
fastboot reboot
```
Android boots. Then run the installer again.

### Stuck on the Apple logo on the first boot
Normal for up to 15 minutes — see [The first boot](First-boot). After 20 minutes restart once.

### Settings menus hang / Wi-Fi takes 5 minutes after boot
Fixed in **0.1.8** — install it from scratch.

### The screen shows parts of old frames, or icons look cut in edit mode
Fixed in **0.1.8**.

### No sound / no SIM / no fingerprint
These come from your Android firmware's modem partition, read by name, so any HyperOS version should work. If one is
missing, report it with your HyperOS version and the iOS kernel log (*Sapphire Dual Boot → Tools → iOS log → Share*).

### Fingerprint error 1004
Copy the calibration: *Sapphire Dual Boot → Tools → "Copy this phone's calibration to iOS"*, then start iOS.

### An app shows black for a moment when it opens
A known issue (first launch of an app). It goes away once the app has been opened before.
