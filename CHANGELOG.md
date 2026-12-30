# Changelog
## Version 0.7.0 Beta (30-12-2026)
Introduced EvsRec: a dashcam recording all four 360° cameras to a USB drive.
Faster app cold starts and boot thanks to an extended zygote class preload list.
Protected CarService and SystemUI from being killed when the boot stalls (climate "Off"/"--" or a missing status bar until reboot).
Added a "powered by DiMagisk" boot splash.
VhalExt: new vehicle properties — engaged gear, cabin and tyre temperatures, brakes, lamps and pedals.
Various fixes and improvements across bundled components.

### Magisk modules
1. EvsRec v0.9.1
   * Dashcam recording from the four 360° (AVM) cameras to a USB drive, without extra hardware
   * See the [EvsRec documentation](EVSREC_GUIDE.md) for setup, recording layout and limitations
2. VhalExt v1.4.0
   * New on-change properties (all global, read only):
      |Property|Name|Type|Unit / values|Not available|
      |---------|----------|----------|----------|----------|
      |`0x21401027`|Engaged gear|int32|1–7, 8 = R, 0 = P or N|`-1`|
      |`0x21401029`|Instantaneous fuel consumption unit|int32|1 = L/h, 0 = L/100 km|`-1`|
      |`0x21601004`|Cabin temperature|float|°C|`-100`|
      |`0x21401018`–`0x2140101B`|Tyre temperature FL, FR, RL, RR|int32|°C|`-100`|
      |`0x21401006`|Brake pedal switch|int32|1 = pressed|`-1`|
      |`0x21401026`|Brake force (driver or ESP)|int32|1 = braking|`-1`|
      |`0x21401007`|ESP switched off by the driver|int32|1 = off|`-1`|
      |`0x21401028`|Light switch in AUTO|int32|1 = AUTO|`-1`|
      |`0x2140101D`|High beam|int32|1 = on (also a flash)|`-1`|
      |`0x2140101F`|Rear fog lamp|int32|1 = on|`-1`|
      |`0x21401022`|Bonnet|int32|1 = open|`-1`|
      |`0x2140101C`|Engine warning lamp (MIL)|int32|1 = on|`-1`|
      |`0x21401023`|Charging warning lamp|int32|1 = on|`-1`|
      |`0x21601007`|Barometric pressure|float|kPa|`-1`|
      |`0x21401017`|Gearbox ratio code (raw)|int32|gearbox-specific code; prefer the engaged gear|`-1`|
   * New poll properties: `0x21601005` accelerator pedal and `0x21601006` throttle (float, %, `-1` when not available; throttle only with the engine running)
   * `-100` is the sentinel for the temperatures because `-1` is a valid reading
   * The instantaneous fuel consumption now carries its unit in a separate property, so it no longer has to be derived from the vehicle speed
   * Before the first CAN frame after boot every property reads `0`: treat a `0` as real once the uptime is past ~20 s
   * The MIL and charging lamps read `1` with the ignition on and the engine off: this is the lamp self-check, not a fault
3. BootSplash v1.0.0 (Text)
   * "powered by DiMagisk" under the HAVAL logo on the boot splash
   Remark: on 11.55, engaging reverse during the boot splash shows the stock logo after the camera closes, as on a stock HUT.
4. MiscConfig v1.4.0
   * Replaced the stock zygote preload list (98 classes) with an extended one (5508 classes): the AOSP 8.1 list adapted to the HUT, plus `android.car` and framework classes used by the HUT apps
   * Faster app cold starts: up to 30% for launchers and Settings, 5–15% for Yandex apps
   * `boot_completed` reached ~2 s earlier and with less spread

### LSPosed modules
1. GwmCorePatch v1.7.0
   * Extended the process start timeout for processes that are still alive but stalled before attaching, which happens when many processes start at once during boot
   * Prevents the loss of CarService (climate "Off" and outside temperature "--" in the status bar) and of SystemUI (no status bar or wallpaper until reboot) on slow boots
   * The timeout is extended in 2.5 s steps by up to `persist.gwmcorepatch.start_timeout.max_extra_ms` (default: `10000`, max: `60000`, `0` disables), read at boot; dead processes are still cleaned up within 2.5 s

