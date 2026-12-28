# Changelog

All notable changes to Eezy WiFi, written for users.

## [0.6.14] — 2026-12-28

- Current release.
- What's new: a foreign captive portal is now quietly ignored.
- Credential-submitted marker set before the click; double-submit guards added.
- Wider log redaction.
- Resume bind hardening.
- OTP handling fixes.
- Download: [Download Eezy WiFi v0.6.14](https://github.com/threetoedlabs/eezywifi/releases/download/v0.6.14/EezyWiFi-v0.6.14.apk) (Android 8.0+, 340,713 bytes). Checksum file: [EezyWiFi-v0.6.14.apk.sha256](https://github.com/threetoedlabs/eezywifi/releases/download/v0.6.14/EezyWiFi-v0.6.14.apk.sha256), attached to the [v0.6.14 release](https://github.com/threetoedlabs/eezywifi/releases/tag/v0.6.14).
- APK SHA-256: `b11c33faf5999dd4a9d62104320fe66235d155bd1ba552db248dba87c9e48987`
- Signing certificate SHA-256: `9D:2F:8F:0E:26:3E:50:EE:A5:DD:0E:12:84:7C:22:4C:37:01:3E:B0:1A:2C:45:C3:3C:73:F2:C6:80:1D:47:77`
- VirusTotal scan for v0.6.14: [0/66 detections](https://www.virustotal.com/gui/file/b11c33faf5999dd4a9d62104320fe66235d155bd1ba552db248dba87c9e48987).
- Update check: the app checks GitHub at most once a week for a newer release and sends no WiFi credentials or personal data in that check.
- Support: eezywifi@gmail.com. Unofficial app, not affiliated with EE or BT.

## [0.6.10] — 2026-12-24

- Minor fixes and improvements.
- Download: [Download Eezy WiFi v0.6.10](https://github.com/threetoedlabs/eezywifi/releases/download/v0.6.10/EezyWiFi-v0.6.10.apk) (Android 8.0+)
- APK SHA-256: `b23b61522e9073404f4e6174e5003ab2803afa16fc4bb2f26a0705016c08ab1c`
- Signing certificate SHA-256: `9D:2F:8F:0E:26:3E:50:EE:A5:DD:0E:12:84:7C:22:4C:37:01:3E:B0:1A:2C:45:C3:3C:73:F2:C6:80:1D:47:77`
- VirusTotal scan for v0.6.10: [0/66 detections](https://www.virustotal.com/gui/file/b23b61522e9073404f4e6174e5003ab2803afa16fc4bb2f26a0705016c08ab1c).
- Support: eezywifi@gmail.com. Unofficial app, not affiliated with EE or BT.

## [0.6.9] — 2026-12-24

- Minor fixes and improvements.
- Download: [Download Eezy WiFi v0.6.9](https://github.com/threetoedlabs/eezywifi/releases/download/v0.6.9/EezyWiFi-v0.6.9.apk) (Android 8.0+)
- APK SHA-256: `d9331636d95f0bb87f23e634ce402740b96442dc59b532843411fe22645975eb`
- Signing certificate SHA-256: `9D:2F:8F:0E:26:3E:50:EE:A5:DD:0E:12:84:7C:22:4C:37:01:3E:B0:1A:2C:45:C3:3C:73:F2:C6:80:1D:47:77`
- VirusTotal scan for v0.6.9: pending.
- Support: eezywifi@gmail.com. Unofficial app, not affiliated with EE or BT.

## [0.6.8] — 2026-12-19

- In-app update check: the app checks for a new version once a week and shows a plain banner when one is available.
- Simpler first-run setup: one path, one fix at a time.
- Fine-comb fixes: old log cleanup, redaction and a stuck alert.
- Download: [Download Eezy WiFi v0.6.8](https://github.com/threetoedlabs/eezywifi/releases/download/v0.6.8/EezyWiFi-v0.6.8.apk)
- APK SHA-256: `c26adaeda38c56d7b99d383ee8b801975a62831c10532bf3dac5ddb54f24f65a`
- VirusTotal: [0/65 detections](https://www.virustotal.com/gui/file/c26adaeda38c56d7b99d383ee8b801975a62831c10532bf3dac5ddb54f24f65a)

## [0.6.7] — 2026-12-17

- Quieter log: healthy connection probes are summarised hourly, so the shared log covers days.
- Download: [Download Eezy WiFi v0.6.7](https://github.com/threetoedlabs/eezywifi/releases/download/v0.6.7/EezyWiFi-v0.6.7.apk)
- APK SHA-256: `65faf50ffa539cc3704f2ee6d3135ab1a568abaf468a89525915778fdc70fcac`
- VirusTotal: [0/65 detections](https://www.virustotal.com/gui/file/65faf50ffa539cc3704f2ee6d3135ab1a568abaf468a89525915778fdc70fcac)

## [0.6.6] — 2026-12-15

- Fixed “Send log” and “Save log file” after many sends: old log copies are now cleaned up, and new log files use timestamped filenames.
- Download: [Download Eezy WiFi v0.6.6](https://github.com/threetoedlabs/eezywifi/releases/download/v0.6.6/EezyWiFi-v0.6.6.apk)
- APK SHA-256: `3916a785cb67c4592b1cfd9e092a91b7d923428b1542437b11927bbc62e00b0a`
- VirusTotal: [0/65 detections](https://www.virustotal.com/gui/file/3916a785cb67c4592b1cfd9e092a91b7d923428b1542437b11927bbc62e00b0a)

## [0.6.5] — 2026-12-15

- Calmer notifications with clear states: Ready, Connecting and Connected to EE.
- If connecting is taking a while, the notification says “Having trouble connecting — still trying”, and the alert clears automatically on recovery.
- Send log on the watcher is pre-addressed to eezywifi@gmail.com.
- Download: [Download Eezy WiFi v0.6.5](https://github.com/threetoedlabs/eezywifi/releases/download/v0.6.5/EezyWiFi-v0.6.5.apk)
- APK SHA-256: `6971cfd83883d8071ebed9f19d07c6ef173e0d79fe80fbfc906b2dacad2ed369`
- VirusTotal: [0/65 detections](https://www.virustotal.com/gui/file/6971cfd83883d8071ebed9f19d07c6ef173e0d79fe80fbfc906b2dacad2ed369)

## [0.6.4] — 2026-12-14

- Send log now pre-addressed to the support email (eezywifi@gmail.com).
- Details now shows the support email.
- Download: [Download Eezy WiFi v0.6.4](https://github.com/threetoedlabs/eezywifi/releases/download/v0.6.4/EezyWiFi-v0.6.4.apk)
- APK SHA-256: `3a7134e62ea8cd6c4fc7c80430201824585fbfd1e2352432d096d8161b4252ac`

## [0.6.3] — 2026-12-14

- SMS-code support: when EE asks for a code sent by text message, Eezy WiFi now asks you to type the code. Eezy never reads your SMS messages.
- Download: [Download Eezy WiFi v0.6.3](https://github.com/threetoedlabs/eezywifi/releases/download/v0.6.3/EezyWiFi-v0.6.3.apk)
- APK SHA-256: `642a0a9b672838ed33885b3c57270faeefee1e1a85f05eacc50af0803c454796`

## [0.6.2] — 2026-12-14

- First public release: automatic sign-in to EE WiFi hotspots for EE Broadband, BT Broadband and BT Business logins, several saved logins tried in order.
- English, Polish and Lithuanian interface.
- Quiet by design: alerted in plain words only if a sign-in fails while on EE WiFi.
- Download: [Download Eezy WiFi v0.6.2](https://github.com/threetoedlabs/eezywifi/releases/download/v0.6.2/EezyWiFi-v0.6.2.apk)
- APK SHA-256: `e7aead02a4daef6368fec3489c4b994ed89cc8e27217a4ee5d4f1de08df41840`

<!-- Template for each release:
## [1.0.0] — YYYY-MM-DD
- What changed, in plain words.
- APK SHA-256: `…`
-->
