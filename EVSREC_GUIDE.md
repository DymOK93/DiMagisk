# EvsRec: a dashcam for the Harman GWMv2 head unit

## What it does

EvsRec records your car's surround-view cameras to a USB drive: front, rear, left and right. If your
car has a rear camera only, it records that one.

- **Where it works:** Harman GWMv2 head units with firmware 7.6.1 or 11.55. On any other firmware
  EvsRec does not install.
- **How you get it:** EvsRec is part of DiMagisk from version 0.7.0. The DiMagisk installer installs
  it as a Magisk module, along with its other modules. After the head unit restarts, the app is
  there.
- **The 360 view and the reversing camera work as usual** while it records.
- **It starts and stops by itself:** recording starts soon after the head unit has started and, by
  default, stops when the head unit goes to standby. You don't need to open the app.
- **Files:** each camera has its own file, and by default a new one starts every 3 minutes. They are
  in the folder `evsrec` on the drive.
- **Loop recording:** when the drive is full, the oldest EvsRec recordings are deleted. Your other
  files are never touched.

### Turn it on

**Recording is off after the installation.** Plug in a USB drive (exFAT or FAT32), then:

1. Open the app and tap `Settings`: it is at the top of the screen or in the ⋮ menu.
2. Turn on `Recording`, tap `Apply`, and `Apply` again in the question `Apply the new settings?`.
3. Wait for `Settings applied`. The main screen then says `Recording`, and the `Cameras` card lists
   your cameras.

From then on it records on every trip.

### The app

- **Where to find it:** the EvsRec line in the notification shade, or the `evsrec` icon among the
  apps.
- **The main screen** says whether it records. Its cards are `Drive`, `Cameras` and `Recording`;
  `Position` and `Problems` appear when there is something to show.
- **To pause:** `Pause for 15 min`, `Pause for 1 h`, or `Pause` until you tap `Resume`. A restart of
  the head unit ends any pause.

### Taking the drive out

Tap `Eject` in the `Drive` card, confirm, and wait for `The drive is ejected; you can take it out`.
If you pull the drive out while it records, the last recording may be damaged. Check the drive on a
computer before you use it again: in Windows, open the drive's Properties > Tools > Check.

If another app has a file or folder on the drive open, this can take up to about 20 seconds, and the
head unit closes that app.

### Watching the recordings

- **The head unit's own video app does not list them.** This is on purpose: otherwise the head unit
  would read through every new recording each time it starts or the drive is plugged in.
- **On the head unit, use VLC:** Browse > OTG Device > the folder `evsrec`. The first time, VLC asks
  for access to the drive: allow it.
- **Speed, gear and time** are in the subtitles. In VLC: Subtitles > Track 1 - (English).
- **On a computer or a phone,** most players open the recordings. Not all of them show the
  subtitles; VLC does, once you turn them on.

### Privacy

- **Your position is not recorded** unless you turn on `Position in the subtitles`. With it on,
  anyone who gets a recording sees where it was made.
- **Recordings show other people's faces and number plates, and where you have been.** Think before
  you share one.

### If something goes wrong

Collect the diagnostics **before you restart the head unit**, and soon: a restart erases the log.

1. In the app: `Diagnostics` (at the top or in the ⋮ menu), then `Collect`. It takes up to a minute.
2. The archive is saved on the drive, in the folder `diag` inside the recording folder. `Share`
   sends it from the head unit.
3. Send it to the developer, **in a private message only**, never to a group chat. Say what happened
   and at what time.

If the app does not open, run this in a terminal on the head unit; the archive goes to the same
folder: `su -c evsrecctl diagnostics collect --out /data/local/tmp --to-volume`

## Settings

Changes take effect only after `Apply`.

