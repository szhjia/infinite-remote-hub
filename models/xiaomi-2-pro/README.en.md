# Xiaomi Bluetooth Remote 2 Pro

Model ID: `xiaomi-2-pro`. HID vendor `0x2717`, product `0x32B8`. Package format v2, release `0.0.4`.

Volume Up and Volume Down both support single press mapping only. Clear any Volume Up double press or hold bindings in custom profiles before upgrading.

Pair in macOS Bluetooth settings. Allow Accessibility for Infinite Remote first. If setup still asks for Input Monitoring, grant it and return to the app to recheck. Select the device and verify press/release events in diagnostics. Diagnostics suspend the app’s own actions. Set ChatGPT’s dictation shortcut to F5 for the voice key. The factory NFC tag is not integrated. HID monitoring is non-exclusive.

Infinite Remote 0.0.2 and later supports the built-in microphone. Enable the remote microphone and allow Bluetooth access. Install BlackHole 2ch and select it as the input for dictation. Hold the physical voice button to speak and release it to stop capturing audio. The Mac microphone works without the driver.

Install this model from the resource library, or choose its ZIP in “Import model package…”. Folder import is also supported. The app starts without bundled remote models. A higher release from the same source can update an installation; another source cannot replace it. Model updates preserve user mappings.

Defaults: power toggles displays (hold locks); voice triggers dictation; arrows and confirm send arrow keys and Return; back sends Esc; home brings the default target application forward (initially Codex); volume adjusts system volume; menu opens running apps; TV opens the media app chooser. Actions are customizable in the app.
