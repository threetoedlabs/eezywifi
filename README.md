# Eezy WiFi

**Auto-login for EE WiFi hotspots** — by Three-Toed Labs.

[English](https://threetoedlabs.github.io/eezywifi/) ·
[Polski](https://threetoedlabs.github.io/eezywifi/pl/) ·
[Lietuvių](https://threetoedlabs.github.io/eezywifi/lt/)

Join EE WiFi and get online without typing your login into the hotspot
sign-in page every time. Eezy WiFi waits quietly in the background.
When your phone joins an EE WiFi hotspot, it waits a few seconds in
case the hotspot lets you straight through. Only if the hotspot asks
you to sign in does the app sign in for you, using the login you saved
in the app.

Works with EE Broadband, BT Broadband and BT Business logins. You can
save more than one login; the app tries them in the order you saved
them. Voucher logins are not supported. You need your own account
that is entitled to use EE WiFi hotspots — this app does not provide
WiFi access by itself.

## Download

[Download Eezy WiFi v0.6.4](https://github.com/threetoedlabs/eezywifi/releases/download/v0.6.4/EezyWiFi-v0.6.4.apk) (direct APK),
then follow the [install guide](install.html). Updates install
over the top — every release is signed with the same key.  

Obtainium can watch GitHub releases for updates.

Signing certificate SHA-256:

```
9D:2F:8F:0E:26:3E:50:EE:A5:DD:0E:12:84:7C:22:4C:37:01:3E:B0:1A:2C:45:C3:3C:73:F2:C6:80:1D:47:77
```

Each release also lists the APK's SHA-256 checksum. Android's Play
Protect scan is a malware check, not a guarantee — the checksum and
certificate above are how you verify you have the real build.

VirusTotal scan (0/63, no vendor flagged it): https://www.virustotal.com/gui/file/3a7134e62ea8cd6c4fc7c80430201824585fbfd1e2352432d096d8161b4252ac

## Privacy in one paragraph

Your login stays on your phone, encrypted with a key held in the
Android Keystore. It is sent only to the EE/BT hotspot sign-in pages,
over HTTPS, when a sign-in is needed — the same pages you would type
it into yourself. No accounts with the developer, no ads, no
analytics, no crash reporting, no tracking, nothing uploaded
automatically. Full details: [privacy policy](privacy.html).

## Help

- [Install guide](install.html) · [FAQ](faq.html) · [Changelog](CHANGELOG.md)
- Support: **eezywifi@gmail.com**
- Bug reports: [GitHub Issues](https://github.com/threetoedlabs/eezywifi/issues)
  — please attach the app's redacted log (Details → Send log).
  **Never post your password or login details.**

## Unofficial

Eezy WiFi is an unofficial app, not affiliated with or endorsed by
EE or BT. EE and BT are trademarks of their owners.
