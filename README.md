# Bluetooth DualShock 4 speaker for VODKA 0.9.2

Play in-game phone sounds, calls, GPS and police radio through a Sony DualShock 4 over Bluetooth. The normal audio output stays active. The DS4 switch is independent of the DualSense speaker mode.

This is an unofficial **source patch** for Windows x64, based on VODKA revision `91e3fde53d937761497c1f7ceec9d54c5f6acbbf`. It includes no game files, saves, binaries, or experimental renderer changes. Applying it requires rebuilding VODKA. The Mods folder cannot load this patch.

## Using the switch

- **Launcher** → Settings → Controls → Controller → **DS4 speaker**
- **In game** → F10 → Controller → DualShock 4 → **DS4 speaker**

It defaults to **On**. Turning it off keeps the sounds on your main output. F10 applies changes while you play. The launcher saves your choice for the next launch. The setting is `controller_ds4_speaker = on` or `off` under `[controller]` in the normal settings file.

Connect one Sony DS4 over Bluetooth, with its USB cable and headphones unplugged. Use PlayStation input with haptics enabled. Use the controller while testing. VODKA can suspend the speaker when another input device takes over. The shared volume, phone/GPS and cop scanner controls are in **F10 → DualSense → Sound and light**. Start at low volume.

## Build and install

Start with a clean checkout of the revision above and the prerequisites listed by VODKA, including its Windows build tools, Rust, Node.js and pnpm. Copy the patch file to the repository root. From PowerShell in that folder, run each command only after the previous one succeeds.

```powershell
git apply --check --whitespace=error VODKA-DS4-Bluetooth-speaker.patch
git apply VODKA-DS4-Bluetooth-speaker.patch
cargo test --locked -p larp-game --lib -- settings:: --test-threads=1
cargo test --locked -p larp-hle --lib -- gameinput:: settings:: --test-threads=1
```

Use the Windows release procedure in `.\scripts\build-release.ps1` for both the runtime and the launcher. The release script expects a clean Git working tree by default. Review the diff and commit the patch locally before running it. Build from the same patched source and use one matching build ID. The launcher embeds the web interface, so building only the runtime adds the in-game toggle but leaves the launcher unchanged. Keep the original files in a separate backup directory. Close both programs and install the paired executables in a separate copy first. Preserve your data, mods and settings. Restore the original pair to undo the change.

## Verification

The initial audio build was tested on a Bluetooth Sony DS4 v2 (054C:09CC). The player heard both phone interface sounds and call dialogue. The switch build passed 18 runtime settings tests, 516 input and menu tests, 491 launcher interface tests and 19 native launcher settings tests. Three manual tests were skipped. These checks cover the default state, switching off and on, persistence, and separate DualSense settings. The first hardware test preceded the new switch. GPS, police radio, disconnect recovery and the original DS4 v1 still need individual hardware checks.

## Technical notes

The controller audio worker takes only the existing game speaker mix. It converts mono audio from 48 kHz to 32 kHz and encodes it as joint-stereo SBC. It sends four frames per 16 ms Bluetooth packet. The regular control report sets the DS4 speaker volume while preserving motor and LED data. Input and game rendering do not encode or send the audio stream.

The patch targets a single Bluetooth Sony DS4, vendor 054C, product 05C4 or 09CC. Only 09CC was observed on the development PC. DS4 USB audio, the wireless USB adapter, virtual Xbox controllers, controller microphone audio, and third-party replicas are outside this test. DualSense uses its existing output path.

## Credits

- VODKA’s existing controller speaker routing credits Chris346logo/dualsense-ps5-parity. The VODKA changes are licensed under [GPL-3.0-or-later](LICENSE).
- The MIT-licensed [DSZ SBC encoder](https://github.com/MaximumFreak/dsz/blob/6d60e23d0bdeaa38808ff74e4648463f4d6e3f64/crates/ds-proto/src/sbc.rs) is included unchanged. The [DSZ report definitions](https://github.com/MaximumFreak/dsz/blob/6d60e23d0bdeaa38808ff74e4648463f4d6e3f64/crates/ds-proto/src/ds4.rs) and [DS4 Sound Link](https://github.com/abh1shekbana/DS4-Sound-Link) informed the packet format. Keep the two MIT notices in the patch with the code.
- [ds4drv](https://github.com/chrippa/ds4drv/blob/4fb4fa5/ds4drv/device.py) documents the headset status bit.

## AI Disclosure

OpenAI GPT-6 in Codex implemented the VODKA changes and added tests.
