# NULL — a personal Rethink fork

An independently themed fork of Rethink DNS + Firewall + VPN (upstream: https://github.com/celzero/rethink-app).

## Changes

- NULL AMOLED and Paper monochrome themes for system-following dark and light modes.
- Original NULL Matrix display font, adaptive launcher glyph, circular VPN control, compact outline cards and red blocked-activity highlights.
- Real Rethink 24-hour activity wall, DNS status, firewall, settings, app controls and network engine remain connected to the original data and services.
- Android application ID: com.celzero.bravedns.nullapp. The source namespace stays unchanged. Only one Android VPN may be active at a time.

## Privacy-minimized variant

The phone and TV accessibility service and its associated background-only firewall rule have been removed. Existing backups cannot enable that rule. DNS filtering, VPN, normal per-app firewall rules and the custom interface remain. Android VPN consent is still required. The CI checks the merged APK manifest for accessibility, SMS and notification-listener permissions/services; this does not guarantee Google Play Protect approval.

## Test build

The `NULL Android test build` GitHub Actions workflow builds the de-Googled F-Droid full debug variant, checks APK signing and uploads the ARM64 APK. That build is intended for installation and validation on the Nothing Phone (3a), not a production release. Future update signatures need a persistent release signing key kept privately; debug builds across separate runners may require uninstall/reinstall.

This is not affiliated with Nothing or the official Rethink product. Rethink's Apache 2.0 license and existing copyright notices remain in place.