| Setting | Options | Default |
|---|---|---|
| `Recording` | on, off | off |
| `Quality` | `Minimum`, `Low`, `Medium`, `High`, `Maximum`, `Extreme` | `Medium` |
| `Segment length` | 1, 2, 3, 5 or 10 min | 3 min |
| `File format` | `MP4`, `MKV (Matroska)` | `MP4` |
| `Stop recording` | `When the ignition is switched off`, `When the head unit goes to standby`, `When the head unit shuts down` | `When the head unit goes to standby` |
| `Rear camera`, `Right camera`, `Front camera`, `Left camera` | on, off | all on |
| `Subtitles: speed, gear, time` | on, off | on |
| `Position in the subtitles` | on, off; needs the subtitles | off |
| `Drive` | `Any drive`, or one of the drives plugged in | `Any drive` |
| `Folder` | a name of your own | `evsrec` |
| `Loop recording` | on, off | on |
| `Space limit` | 1 GB to 100 TB, `No limit` | `No limit` |

- **`Segment length`** decides how long each file is. It does not change what a power cut costs:
  that is normally the last few seconds.
- **`File format`:** if you don't know why you would want MKV, keep `MP4`. MP4 opens almost
  everywhere, phones included. MKV is only for when you want the subtitles to show without turning
  them on: more players do that with MKV. But the iPhone's own player and QuickTime don't open MKV
  at all. After a power cut both formats behave the same: the last file plays, but some players
  can't skip through it.
- **`Stop recording`:** the three moments come in this order.
  - The ignition goes off.
  - Standby: the head unit sleeps with its screen off. It comes when you open the driver's door, or
    about 20 minutes after the ignition goes off; in some cars, as soon as the engine is off.
  - The head unit shuts down, a few minutes after standby.
- **Cameras:** the app shows all four switches in every car. One your car doesn't have says
  `Not found by the last check`; you can ignore it.
- **Subtitles:** one line a second with the date, time, speed and gear, for example
  `27.11.2026 14:23:05  57 km/h  D`. The position is a second line. The speed is usually 3 to 4 km/h
  below the speedometer. The picture itself has no text on it.
- **`Drive`:** `Any drive` means the first usable drive plugged in; EvsRec keeps to it while it
  stays in. If you choose one drive, EvsRec records on no other and says
  `Not recording: another drive is chosen`. The app lists drives by their ID. Formatting changes the
  ID, so choose the drive again afterwards.
- **`Folder`:** up to 64 characters: English letters, digits, `.`, `_` and `-`, no spaces. The
  recordings in the old folder stay there, and EvsRec no longer deletes them.
- **`Space limit`** is the most your recordings may take; the rest of the drive is yours.
- **`Loop recording`:** when it is off, nothing is deleted, and recording stops when the drive is
  full or the `Space limit` is reached.
- **To start over:** `Reset all settings`, in the ⋮ menu of the settings screen. It also turns
  recording off.

## Choosing a drive

EvsRec writes for hours on every trip and keeps overwriting old recordings. That is hard on flash
memory, and so are the heat and frost in a car.

### What to buy

1. **An SSD in a USB enclosure or on a USB adapter** is the best choice: it lasts longest and is
   usually fast enough for any quality. Use a short, good cable. If the SSD drops out, try another
   cable first.
2. **A High Endurance microSD card, class V30,** in a good card reader. These are made for dashcams.
3. **An ordinary V30 microSD card** works too, but wears out sooner.
4. **A V10 microSD card** is made for 10 MB/s: enough for `Medium`, with nothing to spare for
   `High`.
5. **A USB flash drive** is a gamble. Many are fast only at first, then slow down or hang. Start
   with `Low` or `Medium`, and test it.

### Speed and space

| Quality | Bitrate, at most | Write speed for full quality | The drive must write at least | An hour takes at most |
|---|---|---|---|---|
| `Minimum` | 30 Mbit/s | 3.8 MB/s | 1.1 MB/s | 14 GB |
| `Low` | 38 Mbit/s | 4.8 MB/s | 1.4 MB/s | 17 GB |
| `Medium` | 52 Mbit/s | 6.5 MB/s | 2.0 MB/s | 23 GB |
| `High` | 76 Mbit/s | 9.5 MB/s | 2.9 MB/s | 34 GB |
| `Maximum` | 108 Mbit/s | 13.5 MB/s | 4.1 MB/s | 49 GB |
| `Extreme` | 170 Mbit/s | 21.3 MB/s | 6.4 MB/s | 77 GB |

