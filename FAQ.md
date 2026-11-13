# FAQ

**Is this an emulator?**
No. iOS runs natively on the phone's CPU with a kernel (XNU) built for this phone and drivers written for its hardware.

**Will it erase Android?**
The **first** install does (Android's data partition has to shrink). Reinstalling later with the same storage split
keeps Android.

**Why do I have to download the IPSW myself?**
Sapphire never redistributes Apple's files. The installer builds iOS on the phone from your own IPSW.

**Which IPSW?**
Only `iPhone10,3,iPhone10,6_16.7.16_20H392_Restore.ipsw` (iPhone X, iOS 16.7.16).

**Does it work on the Redmi Note 13 5G / Pro / Poco?**
No — only the Redmi Note 13 4G (sapphire / sapphiren).

**Can I use my Apple ID / App Store?**
No (no FairPlay). Use Sileo, Zebra and TrollStore/IPA installs.

**How fast is it?**
The GPU uses a Metal driver ported to the phone's Adreno 610. Animations are smooth; home screen swipes run around
25–35 fps, app animations a bit more.

**Is the headphone jack supported?**
Not confirmed yet — if you try wired headphones, report whether they work.

**How do I go back to only Android?**
Just keep using Android (Sapphire Dual Boot stays on Android). A later release will offer giving the iOS space back.
