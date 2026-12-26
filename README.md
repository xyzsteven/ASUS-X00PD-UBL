# ASUS X00PD — Bootloader Unlock (UBL)

Notes and tooling for unlocking the bootloader of the **ASUS ZenFone Max M1
(ZB555KL / codename `X00P`, model `ASUS_X00PD`)** so the device can keep
receiving custom kernel and Android (e.g. LineageOS) development after ASUS
ended official support.

> **⚠️ Read this first.** Unlocking a bootloader is permanent-ish, **wipes all
> user data**, voids the warranty, and can brick the device if interrupted.
> Everything here is provided **as-is, with no warranty**. You do it entirely
> at your own risk (DWYOR). Back up everything — including 2FA seeds and chat
> databases — *before* you start.

---

## Device this was done on

| Property | Value |
| --- | --- |
| Marketing name | ASUS ZenFone Max M1 |
| Model | `ASUS_X00PD` (`ZB555KL`) |
| Codename | `X00P` |
| SoC | Qualcomm **MSM8937** (Snapdragon 430) |
| Stock firmware | `WW_X00PD` `15.00.2007.122` (Android 8.0 Oreo) |
| Bootloader | `ZB555KL-20200619` |
| Partition layout | A-only (no A/B slots) |

Device serial / ISN / IMEI are intentionally **not** published here. If you
follow along, read your own with `adb shell getprop ro.isn` and keep them
private.

---

## TL;DR — what actually unlocked this unit

