# Day Ledger iOS port

Day Ledger is an unofficial modified version of [Daily You](https://github.com/Demizo/Daily_You) by Demizo. It is not an official Daily You app.

- Upstream source: Daily You v3.11.1 (`bc78d147a04de37fbec697b98e4287cfa238d910`)
- Modified app name: Day Ledger
- Bundle identifier: `com.hw.dayledger.ios`
- License: GPL-3.0-only with the upstream additional terms retained in `ADDITIONAL_TERMS.md`
- Build target: unsigned iOS IPA for the user's own self-signing

The iOS port fixes the mobile SQLite factory, adds an iOS Podfile and required privacy descriptions, enables Face ID capability detection, prevents an Android-notification null access on iOS, and supplies an independent icon and identity.

Known limitations in this first iOS port:

- iOS reminder scheduling and automatic backup jobs are not yet implemented.
- The Android share-receiver feature has no iOS Share Extension.
- The final IPA must be self-signed with the user's own Apple ID/certificate before installation.
