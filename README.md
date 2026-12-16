# Homebrew tap for OpenHoot

Install the [latest stable release of OpenHoot](https://github.com/etoilee-ai/openhoot/releases/latest) on macOS 15 or later with [Homebrew](https://brew.sh/).

```sh
brew install etoilee-ai/tap/openhoot
```

Homebrew adds this tap, selects the Apple silicon or Intel disk image and installs `OpenHoot.app` in Applications. Launch OpenHoot to [finish setup](https://github.com/etoilee-ai/openhoot#dictate-your-first-sentence).

## Update or uninstall

Quit OpenHoot before running either command.

- To check for a newer stable download and install it, run `brew upgrade openhoot`. Homebrew skips casks marked `latest` during a general `brew upgrade` by default.
- To remove the app and keep your models, settings and history in `~/.openhoot`, run `brew uninstall openhoot`.

## How the cask tracks releases

The [cask](Casks/openhoot.rb) uses GitHub’s `releases/latest/download` link. New stable releases keep the same filenames, so the tap needs no version bump. Preview releases are excluded.

Homebrew requires `sha256 :no_check` for `version :latest`. To verify a download against a published checksum before installing, follow the [manual verification guide](https://github.com/etoilee-ai/openhoot/blob/main/docs/guides/release-install.md#check-a-stable-download).
