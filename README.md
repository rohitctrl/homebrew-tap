# MindMic Homebrew tap

Voice dictation for Apple Silicon Macs (M1 or newer), macOS 14 or later.

```bash
brew install --cask rohitctrl/tap/mindmic
```

On first launch, open MindMic, then go to **System Settings > Privacy & Security > Open Anyway**.
Click **Done** on the first warning, not Move to Trash. Apple has not checked MindMic, so this is normal. Grant microphone access when prompted.
If macOS says something else, for example that the app is damaged, do not open it and report it.

To upgrade, run `brew update` then `brew upgrade --cask rohitctrl/tap/mindmic`.
If macOS moved an old copy to the Bin, use `brew reinstall --cask rohitctrl/tap/mindmic`.

[Installation guide](https://github.com/rohitctrl/mindmic.app/blob/main/INSTALLATION.md)
· [Report an app problem](https://github.com/rohitctrl/mindmic.app/issues)
· [Report a cask problem](https://github.com/rohitctrl/homebrew-tap/issues)
