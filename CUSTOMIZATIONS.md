# Personal shortcut catalogue

The personal branch uses the upstream **all-keyboards community edition** as its baseline. `main` remains an upstream mirror.

| ID | Action / scope | Upstream default | Personal preference | Implementation | Verification |
|---|---|---|---|---|---|
| P001 | Keyboard scope | All keyboards (community edition) | Windows shortcuts on all keyboards when the Windows profile is selected; native macOS shortcuts when the Mac profile is selected | Karabiner profile switching; no device enrollment | Pending local verification |
| P002 | Mac Native: word deletion | Option+Backspace | Command+Backspace (Option+Backspace retained) | [Native rule](personal/mac-native.json) | Pending local testing |
| P003 | Mac Native: line deletion | Command+Backspace | Control+Backspace deletes to beginning of line | [Native rule](personal/mac-native.json) | Pending local testing |

This supersedes the device-specific decision of 2026-12-12. Native profile overrides are maintained separately from the Windows rule.

## Installation and workflow

Create two Karabiner profiles, `Windows` and `Mac Native`. Keep the native profile free of Windows rules and modifier swaps; enable only the personal native overrides. In the Windows profile enable only the universal community rule, not the device-scoped installer. Switch profiles from Karabiner's menu bar. Keep AltTab disabled to avoid overlapping window switchers.

The baseline importable JSON is [the upstream community rule](https://github.com/pqrs-org/KE-complex_modifications/blob/main/public/json/windows_keyboard_for_mac.json). Before the first Windows shortcut change, vendor a pinned copy of that JSON in this fork, preserving attribution, and use the fork-owned copy for subsequent changes. Do not use the device-scoped profile template as an importable rule. Do not commit local device identifiers or private configuration backups.

Record each requested shortcut's native binding, upstream binding, personal binding, rationale, implementation and test status here. Commit implementation and documentation together. Test the Windows profile on both keyboards and confirm native shortcuts in the Mac Native profile.
