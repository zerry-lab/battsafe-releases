# BattSafe

A lightweight, free battery charge manager for Apple Silicon Macs. Keep your battery healthy by controlling when and how much it charges — right from the menu bar.

Built as a free alternative to tools like AlDente. No subscriptions, no paywalls, no telemetry.

## Features

**Charge Limit** — Set a maximum charge level (20–100%) to reduce long-term battery wear. Defaults to 80%.

**Top Up** — Need a full charge before heading out? Temporarily bypass the limit to charge to 100%, then auto-revert.

**Sailing Mode** — Instead of holding a fixed percentage, let the battery gently cycle within a configurable range. Less stress on the cells.

**Heat Protection** — Automatically pauses charging when battery temperature exceeds your threshold (default 35°C). Resumes when it cools down.

**Battery Conditioning** — Scheduled deep discharge-recharge cycles to keep the battery calibrated. Set it and forget it.

**Caffeine Mode** — Prevent your Mac from sleeping while managing the charge. Useful for overnight conditioning.

**MagSafe LED Control** — Override the LED behavior: auto, green, orange, or off.

**Battery Calibration** — Full discharge-to-recharge cycle for manual calibration when needed.

**Detailed Stats** — View charge %, battery health, cycle count, temperature, power draw, adapter wattage, and more from the menu bar.

## Requirements

- macOS 14 (Sonoma) or later
- Apple Silicon (M1/M2/M3/M4 and variants)

Intel Macs are not supported due to a different SMC interface.

## Install

### Homebrew (recommended)

```bash
brew tap zerry-lab/tap
brew install --cask battsafe
```

To reinstall an existing copy, quit BattSafe and run `brew reinstall --cask battsafe`.
Open BattSafe after installing or reinstalling. It checks the helper automatically. Approve the macOS administrator prompt if it appears.

### Manual

Download the latest `.zip` from [Releases](https://github.com/zerry-lab/battsafe-releases/releases), unzip, and drag `BattSafe.app` to `/Applications`.

## How It Works

BattSafe communicates with the System Management Controller (SMC) through a privileged helper tool. On first launch, you'll be prompted to install the helper — this is required because reading and writing SMC keys needs root privileges.

The helper runs as a lightweight system daemon and communicates with the main app via XPC. It handles:

- Reading/writing the charge limit (`BCLM` key)
- Enabling/disabling charging (`CH0B`/`CH0C` keys)
- Reading battery temperature
- Controlling the MagSafe LED

The main app itself runs entirely in the menu bar (no Dock icon).

## Build from Source

Requires Xcode 15+ and [XcodeGen](https://github.com/yonaskolb/XcodeGen).

```bash
# Install XcodeGen if you haven't
brew install xcodegen

# Clone and build
git clone https://github.com/zerry-lab/battsafe.git
cd battsafe
make setup   # Generate Xcode project
make run     # Build and launch
```

### Other build targets

```
make build           # Debug build
make build-release   # Optimized release build
make test            # Run unit tests
make clean           # Remove build artifacts
make install         # Copy to /Applications
make uninstall       # Remove app and helper daemon
```

## Troubleshooting

**"BattSafe can't be opened because Apple cannot check it for malicious software"**

BattSafe is ad-hoc signed and is not notarized. Check that the app came from
the official release or the Homebrew tap above. If you trust this copy, try
opening it, then go to **System Settings → Privacy & Security → Open Anyway**.
See [Apple’s instructions for opening apps safely](https://support.apple.com/102445).

**Helper tool not responding**

BattSafe starts recovery when it detects a lost connection. It checks that the helper responds before reporting success. If the helper is missing or needs replacement, macOS may ask for administrator approval. If you cancel or recovery fails, use **Retry Helper Installation** in the menu bar or setup window. BattSafe waits for your retry instead of repeating the prompt during the same outage.

**Charge limit not being enforced**

Make sure the helper is installed and running. Check with:

```bash
launchctl print system/com.cyj.battsafe.helper
```

## Localization

BattSafe supports English and Korean. You can switch languages in Settings without restarting the app.

## Support

If you find BattSafe useful, consider [buying me a coffee](https://buymeacoffee.com/zerry).

## License

MIT