## Version 0.6.0 Beta (06-12-2026)
Dropped time synchronization via the T-Box local NTP server.
Introduced VhalExt: extra CAN signals as vendor VHAL properties.
Fixed DTS profile reset and bass loss after reboot.
Fixed navigation prompts freezing on the cluster and HUD with Yandex Navigator.
Added Bluetooth pairing with PIN and passkey entry.
Various fixes and improvements across bundled components.

### Magisk modules
1. VhalExt v1.2.0
   * Publishes CAN signals that the stock vehicle HAL decodes but discards as vendor properties:
      |Property|Name|Type|Unit|Not available|Change mode|
      |---------|----------|----------|----------|----------|----------|
      |`0x21401000`|Fuel level|int32|L|`-1`|on change|
      |`0x21601000`|Average fuel consumption|float|L/100 km|`-1` (not computed yet: parked or the first ~2 min of a drive)|on change|
      |`0x21601001`|Instantaneous fuel consumption|float|L/h when stopped, L/100 km from ~3 km/h|`-1`|on change|
      |`0x21601002`|Longitudinal acceleration (ESP), + forward|float|m/s²|`-100` (ESP data invalid or ignition off)|poll|
      |`0x21601003`|Lateral acceleration (ESP), + left|float|m/s²|`-100`|poll|
   * Both fuel consumption values are capped at 29.99, as on the cluster. The instantaneous value doesn't carry its unit: pick it from the vehicle speed (L/h until ~3 km/h, then L/100 km until a full stop)
   * Haval Chitu and Haval Jolion (China) steering wheel keys are published as stock `HW_KEY_INPUT` events: "*" — keycode `1001`, WeChat — keycode `1002`
   * Signals are read via `CarVendorExtensionManager` (`get()` and change callbacks, requires `android.car.permission.CAR_VENDOR_EXTENSION`). Harman's `CarVendorAdaptor` delivers change notifications only
   * Poll properties emit no change events - read them with `get()`
2. MiscConfig v1.3.0
   * The log buffer size is now set through `persist.logd.size.main` and `persist.logd.size.system` on module installation instead of `logcat -G` at every boot, and is applied immediately without a reboot
   * `persist.miscconfig.log_size` (default: `16M`, min: `64K`) is read only on installation: reinstall the module after changing it. Invalid values fall back to the default with a warning
   * Uninstalling the module restores the stock log buffer sizes
   * adbd keep-alive retries less often if adbd keeps stopping
3. SecureTimeConfig v1.2.0
   * Removed provisioning of the T-Box T4/T5 as a local NTP server
   * Added a Magisk action for time synchronization diagnostics
   Remark: T-Boxes that were already provisioned keep running the NTP server, but the HUT no longer queries it.
4. AvmUnderlay v1.0.1
   * Removed the grey area (~20–30 cm wide) around the car model in the 360° view; only the red bumper outlines and camera stitching seams remain
5. AudioTuner v1.4.16 by @DarkAdmin
   * Fixed the DTS profile resetting and bass loss after reboot

### LSPosed modules
1. GwmCorePatch v1.6.0
   * Removed time synchronization via the local NTP server on T-Box: under GNSS spoofing the T-Box served its own GPS time as trusted NTP time, which the HUT's cross-check against GPS couldn't detect
   * `persist.securetimeconfig.*` properties are no longer used
   * Public NTP servers are still queried over Wi-Fi, USB modems and the T-Box mobile Internet
   * Fixed apps' Settings requests being redirected to Android Settings even when the redirect is disabled
   * Fixed boot hanging on the splash screen when no default launcher is selected and the home app chooser is shown
   Warning: HUTs without Internet access (T-Box 2024) now set the time only from the instrument cluster clock.
2. YandexMapKitHook v1.2.0
   * Fixed navigation prompts on the cluster and HUD freezing when Yandex Navigator recreates its navigation binding
3. GwmSettingsHook v1.4.1
   * Added support for `PAIRING_VARIANT_PIN`, `PAIRING_VARIANT_PIN_16_DIGITS` and `PAIRING_VARIANT_PASSKEY` - pairing with devices that require PIN or passkey entry (e.g. ELM327 Bluetooth adapters)
   * Fixed closing the QuickSettings panel (left side panel) in split screen
