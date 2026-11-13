# Installing on Windows

> Read **[Before you install](Before-you-install)** first. **The first install erases Android.**
> The installer and the apps follow your system language (Spanish or English). Button names are given in English,
> with the Spanish label in brackets.

## 1. Get the files
Two ways — both work:
- **Easiest:** download only **`SapphireInstaller.exe`** from the
  [latest release](https://github.com/Angelpro09xd/ios-sapphire/releases) and run it. It downloads adb/fastboot from
  Google and everything else from the release by itself.
- **Offline:** download **`Sapphire-v0.1.8-test.zip`**, unzip **everything** into one folder (do not run the
  installer from inside the ZIP), and run `SapphireInstaller.exe` from that folder: it uses the files next to it.

Windows SmartScreen may warn about an unknown app: *More info → Run anyway*.

## 2. Install
1. **Choose "Install iOS from scratch"** [*Instalar iOS desde cero*]. (For a new version, a clean install is
   the recommended path — see [Updating](Updating).)
2. **Phone.** Connect the phone with **Android running and USB debugging on**, and accept the prompt on the phone.
   The installer reboots it into OrangeFox and loads Sapphire there: the phone shows Sapphire's logo and
   *"Complete the steps on the PC"*.
   - Already in OrangeFox or in fastboot? That works too.
3. **iOS.** *Choose IPSW…* [*Elegir IPSW…*] and pick `iPhone10,3,iPhone10,6_16.7.16_20H392_Restore.ipsw`.
   Leave *Use the kernel from the Sapphire release* [*Usar el kernel de la release de Sapphire*] checked.
4. **Storage** [*Espacio*]. Drag the slider to split the space. **A red warning means Android will be erased.**
5. **Confirm** [*Confirmar*]. Read the summary, tick the boxes, and choose what to boot at the end:
   - *Boot Android and install the Sapphire Dual Boot app* (recommended)
     [*Arrancar Android e instalar la app Sapphire Dual Boot*], or
   - *Boot iOS right away* [*Arrancar iOS directamente*].
6. **Install.** **Do not unplug the cable.** The phone's screen shows each step with a progress bar. About 15 minutes:
   ~4 to send iOS to the phone, ~7 to build it there, then the kernel and the release's update.

When it finishes, the phone boots what you chose. If you chose Android, open **Sapphire Dual Boot** and tap
*Restart to iOS* [*Reiniciar en iOS*].

Next: **[The first boot](First-boot)** — it is slow, do not interrupt it.