On **this specific device** the bootloader ended up unlocked after a single
fastboot command — **but only because of this unit's history** (see
[Why it worked](#why-it-worked)). This is **not** a general, reproducible
unlock method for a clean X00PD. If your device has never been unlocked
before, this will almost certainly **not** work, and you likely need the
[X00RD offline method](#alternative-the-x00rd-offline-method-untested-here).

### Device history (the important context)

- The device was **unlocked years ago** (official ASUS method, back when the
  unlock server still worked).
- It was later **relocked** — but, as it turned out, only the *main* unlock
  flag was cleared.
- When the owner wanted to unlock again, **ASUS's unlock server was already
  closed** for this model, so the official tool no longer works.

### What we observed

Right after entering fastboot, `fastboot oem device-info` reported:

```
Device unlocked: false
Device critical unlocked: true   <-- the tell-tale sign
```

`Device critical unlocked: true` on an otherwise stock, "locked" device is the
fingerprint of a unit that was unlocked and then only **partially** relocked.

### The command sequence

```bash
# 1. reboot into the bootloader
adb reboot bootloader

# 2. read state (authoritative source = fastboot, not Android props)
fastboot oem device-info          # unlocked: false / critical unlocked: true
fastboot getvar all               # version-bootloader: ZB555KL-20200619, platform: 8937

# 3. this was a no-op here (only touches the MAIN lock flag)
fastboot oem lock                 # -> "Device already : locked!"

# 4. THIS is the one that flipped the device to unlocked (and WIPED data)
fastboot flashing lock_critical   # -> OKAY, then the device rebooted & wiped

# 5. verify
fastboot oem device-info          # -> Device unlocked: true
```

After the wipe + first boot, the unlock **persisted** across reboots:

```
fastboot oem device-info  ->  Device unlocked: true
Android props             ->  ro.boot.flash.locked=0 , ro.boot.verifiedbootstate=orange
```

A custom ROM (Dirty Unicorns, Android 10) then flashed and booted fine,
confirming the bootloader is genuinely open.

> **Heads-up on a quirk:** some custom ROMs *spoof* `ro.boot.flash.locked=1`
> and `verifiedbootstate=green` (for SafetyNet). That does **not** mean the
> bootloader relocked. The ground truth is always `fastboot oem device-info`.

---

## Why it worked

ASUS/Qualcomm bootloaders keep **two independent unlock flags** in the device
info area:

- `is_unlocked` — gates flashing of non-critical partitions (boot, system,
  userdata, …). Shown as `Device unlocked` in `fastboot oem device-info`.
- `is_unlock_critical` — gates flashing of **critical** partitions (aboot,
  modem, tz, …). Shown as `Device critical unlocked`.

**Confirmed fact:** the relock performed years ago only cleared `is_unlocked`
and left `is_unlock_critical = true`. So for years the device was effectively
**half-locked** — the door was never fully shut.

**Most likely mechanism (not 100% certain — ASUS's `aboot` is closed-source):**
on this X00PD bootloader the `fastboot flashing lock_critical` handler behaves
**opposite to its name**. Instead of clearing the critical flag it rewrote the
device-info state to `is_unlocked = true`. Because *any* change to the unlock
state triggers Qualcomm's mandatory security wipe, the user data was erased in
the same step.

Net result: this unit never needed ASUS's (now dead) unlock server **nor** the
X00RD signature-forging tool — the residual critical-unlock from an old unlock,
plus one quirky command, was enough.

> **If you ever want to relock:** be careful. The lock/unlock command semantics
> on this bootloader are inverted/quirky, and relocking with a non-stock system
> installed can hard-brick the device (verified boot will refuse to boot it).

---

## Firmware verification (how to confirm you have the right stock image)

Before patching anything (e.g. a Magisk boot image), confirm your stock
firmware matches your build. The matching full-OTA for this unit was
`UL-ASUS_X00P-WW-15.00.2007.122-user.zip`. Cross-checks that all agreed:

- `META-INF/com/android/metadata` → `post-timestamp` == device `ro.build.date.utc`
- `updater-script` carrier assert `ASUS-ASUS_X00P-WW` == device `ro.product.carrier`
- **Kernel string inside `boot.img` == device `uname -a`**
  (`3.18.71-perf-g5728bb9 … Fri Jun 19 10:17:53 CST 2020`) — the strongest proof
- `boot.img` SHA-256 (this build): `099818b84b20aa18929693d94fc7a69d68dda74aaee04a4357c516d57d8347b3`

### Getting the stock firmware

The matching full-OTA is **not** stored in this Git repo (it is proprietary
ASUS property and far exceeds GitHub's file-size limit). A copy has been
archived by the device owner at the Internet Archive:

- **Download:** <https://archive.org/download/x00p-archive/firmwares/stock-rom/UL-ASUS_X00P-WW-15.00.2007.122-user.zip>
- Size: `2204291809` bytes (~2.05 GiB)
- **SHA-256 (full ZIP):** `0c1e7377d13bbf6681468cf77d4814f5df8eadbeed3a92310a2c57304eeb1a12`

After downloading, verify before use:

```bash
sha256sum UL-ASUS_X00P-WW-15.00.2007.122-user.zip
# expect: 0c1e7377d13bbf6681468cf77d4814f5df8eadbeed3a92310a2c57304eeb1a12
```

> Only use firmware that matches **your** device's exact build. This image is
> for `WW_X00PD 15.00.2007.122`; flashing a mismatched build can bootloop or
> brick the device.

---

## Alternative: the X00RD offline method (UNTESTED here)

If your X00PD is **fully locked** (both flags `false`), the method above does
nothing for you, and ASUS's server is gone. In that case the community
**X00RD / ZA550KL offline-unlock** approach is the known path. Its full source
is vendored in [`third_party/ASUS_X00RD_ubl_tool/`](third_party/ASUS_X00RD_ubl_tool)
and summarized — with all caveats — in
[`docs/x00rd-offline-method-untested.md`](docs/x00rd-offline-method-untested.md).

> **Status on X00PD: UNTESTED.** It was **not** needed on this unit, so it was
> never run to completion here. It is documented and included for reference and
> as a fallback. Treat it as experimental on X00PD.

Full credit for that tool goes to **[@ekosetiawan55](https://github.com/ekosetiawan55)**
— see [CREDITS.md](CREDITS.md).

---

## What is *not* in this repo

- **ASUS stock firmware** (`UL-ASUS_X00P-*.zip`) — it is proprietary ASUS
  property and too large for GitHub, so it is not committed here. The owner's
  archived copy and its SHA-256 are linked in
  [Getting the stock firmware](#getting-the-stock-firmware); use the build that
  exactly matches your device.
- **Your device identifiers** (serial, ISN, IMEI) — keep them private.

---

## Repository layout

```
.
├── README.md                              # this file
├── CREDITS.md                             # attribution & licensing
├── LICENSE                                # MIT, for the docs in this repo
├── docs/
│   └── x00rd-offline-method-untested.md   # the X00RD method, summarized (untested on X00PD)
└── third_party/
    └── ASUS_X00RD_ubl_tool/               # verbatim vendored upstream (MIT) + its APK
```

---

## Disclaimer

This repository is documentation of what one owner did to **their own device**
for development purposes. It is not affiliated with or endorsed by ASUS. No
warranty of any kind. You are solely responsible for anything you do to your
hardware.