4. GwmMods v4.5 "CarService" by @Semiazas
   * Enlarged controls, icons, buttons and fonts
   * Moved steering wheel button interception to CarService
   * Added Phone, Home and Back actions for the steering wheel buttons
   * The Phone and Voice Assistant buttons now support short, long and double presses, as the M button already did
   * Added support for the Haval Chitu "*" and WeChat steering wheel buttons (requires VhalExt v1.1.0 or higher)
5. GwmSoundUnlock v1.0.9 by @DarkAdmin
   * Removed the "Driver" DTS profile: the DSP libraries don't fully support it, and it reset to "Center" after reboot
6. TODCarHmiHook v1.8 by @DarkAdmin
   * Restored the stock 1000 ms long-press delay for the steering wheel buttons; the shortened 300 ms delay now applies only to the volume buttons

## Version 0.5.0 Beta (06-10-2026)
Mitigated a stock firmware issue where the climate status in the status bar shows "Off" and outside temperature "--" after boot.
Added internet over USB modems (CDC-ECM/CDC-NCM).
Introduced Widevine DRM L3 for video streaming services.
Added support for Bluetooth HID devices (volume knobs, keyboards, mice, etc.).
Improved system time synchronization via T-Box.
Various fixes and improvements across bundled components.

### Magisk modules
1. UsbModemAuto v1.20.2 by @DarkAdmin
   * Introduced support for USB modems with CDC-ECM/CDC-NCM protocol without the zero-CD phase (ZTE MF79U and analogues from Alcatel/TCL)
   * Added automatic switching of Huawei E3372h, E3531, E5573, and E8372h modems to HiLink mode for internet sharing
   Warning: RNDIS protocol (modems for Windows and wired tethering from an Android phone) isn't supported
2. MiscConfig v1.2.0
   * Increased `/proc/sys/vm/watermark_scale_factor` to 500 at boot time to reduce direct reclaim stalls, which cause CarService startup failures
   * Lowered it to 100 after boot to improve system responsiveness
   * Added configurable logcat buffer size: `persist.miscconfig.log_size` (default: `16M`)
3. Houdini v1.1.0
   * Removed support for aarch64 executables due to lack of demand
   * Decreased the number of mounts to reduce competition for namespace_sem in the Linux kernel
4. WideVineDrm v1.0.0
   * Added Widevine DRM L3 libraries for displaying DRM-protected content in video streaming services (KION, Okko, Ivi, KinoPoisk, etc.)
5. SecureTimeConfig v1.1.0
   * Provisioning the T-Box T4/T5 to run a local NTP server operating under mobile Internet restrictions
6. TboxGuard v1.0.3
   * Selective blocking of traffic to T-Box, except for NTP and DNS
   * Automatic restoration of mobile network and APN settings upon module installation
   * Added support for time synchronization via the T-Box acting as a local NTP server (T-Box T4/T5) or via mobile Internet (legacy T-Box T4)

### LSPosed modules
1. GwmUethEthernet v1.15.3 by @DarkAdmin
   * Added modem USB network status display in the status bar
   * Blocked the "Device not supported" notification for USB modems
2. GwmAaHook v1.3.0
   * Improved wireless Android Auto/CarPlay connection speed and stability after HUT sleep and reboot
   * Suppressed error dialogs when phone is disconnected due to vehicle shutdown
   * R8-optimized (without obfuscation) build for reduced APK size and increased performance
   Warning: after the update, Android Auto/CarPlay devices may need to be re-paired via cable. Simultaneous use of two or more iPhones with wireless CarPlay is still not supported
3. YandexMapKitHook v1.1.0
   * Support for Yandex.Navigator v30.x
4. GwmCorePatch v1.4.4
   * Limited Wi-Fi network scan interval to 20 seconds
   * Requests to open Settings from apps now open Android Settings instead of GWM Settings
   * Added support for invoking AOSP Global Actions (Power Menu) with bugreport item for saving logs to the device
   * Added time synchronization via a local NTP server on T-Box
   * Updated the NTP server list for Russian vehicles to vniiftri and ix.ru to ensure operation during mobile Internet restrictions
   * Disabled captive portal check for T-Box and Wi-Fi networks, while keeping it enabled for USB modems
5. GwmStatusBarHook v1.3.2
   * Added support for AOSP Global Actions (Power Menu) UI
   * Added AOSP reboot spinner animation
   * Bluetooth indicator in status bar ignores BT HID devices
