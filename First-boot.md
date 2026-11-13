# The first boot

The first boot after installing is **slow**: iOS creates all its data, Sapphire finishes its setup and applies the
release's update, and the GPU driver compiles and saves its shaders.

- It can stay on the boot logo or the Apple logo for **up to 15 minutes**.
- **Do not restart it** during that time.
- Still stuck after 20 minutes? Restart **once** (hold Power): the second boot is normal.

> **0.1.8: reboot iOS once more after the first boot** (or after updating). Some fixes (home-screen edit mode,
> Settings hang, Wi-Fi at boot) are in launchd's boot cache, which iOS reads before the update is applied at boot;
> they take effect from the second boot.

Once on the home screen, give it another minute: the jailbreak's apps (Sileo, Zebra) appear by themselves.

**The first boot draws with OpenGL** while the Metal shaders are compiled; from the next boot on, Metal is used and
everything is smoother. Opening an app for the first time can stutter for a moment while its shaders are learned.

## Setup
iOS's Setup Assistant runs like on an iPhone. Skip Apple ID (it does not work here). Set a **passcode** if you want
the fingerprint to unlock the phone.

Next: **[Daily use](Daily-use)**.
