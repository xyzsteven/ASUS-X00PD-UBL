# X00RD / ZA550KL offline bootloader-unlock method (UNTESTED on X00PD)

> **Status:** This is a summary of the community offline-unlock method built for
> the ASUS ZenFone Live L1/L2 (**ZA550KL**, codenames in the `X00RD` family),
> which also covers the MSM8937 variant. It was **not required** to unlock the
> X00PD documented in this repo, so it was **never run to completion here**.
> On X00PD it is therefore **UNTESTED / experimental**. The X00PD is also
> MSM8937, so the verifier is *expected* to behave the same — but that is an
> expectation, not a verified result.
>
> Full source lives in [`../third_party/ASUS_X00RD_ubl_tool/`](../third_party/ASUS_X00RD_ubl_tool).
> Original project and all credit: **[@ekosetiawan55](https://github.com/ekosetiawan55)** —
> <https://github.com/ekosetiawan55/ASUS_X00RD_ubl_tool>.

---

## Why this method exists

ASUS's online unlock tool for these models depends on an ASUS server that is
now **closed**, so the official route fails (typically with a network error).
This method removes that dependency by generating the unlock signature
**offline**.

## How it works (high level)

The device firmware's own `libunlock.so` verifies an unlock signature against
the device **ISN** (`ro.isn`). Static analysis of that library (for both the
MSM8917 and MSM8937 variants, which are reported byte-identical) shows:

- a 2048-bit RSA public modulus `n` with a tiny public exponent **`e = 3`**;
- `verify_raw()` does the raw public operation `sig^e mod n`, then an
  OpenSSL `RSA_padding_check_PKCS1_type_1` check (`00 01 FF…FF 00 || message`,
  at least 8 `FF` bytes);
- `writeNativeSign()` compares only the **first 14 bytes** of the recovered
  message against the device ISN.

Because `e = 3` and only a 14-byte prefix is checked, a valid signature block
can be constructed **offline**: pick the signature integer `s` as the ceiling
cube root of the integer whose 256-byte big-endian form starts with
`00 01 FF*8 00 || ISN[0:14]`. Since `s^3 < n`, the modular reduction is the
identity and the recovered block is exactly `s^3`.

See [`crypto.py`](../third_party/ASUS_X00RD_ubl_tool/offline-unlock/crypto.py)
for the reference implementation.

## The practical chain (from the upstream guide)

The signature alone is not enough: on a **stock, unrooted** device Android/
SELinux refuses to let any app or `adb shell` write `sys.unlocked`. The
upstream guide therefore breaks the chicken-and-egg with a **temporary root**:

1. **Get temporary root (no permanent UBL yet):**
   ```bash
   fastboot oem enable_unlock_once
   fastboot flash boot <magisk-patched stock boot.img>
   fastboot reboot
   ```
   This flashes a Magisk-patched copy of the device's **own matching** stock
   `boot.img` (patched on-device with the Magisk app), giving root without a
   real bootloader unlock.

2. **Install the offline-unlock APK** and, in the app:
   read ISN → *Generate Signature (offline)* → *Local Verification* →
   *Apply via `libunlock.so`*.

3. **Finish from a rooted context (via Termux on the device):**
   ```bash
   su -c setprop sys.unlocked 1
   getprop sys.unlocked        # must read 1
   reboot reboot-oem8
   ```

4. **Verify (the only success criterion):**
   ```bash
   fastboot oem device-info    # must show: Device unlocked: true
   ```

The host CLI equivalent for generating/self-checking a signature:

```bash
cd third_party/ASUS_X00RD_ubl_tool/offline-unlock
python3 gen_signature.py --isn <YOUR_ISN> --variant msm8937 --verify --out signature.bin
python3 test_crypto.py
```

## Hard requirements & caveats

- Requires the device's **exact** stock `boot.img` for the Magisk patch —
  wrong variant/build = bootloop. For `WW_X00PD 15.00.2007.122`, extract it
  from the archived firmware linked in the main README
  ([Getting the stock firmware](../README.md#getting-the-stock-firmware)).
- Requires `fastboot oem enable_unlock_once` to be honored by your bootloader.
- Requires a working root method for the final `setprop` step (the app itself
  does **not** root the device and does **not** use `su`).
- A successful unlock **wipes all user data**.
- MSM8917 and MSM8937 artifacts must never be mixed.
- **UNTESTED on X00PD** — see the status note at the top.

## Attribution & license

The vendored tool is licensed **MIT** (see
[`../third_party/ASUS_X00RD_ubl_tool/LICENSE`](../third_party/ASUS_X00RD_ubl_tool/LICENSE)).
It does **not** contain ASUS firmware, the official app, or the proprietary
`libunlock.so`. All credit to the original author
**[@ekosetiawan55](https://github.com/ekosetiawan55)**.
