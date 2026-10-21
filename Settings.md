# Settings


| System | Folder |
|---|---|
| macOS | `~/Library/Application Support/PadBridge/` |
| Linux | `~/.config/padbridge/` |
| Windows | `%APPDATA%\PadBridge\` |

| File | Contents |
|---|---|
| `midi-mapping.json` | MIDI mapping, channel, deadzones, target |
| `netpad.json` | network: host, port, rumble, receive, host presets |
| `keymouse.json` | keyboard/mouse mapping |
| `surfaces.json` | MIDI devices: remapping and LEDs |
| `web.json` | status page: on/off, port, PIN |
| `netpad.key` | secret network key (created on the first start, `chmod 600`) |

The files are compatible with the old Swift app and `padbridge-netpad`.
Copying the folder to a new computer takes all settings along, the key too,
so the peer does not need to be paired again.


