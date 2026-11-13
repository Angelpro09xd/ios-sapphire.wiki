# Updating

There are two ways to get a new version.

## Clean install (recommended for 0.1.8)
Run the installer and choose **Install iOS from scratch**, keeping the **same storage split**:
- iOS is erased and installed again (its apps and data are lost);
- **Android is kept** as long as the split does not change.

Some versions (like **0.1.8**) change iOS system files and launchd's job cache that older installs already modified;
for those the release notes ask for a clean install — it is the tested path.

> **0.1.8: reboot iOS once more after the first boot** (or after updating). Some fixes (home-screen edit mode,
> Settings hang, Wi-Fi at boot) are in launchd's boot cache, which iOS reads before the update is applied at boot;
> they take effect from the second boot.

## Update mode (iOS, its apps and data kept)
1. In iOS open the **Android** app and tap **Update Sapphire** — the phone restarts into OrangeFox.
   (From Android: *Sapphire Dual Boot → Tools → Recovery*. Or press **Volume up** while the Sapphire boot screen is up.)
2. Connect the phone, run the installer and choose **Update Sapphire** [*Actualizar Sapphire*]
   (Linux: `bash sapphire-install.sh --update`).
3. It sends the update (`.supdate`) and the new kernel, goes back to iOS by itself and applies the update as it starts.

Installed **v0.1-test**? Its iOS cannot apply updates by itself: install from scratch once.
