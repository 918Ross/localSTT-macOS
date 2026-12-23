# LocalSTT for macOS

[Русская версия](README.ru.md)

Press a shortcut and speak. LocalSTT puts your words where your cursor is. The macOS menu bar app bundles Whisper with Metal acceleration and works offline from the first launch.

**[Download LocalSTT 1.1.0 for Apple Silicon (.dmg)](https://github.com/918Ross/localSTT-macOS/releases/download/macos-v1.1.0/LocalSTT-v1.1.0-macos-arm64.dmg)** · [Release notes and checksum](https://github.com/918Ross/localSTT-macOS/releases/tag/macos-v1.1.0)

![LocalSTT dictation on macOS](docs/images/macos/dictation.png)

_The menu beside the sample editor is LocalSTT’s menu bar menu. The sentence is the transcript of the English test recording._

## Install

**Upgrading with history enabled?** Back up `~/Library/Application Support/LocalSTT/history.jsonl` before first launch if you need older entries. Version 1.1.0 keeps seven days by default. Choose **History → Keep History For → Forever** for future entries.

Requires Apple Silicon and macOS 14 or later. Tested on an M1 Pro with 16 GB of memory running macOS 26.5.1.

1. If LocalSTT is running, choose **Quit LocalSTT** from its menu bar icon. Open the DMG, drag **LocalSTT** to **Applications**, eject the image, and open the installed copy.
2. Click the microphone icon and open **Settings… → Diagnostics**. Grant **Microphone** to record and **Accessibility** to enter text into the active app. Grant **Input Monitoring** if you use the F5 microphone key, modifier-only shortcuts, or overlapping shortcuts.

See the [macOS install guide](macos/README.md#install-on-macos) for checksum verification and Gatekeeper instructions.

## Try dictation

Click in a blank TextEdit document. Hold **Control–Option–Space**, read the line below, and release the shortcut. You can also tap once to start and again to finish.

> Please leave the message in the chat until tomorrow morning.

| Default shortcut | Action |
| --- | --- |
| **Control–Option–Space** | Dictate |
| **Control–Option–Return** | Dictate with Ollama cleanup |
| **Control–Option–C** | Run a configured voice command |
| **Escape** | Cancel the active session |

## Settings

In **Settings → General → Interface Language**, choose **English** or **Русский**, then click **Save**. This changes the app’s interface independently of the speech recognition language. Use **Hotkeys** to rebind shortcuts and **Text Input** to choose how LocalSTT inserts the transcript.

![LocalSTT shortcut settings on macOS](docs/images/macos/settings.png)

[App settings and troubleshooting](macos/app/README.md) · [Build from source](macos/README.md#build-from-source)

**Version 1.1.0** adds sentence-based live typing, dictionary management, history retention and optional recording review. See the [settings guide](macos/app/README.md#changes-in-110).

## Credits and license

[iFrosta](https://github.com/iFrosta) created the [original LocalSTT project for Windows](https://github.com/iFrosta/localSTT/blob/main/README.md). [918Ross](https://github.com/918Ross) developed and maintains the macOS port. [MIT license](LICENSE)
