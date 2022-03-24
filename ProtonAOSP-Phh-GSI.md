
GSI will be updated whenever Phh releases an update.
OTA isnt implemented for now.

[Screenshots](https://protonaosp.org/screenshots) <br>
[Changelog/Download](https://builds.haridhayal.workers.dev/ProtonAOSP/) (Refresh the page if it says unavailable) <br>
[Telegram Group](https://t.me/+HaJyLljCORQwODM9)

#### Changelog

**06/03/2022** <br>
- Initial Build based on Proton AOSP v12.2.3 <br>

**06/03/2022(2nd release)** <br>
- Removed phhsu from all builds <br>
- Added vndklite variants <br>

**15/03/2022** <br>
- Securized all builds by default.
- Fixed [Sandboxed Playservices](https://protonaosp.org/gapps#compatibility-layer) (vanilla only)
- Dropped support for a64 builds.
- md5sums are available as well.

**24/03/2022** <br>
- ProtonAOSP v12.3.0 based on Android 12L/12.1
- Device name and model will be taken from vendor.
- Synced Changes from phh [v410](https://github.com/phhusson/treble_experimentations/releases/tag/v410) and [v411](https://github.com/phhusson/treble_experimentations/releases/tag/v411).
- Reduced size of non-vndklite variants.

#### Variants
**arm64_bgN** - ARM 64-bit, With GAPPS & Secure (no phhsu) <br>
**arm64_bvN** - ARM 64-bit, With Vanilla (no GAPPS) & Secure (no phhsu) <br>
**vndklite-arm64_bgN** - ARM 64-bit, vndklite (R/W System) With GAPPS & Secure (no phhsu) <br>
**vndklite-arm64_bvN** - ARM 64-bit, vndklite (R/W System) With Vanilla (no GAPPS) & Secure (no phhsu) <br>


#### Reporting Bugs
Before you report any bug,
1) Flash [AOSP GSI from phhusson](https://github.com/phhusson/treble_experimentations/releases) and check if the bug is present on that.
2) If the issue is **NOT** present on AOSP GSI then report it [here](https://github.com/haridhayal11/treble_proton_aosp/issues) or on [Telegram](https://t.me/+HaJyLljCORQwODM9)

#### Credits
[phhusson](https://github.com/phhusson) - All the patches/fixes and making it stable like this <br>
[kdrag0n](https://github.com/kdrag0n) - ProtonAOSP ROM