- **A slow drive:** EvsRec lowers the picture quality to what the drive can write, but only down to
  the column "The drive must write at least". If the drive is slower than that, frames can be lost
  in busy scenes. A drive that hangs can lose frames at any quality.
- **Look at the sustained write speed.** The number on the package is usually the read speed. For a
  drive with no V class, look for twice the full-quality speed.
- **The head unit's USB port** writes about 22 MB/s at most, however fast the drive is. `Extreme` is
  just within that.
- **Real recordings are usually smaller,** above all at night. On our trips `Medium` took about 9
  GB an hour (one car with four cameras, in winter, by day); `Extreme` took 19 GB on a wet day and
  35 GB on a sunny one in the city (with an earlier version).
- **How much fits:** at `Medium`, a 128 GB drive holds at least 5 hours, usually more than twice
  that. EvsRec always keeps some space free: 3 GB at `Medium`, almost 10 GB at `Extreme`.

### Format

Format the drive on a computer. This erases everything on it.

- **exFAT** is the best choice. On a Mac, choose the scheme Master Boot Record.
- **FAT32** works, but EvsRec keeps at most 10,000 files on it. With four cameras and 3-minute files
  that is about 125 hours, so only a very large drive or shorter files reach this limit.
- **NTFS** is not supported: nothing is recorded.

### Good to know

- **Use the drive for recordings only.** The head unit scans it for media at every start and
  every time the drive is plugged in. A large music or video collection makes that longer and slows
  the drive down while EvsRec records.
- **Keep your own files out of the recording folder.** The empty file `.nomedia` in it keeps the
  recordings out of the head unit's media library, so leave it there. EvsRec does not create it if
  the folder holds files or folders of yours.
- **Check a new drive on a computer first.** In CrystalDiskMark (Windows), set the test size to 16
  GiB or more and compare the write speed in the SEQ1M Q1T1 row with the table above. With a small
  test size it measures only the drive's fast cache, and even with a large one an SSD can look
  faster than it will be over a long recording. H2testw is the one to trust: it fills the whole
  drive without a break, which takes longer, but shows the speed over all of it and also catches
  fake capacity, common in cheap cards and flash drives. Both need free space: CrystalDiskMark as
  much as its test size, H2testw all of it.
- **Then test it in the car:** drive for half an hour or more in daylight at the quality you want,
  then open the app before you switch off. The drive keeps up if the `Drive` card says neither
  `Quality lowered by the drive (last 10 min)` nor
  `The drive is too slow for this quality: choose a lower level`. After changing drives, wait 15
  minutes: until then these lines can still be about the old one.

### Drives we have tried

One of each, so this is no guarantee.

| Drive | Quality | Result |
|---|---|---|
| UMIS AM610 NVMe SSD in a USB enclosure (JMicron JMS583) | `Extreme` | no problems |
| Samsung 970 EVO 500 GB NVMe SSD in a USB enclosure (Realtek RTL9210) | `Extreme` | dropped out with the old cable; no problems so far with a new one |
| Goldenfir 128 GB SATA SSD on a USB adapter | `Extreme` | writes about 9 to 10 MB/s: no frames lost to the drive; quality was lowered briefly once |
| Kingston Canvas Select Plus 128 GB microSD in a card reader | `Medium` | no frames lost |
| SanDisk Ultra 64 GB flash drive | `Medium` | no problems so far |
| Kingston DataTraveler 3.0 128 GB flash drive | `Minimum` to `Maximum` | not recommended: about 2.6 MB/s, hangs, lost frames at `High` and `Maximum` |