6. GwmSettingsHook v1.3.1
   * Added support for `PAIRING_VARIANT_CONSENT` - pairing by user confirmation without passkey entry
   * Added support for up to 6 simultaneously connected BT devices, with profile-specific limits: A2DP - 1 (stock), HFP - 2 (stock), HID/GATT - 6
   * Fixed the "Connected" status display for BT HID devices in both GWM and Android settings
7. GwmClusterHook v1.2.0
   * Fixed the display of distances over 999 km from CarPlay guidance
   * Accelerated startup of processes loading the module
8. GwmMods v3.9 "Van Canto" by @Semiazas
   * Redesigned the user interface
   * Fixed default setting values
   * Added a toggle to enable/disable wireless AA/CP
   * Added a power menu trigger from the status bar (enabled by default) and steering wheel buttons (user-configurable)
   * Added the "GWM Voice Assistant" action for assignment to steering wheel buttons
   * Forced GwmMods launch via the "Clock" button in Dealer Mode
9. GwmRadioFmOnly v1.0.1 by @DarkAdmin
   * Fixed error messages in the tuner application logs

### System App Mods and Overlays
1. GwmSystemUI v1.3.0
   * Integrated AOSP Global Actions (Power Menu) UI
2. BluetoothOverlay v1.0.0
   * Enabled HidService for BT HID/GATT devices

### Other tweaks
* Fixed screen turning off when the volume knob is connected
* Boot image backup includes the slot and firmware version in the filename
* Changed the recovery partition type code from A003 (Recovery) to 8300 (Linux Filesystem) due to limitations of the legacy sgdisk
* Automatically granted su access to shell on initial installation
* Uninstalling via the DiMagisk installer automatically removes the Magisk app (shortcut)

## Version 0.4.0 Beta (26-08-2026)
Introduced wireless CarPlay support.
Enabled multi-window mode: split screen, picture-in-picture, and launching activities on secondary displays.
Hardened the system clock against GNSS spoofing.
Various fixes and improvements across bundled components.

### Core components
1. MagiskOverlay v1.0.0
   * Resource overlay for the Magisk app
   * Hides the Install and Update actions and turns the Uninstall button caption into a warning

### Magisk modules
1. LSPosed v1.11.0-7209-DiMagisk.2 (GWMv2-specialized patch)
   * Wait for the LSPosed daemon to come up, fixing long hangs on the Haval splash screen
2. AudioTuner v1.4.13 by @DarkAdmin
   * Reduced bass and treble gain
   * Cleaner sound due to notched out resonant frequencies of the cabin trim
   * Added support for project code 36 — early production Chinese Haval Jolion (`ro.vehicle.config.AAA` property)
3. ChimeConfig v1.1.11 (co-developed with @DarkAdmin)
   * Fixed chime volume (turn signals) ramping up on its own once the car starts moving
4. SecureTimeConfig v1.0.0
   * Blocked GNSS time updates, preventing clock jumps under GPS spoofing
5. FeatureConfig v1.0.1
   * Enabled Android features:
      * `android.software.picture_in_picture` — picture-in-picture support
      * `android.software.activities_on_secondary_displays` — for launchers using virtual displays

### LSPosed modules
1. GwmAaHook v1.2.4
   * Introduced wireless CarPlay
   * Fixed a power state handling bug that made HVAC report the ignition as off
     and left temperature readings blank
2. GwmStatusBarHook v1.2.2
   * Added split screen and picture-in-picture support
   * Configurable split ratio and PiP window size:
      * `persist.gwmstatusbarhook.multi_window.split_ratio` — width of the smaller pane in an off-centre split, as % of display width (10–45%, default 35%)
      * `persist.gwmstatusbarhook.multi_window.pip_size` — PiP window height as % of display height (15–75%, default 35%)
   * Swap the two split apps by double-tapping the divider
      * `persist.gwmstatusbarhook.task_swap.enable` (default: `true`)
   * Added button support:
      * `persist.gwmstatusbarhook.backbutton.enable` — Back (default: `false`)
      * `persist.gwmstatusbarhook.recentsbutton.enable` — Recents (default: `false`)
   With GwmMods installed, its own buttons are used instead.
