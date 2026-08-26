# DiMagisk
Root access and system modifications for GWM/Haval headunits running the Harman GWMv2 platform.

DiMagisk installs Magisk, LSPosed and a curated set of modules in a single step, without requiring you to patch anything by hand. Everything is tailored to the headunit — stock builds of Magisk aren't safe to install here.

> [!WARNING]
> This modifies the system software of your car's headunit!
> A failed or interrupted installation can leave the unit unbootable. 
> You are doing this at your own risk — the author accepts no liability for any damage.

## Supported devices

| Platform | Android | Models | Status |
|---|---|---|---|
| Harman GWMv2 | 8.1 | Haval Jolion 2021-2025 (CN, RU) | Supported |

If your headunit is not listed, **do not install** — it will most likely fail and may render the unit unusable. Check your platform first.

## Features
Section will be updated later. See CHANGELOG.md now.

## Requirements
- Windows PC with the DiMagisk Installer for Windows, or an Android phone with the DiMagisk Installer for Android
- USB A-to-A cable or Wi-Fi hotspot
- Estimated time: up to 1 hour

## Installation
Manual installation instructions will be added later. For automated installation, use the DiMagisk Installer for Windows or Android.

> [!TIP]
> Open the Magisk app, go to **Settings** and turn off **Tapjacking protection**. Screen overlays — BackButton, LADB, JolionMagic and similar otherwise block the root request dialog, and grants silently fail.

## Updating
The installer checks for new versions on its own and will offer to update.
You can also update manually by running the latest installer again; your settings and installed modules are preserved.

Do **not** update Magisk from inside the Magisk app. The bundled build is matched to the installed boot image, and upgrading it independently will break root.

## Uninstallation
> [!CAUTION]
> **Never use "Uninstall Magisk" in the Magisk app.** It restores a ramdisk that doesn't match this head unit and leaves it in a permanent recovery loop. Recovery from that state **isn't planned for publication**.
To remove DiMagisk safely, see the "Uninstall" page in the DiMagisk Installer.

## Troubleshooting
**Root requests do nothing when I tap "Grant".**
Tapjacking protection is on — see the tip under Installation.

If none of this helps, see Support below. Please include your head unit model,
the DiMagisk version and what you were doing when it broke.

## Payload
The installer ships the following components:

| Path | Contents |
|---|---|
| `/core` | Core applications — the Magisk app |
| `/boot` | Patched `boot.img` for this platform |
| `/module` | Magisk modules |
| `/lsposed` | LSPosed modules |
| `/priv-app` | Modified system apps and resource overlays |

## Support
- Forum: [4PDA](https://4pda.to/forum/index.php?showtopic=1047354)
- Telegram: [@DymOK](https://t.me/DymOK)
- Group chat: [HUT_Jolion](https://t.me/HUT_Jolion)

## Distribution
Builds are published only in the [Releases](../../releases) section of this repository. Mirrors are welcome as long as they link back here. If you publish a modified build, please rename it — otherwise its bug reports end up with me.

## Donations
Ozon Bank (Russia): https://finance.ozon.ru/apps/sbp/ozonbankpay/019f274e-bcbb-7b2a-9fff-5a121a1cf0f1
Boosty: https://boosty.to/dymok93/donate

## License
DiMagisk components are licensed under the [MIT License](LICENSE).
Third-party components, including Magisk and LSPosed, are distributed under their own licenses — see [NOTICE](NOTICE) and [THIRD_PARTY.md](THIRD_PARTY.md).