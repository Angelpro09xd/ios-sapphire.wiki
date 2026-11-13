# Release notes

## v0.1.8-test — install from scratch
> **0.1.8: reboot iOS once more after the first boot** (or after updating). Some fixes (home-screen edit mode,
> Settings hang, Wi-Fi at boot) are in launchd's boot cache, which iOS reads before the update is applied at boot;
> they take effect from the second boot.

- **Wi-Fi works seconds after boot** (it took ~5 minutes): the kernel publishes the network-stack service configd waited for.
- **The Wi-Fi list refreshes**: networks that are gone are forgotten, new ones are listed even in crowded places.
- **Bluetooth finds and connects devices** (headphones tested).
- **Mobile data on other carriers**: the data call uses the APN Android set up for your SIM.
- **Settings no longer hangs** in Privacy, Storage and the per-app panes.
- **Double-tap to wake.**
- **Battery percentage from real charge counting** with the battery's own curve.
- **IPA installer** of the Android app works on the iOS side.
- **Graphics**: CoreAnimation's shaders compiled from the phone's own, per effect — no more blue/red flashes or
  green/purple app-switcher previews; home-screen edit mode and stale pieces on screen fixed.
- **Huella in English.**
- A clean install now also applies the release's update at the first boot.

## v0.1.7-test
- **Real Metal on the GPU**: HackiOS's Metal driver ported to the Adreno 610.
- The GPU recovers by itself if it hangs.
- Work of apps being opened goes to the small cores.

Full notes for every version: [GitHub releases](https://github.com/Angelpro09xd/ios-sapphire/releases).
