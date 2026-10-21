# The old Swift app and padbridge-netpad


Before the Rust app, PadBridge consisted of a Swift app for macOS 13+
(`Sources/`, Xbox 360 only) and the Linux receiver `linux/padbridge-netpad`.
Both still work and speak the same protocol, so old and new parts understand
each other. New features (PS4 controller, picture view, sending from Linux,
Windows, MIDI devices) exist only in the Rust app.

**Build the Swift app** (macOS 13+, Swift 6): `swift build`, `swift test`;
`scripts/bundle.sh` creates `build/PadBridge.app`.

**Switch from the old daemon to the Rust app:**

```sh
systemctl --user disable --now padbridge-netpad
# then set up the service from part 6
```

Back to the old daemon: `systemctl --user disable --now padbridge` and
`systemctl --user enable --now padbridge-netpad`.
