# UnlockTime

Schedule phone tasks on a Galaxy S24+. A routine can unlock the phone locally, open apps in order, or tap a fixed position repeatedly.

[Download APK](https://github.com/chessyuan/UnlockTime/releases/latest) · [简体中文](README.md)

The **Samsung Galaxy S24+ (SM-S9260)** was tested on Android 16 with a pattern lock. Other models have yet to be verified. The v0.6.4 release contains the build17 debug APK. [Test report](docs/UNIFIED_TEST_REPORT.md)

## Get started

1. Install the APK, enable the UnlockTime accessibility service, and allow exact alarms and task notifications. Install over an earlier release if the signatures match.
2. To use automatic unlocking, configure the matching screen-lock credential on the phone. Unlock manually once after a reboot.
3. Create a routine and choose its time and actions. Connect a model provider for AI-driven tasks.

Phone tasks run one at a time. A queued task is skipped if it starts more than 10 minutes late. A routine can open up to five apps in sequence. One repeat-tap action supports up to 60 taps.

Lock credentials stay encrypted on the device. AI tasks send ordinary screen content and task context to the selected model provider. [Security and privacy](docs/UNIFIED_SECURITY.md)

AI phone operation comes from joungminsung's OpenPhoneUse. Local waking and authentication come from LocalWake. [Upstream](https://github.com/joungminsung/OpenPhoneUse) · [Changes](CHANGELOG.md) · [MIT license](LICENSE) · [Third-party credits](THIRD_PARTY_NOTICES.md)
