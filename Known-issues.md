# Known issues (v0.1.8-test)

## Be careful
- **Do not hold the side button together with a volume button.** On an iPhone that shows the power-off slider; here
  the slider does not appear and iOS can start **Emergency SOS**, which may call emergency services. Power off or
  restart from the **Android** app or OrangeFox. A long press of the side button alone tries to open Siri, which does
  not work.

## Not working yet
- Personal Hotspot.
- GPS.
- YouTube / hardware video decoding (some video players show "Something went wrong").
- USB accessories (USB-C DACs, keyboards, drives): only the USB link to a PC works.
- FPC fingerprint sensors (Goodix works).
- The PC does not see the phone as an iPhone (no Photos/iTunes access over USB).
- Siri, Apple ID / App Store purchases (FairPlay).

## Rough edges
- An app opening for the first time can show black for a moment.
- Calls on speaker: the other side may hear an echo; the volume buttons do not change call volume.
- Call audio can take a little while after boot.
- Some carriers need *Data Roaming* on for mobile data.
- Status bar items are laid out like an iPhone X notch, not around the punch-hole camera.
- Freeform, Safari and Photos have some visual glitches.
- Battery: charging is slow (5 V, about 0.4–0.9 A into the battery).

Report anything else: [Reporting bugs](Reporting-bugs).
