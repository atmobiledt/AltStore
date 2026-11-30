# Custom AltStore Classic fork

This fork builds the Classic AltStore code path (not AltStore Marketplace/PAL).

- App Bundle ID: `io.github.atmobiledt.AltStore`
- Widget Bundle ID: `io.github.atmobiledt.AltStore.AltWidget`
- Shared App Group with ATFileManager: `group.com.atmobiledt.ATFileManager`
- Signing Team: choose the developer team that owns the App Group and both App IDs in Xcode. The project does not hardcode the upstream AltStore Team ID.
- Certificate export: Settings → Techy Things → Export Signing Certificate. AltStore encrypts the P12 with a one-time random passphrase and writes a handoff into the shared App Group. ATFileManager detects it when foregrounded and requires explicit confirmation before storing it in its own Keychain.

## Signing setup

Register `group.com.atmobiledt.ATFileManager` in the Apple Developer account used to sign both apps. Enable this App Group for the custom AltStore App ID and `com.atmobiledt.ATFileManager` App ID, and include it in both provisioning profiles. The App Group must be the exact same identifier and both apps must use the same Team ID. If this cannot be provisioned, use the manual P12 Share Sheet fallback; automatic App Group handoff will not work.

The fork's app identifier is intentionally different from official AltStore so both can coexist. It does not modify or replace the official AltStore repository.