3. GwmCorePatch v1.2.2
   * Added framework-side split screen and picture-in-picture support
   * Configurable split ratio and PiP window size:
      * `persist.gwmcorepatch.multi_window.split_ratio` — width of the smaller pane in an off-centre split, as % of display width (10–45%, default 35%)
      * `persist.gwmcorepatch.multi_window.pip_size` — PiP window height as % of display height (15–75%, default 35%)
4. GwmClusterHook v1.1.3
   * Next street name can be shown in uppercase on the HUD for better legibility
      * `persist.gwmclusterhook.hud.next_road_name.uppercase` (default: `false`)
5. GwmMods v3.3 "Sabaton" by @Semiazas
   * Added interception and remapping of short and long presses on the steering wheel Phone and Voice Assistant buttons, in addition to M
   * Added the stock action as an option for the M button — cycling audio sources
   * Added Back and Recents buttons
   * Added extra status bar buttons (Clock, Temperature, Navigation, Music), each with an option to hide its icon
   * Added a settings UI for multi-window mode and HUD output
   * Adapted for split screen
6. GwmDealerMode v1.0.0
   * Hides every non-system app from the launcher home screen, keeping third-party apps out of sight during dealer visits
7. GwmSoundUnlock v1.0.1 by @DarkAdmin
   * Unlocked 6 DTS profiles instead of the stock 3
8. GwmRadioFmOnly v1.0.0 by @DarkAdmin
   * Disabled the AM band
   * Switch radio presets from the steering wheel buttons
9. TODCarHmiHook v1.4 by @DarkAdmin
   * Audio no longer cuts out when the TOD screen appears while CarPlay is active
10. YandexMapKitHook v1.0.8
   * Yandex Navigator no longer crashes at startup when GwmClusterHook is absent
   * Fixed rounding for distances to the next manoeuvre above 300 km

**Note:** some settings are exposed by more than one module. This is a known consequence of the modular layout and is harmless — GwmMods hides the duplicates in its UI. It will be cleaned up in a later release.

### System App Mods and Overlays
1. SystemUI v1.2.1
   * Added the AOSP PiP UI component
   * Fixed Recents
   Stale entries left over from earlier builds clear themselves after a few reboots, or immediately if Recents are cleared by hand.
2. GwmSettingOverlay v1.0.3
   * Fixed the Russian translation for the volume setting: "System" actually controls the startup volume cap, and is now labelled accordingly
3. GwmVehicleOverlay v1.0.4
   * Fixed the Russian translation of AVM setting: "Auto-park exit speed" actually sets the speed at which the 360° view closes, and is now labelled accordingly

## Version 0.3.1 Beta (07-07-2026)
Added nagivation prompts receiver for Yandex applications, and also minor optimizations and bugfixes.

### Magisk modules
1. AudioTuner v1.4.8 by @DarkAdmin
   * Loudness level increased by 10%
   * Frequency response adjusted based on the "Pink Noise" test
   * Fixed DTS sound stage position

### LSPosed modules
1. YandexMapKitHook v1.0.6 
   * Sending navigational prompts to GwmClusterHook from Yandex.Navigator, Yandex.Maps and Yango Maps installed on the HUT (including both official builds and mods)
   * Two backends are supported:
      * NaviKit - Yandex.Navigator 6.x-v19.x
      * MapKit - Yandex.Navigator v20.x and higher
   * When used with NaviKit, prompts don't freeze when frequently rebuilding a route due to GPS spoofing, unlike with the Yandex.Navigator's UI
2. GwmClusterHook v1.1.2
   * Displaying navigation prompts from YandexMapKitHook on the HUD
   * Removed redundant logging
3. GwmMods v2.2 by @Semiazas
   * Launcher icon is enabled by default
   * GwmCardView (right panel with clock) is disabled by default
   * Action "nothing" for the M button
   * Option to display the clock in black regardless of the status bar background
   * Increased the temperature font size in the status bar
4. GwmSettingsHook v1.2.1
   * Fixed bug that caused GWMSetting.apk to crash in China mode in firmware v7.6.1
   * R8-optimized (without obfuscation) build for reduced APK size and increased performance
   * Removed redundant logging
5. GwmCorePatch v1.1.3
   * R8-optimized (without obfuscation) build for reduced APK size and increased performance
   * Removed redundant logging
6. GwmStatusBarHook v1.1.1
   * R8-optimized (without obfuscation) build for reduced APK size and increased performance
   * Removed redundant logging

