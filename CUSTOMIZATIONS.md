# Personal shortcut catalogue

The personal branch uses the upstream **all-keyboards community edition** as its baseline. `main` remains an upstream mirror.

| ID | Action / scope | Upstream default | Personal preference | Implementation | Verification |
|---|---|---|---|---|---|
| P001 | Keyboard scope | All keyboards (community edition) | Windows shortcuts on all keyboards when the Windows profile is selected; native macOS shortcuts with personal overrides when the Mac profile is selected | Karabiner profile switching; no device enrollment | Pending local verification |
| P002 | Mac Native: word deletion | Option+Backspace | Command+Backspace (Option+Backspace retained) | [Native rule](personal/mac-native.json) | Pending local testing |
| P003 | Mac Native: line deletion | Command+Backspace | Control+Backspace deletes to beginning of line | [Native rule](personal/mac-native.json) | Pending local testing |
| P004 | Mac Native: Move by word | Option+Left/Right | Command+Left/Right | [Native rule](personal/mac-native.json) | Pending local testing |
| P005 | Mac Native: Select by word | Option+Shift+Left/Right | Command+Shift+Left/Right | [Native rule](personal/mac-native.json) | Pending local testing |
| P006 | Mac Native: Move to line boundary | Command+Left/Right | Control+Left/Right | [Native rule](personal/mac-native.json) | Pending local testing |
| P007 | Mac Native: Select to line boundary | Command+Shift+Left/Right | Control+Shift+Left/Right | [Native rule](personal/mac-native.json) | Pending local testing |
| P008 | Mac Native: Delete next word | Option+Fn+Backspace | Command+Fn+Backspace (also Command+forward Delete) | [Native rule](personal/mac-native.json) | Pending local testing |
| P009 | Mac Native: Redo | Command+Shift+Z | Command+Y (text focus only) | [Native rule](personal/mac-native.json) | Pending local testing |
| P010 | Mac Native: Open or focus Finder | App-dependent; Finder uses Command+E to eject | Command+E (except protected apps) | [Native rule](personal/mac-native.json) | Pending local testing |

This supersedes the device-specific decision of 2026-12-12. Native profile overrides are maintained separately from the Windows rule.

## Mac Native scope and behavior

Command is the word-level modifier, Control is the line-level modifier, and Shift extends selection. P002–P009 apply only to accessibility-reported text roles (`AXText*`) with a known focus. Karabiner-Elements 16+ and accessibility permissions are required. Finder, known standalone terminals, remote desktop/VM clients, VS Code/Insiders, Cursor, JetBrains IDEs and Xcode are excluded wholesale to protect file actions and integrated terminals. Other apps with missing or non-text accessibility roles pass through natively. The old deletion mappings P002–P003 are now focus-gated too so Command+Backspace still moves Finder items to Trash. Ctrl+Left/Right keeps its Spaces behavior outside the eligible text context; in eligible text it deliberately takes precedence. Command+Y only sends Command+Shift+Z in eligible text contexts; native app-specific Command+Y actions are preserved elsewhere. Actual redo depends on app support. Option word navigation/deletion and standard Command+Shift+Z remain available. The forward-delete rule supports both raw Fn+Backspace and a forward Delete event. Test in TextEdit and a browser input, then in Finder, Terminal, VS Code and on an empty desktop. If an editor lacks accessible text focus, inspect EventViewer > Variables before adding an app-specific rule.

P010 is an application-launch shortcut, not text-focus-gated. Command+E opens or focuses Finder using the upstream Win+E application-launch mechanism, outside the same protected app list. Finder (including the desktop when Finder is frontmost) retains Command+E eject; known terminal, remote/VM and IDE shortcuts remain native. In other applications Command+E is deliberately repurposed, even inside text fields. It focuses an existing Finder window rather than guaranteeing a new one. Test from Safari or TextEdit, and confirm Finder's own Command+E is unchanged.

## Install Mac Native overrides

Select the `Mac Native` profile. Download [the personal rule JSON](https://raw.githubusercontent.com/CoalMiner122113/windows-keyboard-for-mac/personal/personal/mac-native.json) to `~/.config/karabiner/assets/complex_modifications/mac-native.json` (or import using Karabiner’s `karabiner://karabiner/assets/complex_modifications/import?url=https://raw.githubusercontent.com/CoalMiner122113/windows-keyboard-for-mac/personal/personal/mac-native.json` URL). Remove only the previous personal Mac Native deletion rule from enabled Complex Modifications, then add the new `Personal Mac Native - text editing and navigation` rule using Add predefined rule. Updating a downloaded asset does not update a previously enabled rule; remove and re-add it after future updates. Do not enable this rule in the Windows profile.

## Installation and workflow

Create two Karabiner profiles, `Windows` and `Mac Native`. Keep the native profile free of Windows rules and modifier swaps; enable only the personal native overrides. In the Windows profile enable only the universal community rule, not the device-scoped installer. Switch profiles from Karabiner's menu bar. Keep AltTab disabled to avoid overlapping window switchers.

The baseline importable JSON is [the upstream community rule](https://github.com/pqrs-org/KE-complex_modifications/blob/main/public/json/windows_keyboard_for_mac.json). Before the first Windows shortcut change, vendor a pinned copy of that JSON in this fork, preserving attribution, and use the fork-owned copy for subsequent changes. Do not use the device-scoped profile template as an importable rule. Do not commit local device identifiers or private configuration backups.

Record each requested shortcut's native binding, upstream binding, personal binding, rationale, implementation and test status here. Commit implementation and documentation together. Test the Windows profile on both keyboards and confirm native shortcuts in the Mac Native profile.
