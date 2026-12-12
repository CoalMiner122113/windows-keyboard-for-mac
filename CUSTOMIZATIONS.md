# Personal shortcut catalogue

This branch uses the upstream device-scoped edition. `main` remains an upstream mirror.

| ID | Action / scope | Upstream default | Personal preference | Implementation | Verification |
|---|---|---|---|---|---|
| P001 | Keyboard scope | Choice of all keyboards or selected external keyboards | Native built-in MacBook keyboard; Windows shortcuts on enrolled external Windows keyboards | Existing device-scoped installer; no engine changes | Pending local installation and testing |

External Apple, virtual and unrecognized keyboards remain native unless supported and explicitly enrolled. The KVM keyboard must be enrolled using the identifiers reported by Karabiner. Disable the all-keyboards community rule before switching. Do not commit local device identifiers or personal configuration backups.

## Installation

Use the personal branch's `install.command` following the [upstream quick start](docs/quick-start.md). Use `add-keyboard.command` for additional external keyboards and `doctor.command` to verify the setup. Test native Command+C, Command+Space and Command+Tab on the built-in keyboard, and Ctrl+C, Win+S and Alt+Tab on the enrolled external keyboard. Keep AltTab uninstalled to avoid conflicts.

## Future changes

Record each requested shortcut's native binding, upstream binding, personal binding, rationale, implementation and test status here. Commit the implementation and documentation together. No individual shortcut overrides have been requested yet.
