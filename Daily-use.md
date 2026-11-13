# Daily use

## Switching systems
| From | To | How |
|---|---|---|
| Android | iOS | Open **Sapphire Dual Boot** → *Restart to iOS* [*Reiniciar en iOS*]. The phone stays in iOS until you switch back. |
| iOS | Android | Open the **Android** app → *Restart to Android* [*Reiniciar en Android*]. |
| iOS | OrangeFox (to update) | **Android** app → *Update Sapphire* [*Actualizar Sapphire*]. |

**Power off / restart:** use the Android app (or OrangeFox). **Do not hold the side button together with a volume
button** — the power-off slider does not appear and iOS can start **Emergency SOS** instead (see
[Known issues](Known-issues)).

**Double-tap to wake:** with the screen off, tap twice quickly in the middle of the screen.

## Sapphire Dual Boot (Android app)
Besides switching to iOS it can browse iOS's files and photos, show the iOS kernel log
(*Tools → iOS log* [*Herramientas → Registro de iOS*]), copy the fingerprint calibration to iOS, and queue **IPA files**
to be installed in iOS at its next boot.

## Apps and tweaks
- **Sileo and Zebra** are installed with the usual repos added. Third-party tweaks (Cylinder, SnowBoard, Filza…) are
  **not** included — install them from Sileo.
- **TrollStore helper** is included; IPAs can also be installed from the Android app (above).
- `mobile` and `root` have **no password**: if you use SSH or sudo, set one with `passwd`.

## Fingerprint (Huella)
Enroll fingers in the **Huella** app. The fingerprint unlocks the phone only when iOS has a **passcode**
(*Settings → Passcode*). Error **1004** = this phone's sensor calibration is missing: in Android open
*Sapphire Dual Boot → Tools → "Copy this phone's calibration to iOS"*, then start iOS. Only the Goodix sensor is
supported (some phones have an FPC sensor — not yet).

## SIM, calls and data
iOS asks for the SIM PIN on the lock screen like an iPhone. Calls, SMS and mobile data work. Mobile data uses the APN
Android configured for your SIM. If data only works with **Data Roaming** on, report it with your carrier and country.

## Wi-Fi and Bluetooth
Wi-Fi comes up a few seconds after boot. Bluetooth headphones pair and connect; open *Settings → Bluetooth* with the
device in pairing mode. Personal Hotspot is not available yet.