### System App Mods and Overlays
1. GwmVehicleOverlay v1.0.3
   * Shortened sentences in the RCTA fragment
   * Reduced APK size
2. GwmSpeechOverseaOverlay v1.0.1
   * Reduced APK size
3. GwmSettingOverlay v1.0.2
   * Reduced APK size
4. GwmQuickSettingOverlay v1.0.2
   * Reduced APK size

## Version 0.3.0 Beta (13-06-2026)
Implemented navigation prompts on the HUD (prompts on the cluster aren't publicly available yet).
Also fixed slow and unstable OS loading, and added new 3rd party modules.

### Magisk modules
1. Houdini v1.0.1
   * Support for arm64-v8a APK has been removed due to the lack of native library loader (there is no x64 libhoudini for Android 8.1, and porting from Android 7.0 and Android 9.0 was unsuccessful).
   * Only APK with armeabi-v7a and armeabi ABIs are supported now
   * Continues support for dynamically linked arm and aarch64 executables
2. LSPosed v1.11.1 (GWMv2-specialized patch by @DymOK)
   * Launch of lspd has been moved from the services stage to the post-fs-data stage of Magisk to avoid a race condition with the [early start of Zygote](https://source.android.com/docs/core/perf/boot-times#starting-zygote-early)
   * Eliminated Zygote restart, which slows down the launch by 15 seconds or more
3. AudioTuner v1.4.3 by @DarkAdmin
   * Audio amplifier frequency response equalization
   * Improved DTS sound stage position:
      * "front" - driver
      * "center" - default
      * "rear" - above the gearbox selector
   * Supported cars (only with DTS enabled): 
      |Project code|Vehicle|Model Year|Region|
      |---------|----------|----------|----------|
      |0x36 (54)|Haval Jolion|2021-2023|China|
      |0x44 (68)|Haval Jolion|2021-2023|Russia|
      |0x53 (83)|Haval Chitu|2021-2023|China|
      |0x82 (130)|Haval Jolion|2024-2025|China|
      |0x8F (143)|Haval Jolion|2024-2025|Russia|
   Warning: "Jolion ReaEQ DTS" module, previously available for public testing, conflicts with AudioTuner and should be removed **manually**.


### LSPosed modules
1. GwmClusterHook v1.0.6
   * Implemented displaying navigation prompts on the head-up display (HUD):
      * maneuver icon
      * distance to maneuver
      * maneuver description, name of the next street or road
   * Route guidance sources:
      * AndroidAuto (Android 9+)
      * Carplay:
         * iOS 25 and below - only Apple Maps supports route guidance
         * iOS 26 - introduced initial support for 3rd-party maps (Google Maps, Yandex Maps, Yandex Navigator, 2GIS, etc.),
         there are some bugs (for example, prompts appear only when starting a route for the _second time and further_ in the current CarPlay session, or if Apple Maps is running in the background without a route)
         * iOS 27 - no problems or limitations with any maps
   * Change the 10th HEX character of the HUD configuration from 0 to 8 - for example:
      ```
      09131000280200110000000000000000000000000000000000000000000000
      ```
      Scanmatic and its Chinese versions incorrectly read the HUD configuration and can't write it due to a software error, so Launch or its ThinkDiag clones should be used instead.
   * Navigation prompts on the cluster hasn't yet been published out of respect for the developers of an existing commercial implementation
2. GwmCorePatch v1.1.1
   * Ignoring  keyevents 24 (KEYCODE_VOLUME_UP), 25 (KEYCODE_VOLUME_DOWN) and 164 (KEYCODE_VOLUME_MUTE) from CarService for compatibility with CarService modifications by @kiprej87
3. GwmSettingsHook v1.2.0
   * Support for up to 8 quick settings tiles instead of the standard 6 (credits to @kiprej87)
   * TSR sensitivity (speed limit of the traffic sign recognition camera) has been expanded from ±10 km/h to ±15 km/h
4. GwmMods v2.1.NewTiles by @Semiazas
   * GUI for configuring other LSPosed modules
   * Editing of QuickSettings tiles
   * Added "Back" and "Recent" buttons so gestures on the "Home" button can be disabled
   * Setting the action for short, long and double pressing of the "M" button on the steering wheel:
      * Mute/Unmute
      * Play/Pause
      * Turn the screen off and on without muting the sound
      * Switching between selected driving modes
   * An app icon that can be shown or hidden in the launcher
5. TODCarHmiHook v1.2 by @DarkAdmin
   * In the TOD (Time of Data) screensaver mode, activated by holding the standard Mute button on the central panel, the sound isn't muted and the steering wheel buttons aren't blocked
   * Volume changes faster when holding the volume buttons on the steering wheel (delay before the first and subsequent button hold processing has been reduced from 1000/300 ms to 300/100 ms respectively)

### System App Mods and Overlays
1. GwmVehicleOverlay v1.0.2
   * Shortened sentences in the fragments HUD, AVM and TSR
2. GwmSpeechOverseaOverlay
   * Muted voice assistant's greeting with a warning about changing the vehicle's language

## Version 0.2.0 Beta (11-05-2026)
Introduced car settings management and improved translations of system applications.
Added support for native AOSP volume keyevents, fixed AndroudAuto bugs and installation.

### Magisk modules
1. ChimeConfig v1.1.2 (co-developed with @DarkAdmin)
   * Sound improvements by @DarkAdmin also works for Android Auto and CarPlay

### LSPosed modules
1. GwmCorePatch v1.1.0
   * Added support for input keyevents 24 (KEYCODE_VOLUME_UP), 25 (KEYCODE_VOLUME_DOWN) and 164 (KEYCODE_VOLUME_MUTE)
   Both USB volume controls and software injection work without conflicts with the standard wheel/dashboard buttons. Can be disabled by setting the system property `persist.gwmcorepatch.audio.enable` to `false`.
2. GwmSettingsHook v1.1.0
   * Settings and vehicle settings previously hidden for non-Chinese cars due to `isOversea()` check are shown
   Opening mode of the settings is configured by the system property `persist.gwmsettingshook.mode`:
      * `basic` (default) - some safe settings, including connections, application settings, closing windows when locking the car, etc.
      * `extended` - open all settings, including partially inoperative ones
      * `china` - use chinese car variant
   Settings controlled by the vehicle configuration are not affected.
   * Driver seat ventilation added to the QuickSettings (left side panel)
   Order of the quick settings tiles is configured by the system property `persist.gwmsettingshook.qs_tiles`: default is `driver_seat_heat,driver_seat_vent,passenger_seat_heat,passenger_seat_vent,nozzleheating,aidriving,elk,dts,wificharging`
   Tile names must be from the specified list, separated by commas, unique, and applied from left to right, top to bottom, omitting tiles not supported by the vehicle configuration.
3. GwmAaHook v1.1.2
   * Fixed periodic Bluetooth reconnection during a call after deactivating the module
Warning: see comment for `stage3.sh --update` in previous version

### System App Mods and Overlays
1. GwmSettingOverlay v1.0.1
   * Improved Russian translation of Settings (abbreviations removed, wording corrected)
2. GwmSettingQuickOverlay v1.0.1
   * Improved Russian translation of QuickSettings (abbreviations removed, wording corrected)
2. GwmVehicleOverlay v1.0.1 (credits to @DeMoN0690)
   * Improved Russian translation of Vehicle (abbreviations removed, wording corrected)

### Other tweaks
* LSPosed Manager shortcut is added to the launcher.
* Introduced a `restore_boot.sh` script for uninstalling Magisk. Warning: before running it, you should perform a full factory reset or at least remove system app mods to avoid issues with APK signature verification.

## Version 0.1.1 Beta (23-04-2026)
Module versioning scheme has been changed to major.minor.patch.
Fixed critical AndroudAuto bugs and increased SystemUI customization flexibility.
The `--update` parameter has been added to the `stage[1-4].sh` installation scripts for upgrading from previous versions.

### Magisk modules
1. ChimeConfig v1.1.1 (co-developed with @DarkAdmin)
   * Levelling music and other sounds volume
   * Traffic camera alerts no longer cause volume spikes
2. GnssConfig v1.0.0 (only the version has been changed)
3. MiscConfig v1.0.1
   * Periodically checks the status of adbd and restarts it automatically
4. WiFi Config v1.0.1
   * Set `ro.boot.wificountrycode=RU` to use the 5 GHz band in Saudi Arabia (required for wireless AndroidAuto)

### LSPosed modules
1. GwmCorePatch v1.0.1 (only the version has been changed)
2. GwmStatusBarHook v1.1.0
   * CardView state is configured by the system property `persist.gwmstatusbarhook.cardview.enable`: 
   `true` - CardView is shown, `false` - isn't created at all (default: `false`)
   * Home button action is configured by the system properties:
      * `persist.gwmstatusbarhook.homebutton.short` - short tap (default: `back`)
      * `persist.gwmstatusbarhook.homebutton.long` - long press (default: `home`)
      * `persist.gwmstatusbarhook.homebutton.double` - double tap (default: `recent`)
   Available actions: `back`, `home`, `recent`, `none`
3. GwmAaHook v1.1.1
   * Connection is initiated only after the screen is turned on, not immediately after the system boots up with the screen off
   Relevant when starting the car remotely and is configured by the system property `persist.gwmaahook.earlyconnect`: `true` - connect immediately after boot, `false` - only after turning on the screen (default: `false`).
   * Fixed the DCSM.apk settings that led to inconsistent state of parameters in the `harman_dcsm_devices` database
Warning: `stage3.sh --update` checks the database status and deletes it if any inconsistencies are detected. If you experience problems connecting AndroidAuto/CarPlay devices after installing the previous v1.0 module, delete the database manually, disable the module, and reboot.
```shell
su -c 'rm /data/user_de/0/com.harman.DCSM/databases/harman_dcsm_devices.db && rm /data/user_de/0/com.harman.DCSM/databases/harman_dcsm_devices.db-journal'
```
Remark: system properties can be set using `setprop` (`adb setprop`) and persist across reboots. Applying a value after changing property requires a reboot or restart of Zygote.

### System App Mods
1. GwmSystemUI
   * Wallpaper no longer resets to default after reboot.

## Version 0.1.0 Beta (12-04-2026)
Initial version with Magisk v30.6. Available boot images:
1. v7.6.1 with loglevel=2, Magisk v30.6 and reboot to ELK button in Android recovery;
2. v11.55 with loglevel=2, Magisk v30.6 and reboot to ELK button in Android recovery.

### Magisk features:
* Full root access via su
* Support for installing modules (similar to a regular Android phone)
* Bootloop protection (modules are automatically disabled after 2 reboots before boot_completed)

### Magisk modules:
1. LSPosed v1.11.0 (credits to JingMatrix)
   * Zygote-level hooks that allow modifying APK and Android framework without smali patching
2. ChimeConfig v1.0
   * All chime sounds (turn signals, parking sensors, etc.) are added to the "User tone vol." slider in GWM settings
3. GnssConfig v1.0
   * Enables GLONASS and Galileo instead of BeiDou (GPS is always enabled by default)
4. MiscConfig v1.6
   * Faster boot by increasing min CPU frequency to 1.8 GHz
   * Switches CPU governor from ondemand to sched for smoother UI after boot_completed
   * Automatically starts ADB after boot_completed
5. WiFi Config v1.2
   * Enables P2P and interworking
6. Houdini 8_z (credits to Intel and Android x86 project)
   *  Allows the use ofof ARM and ARM64 APKs via binary translation
   
### LSPosed modules
1. GwmCorePatch v1.0
   * Adds all AOSP signatures (platform, testkey, shared) to trusted ones, allowing installation of modified packages over stock ones (without tricks with changing the modification time) and enabling system privileges for third-party APKs
   * Enables background services to run for any AOSP-signed apps as with the [persistent attribute](https://developer.android.com/guide/topics/manifest/application-element#persistent)
2. GwmStatusBarHook v1.0
   * Removed GwmCardView (right panel with clock)
   * Adds actions to the SystemUI Home button: short press - Back, long press - Home
3. GwmAaHook v1.0
   * Enables wireless Android Auto using SoftAP (wireless CarPlay is not supported yet)
Remark: P2P is temporarily disabled due to hardware problems with DFS channels in the 5 GHz range. Marvell SD8887/W8887 has only one radio channel and can only be a client and P2P group owner on same frequency, and this doesn't work with DFS, which is often used by AP on phones.

### System App Mods and Overlays
1. GwmSystemUI
   * Introduced Recent Apps activity
   * Adds actions to the SystemUI Home button: double press - open Recent view
   
### Other tweaks
* Enabled activity thumbnails for recent apps
