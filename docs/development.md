# Developing Typeforme

Building, signing and testing the Mac app, the iOS app and the keyboard. To just use Typeforme, start at the [README](../README.md).

## Build and install

Prepare optional local macOS runtimes before using local Qwen models or NVIDIA Nemotron ASR:

```sh
scripts/vendor-llama.sh <path-to-llama.cpp/build/bin>
scripts/build-nvidia-nemotron-helper.sh
```

macOS build profiles are intentionally separate:

- `dev`: local debug app installed and launched from `dist/mac/dev/`.
- `release`: Developer ID app in `dist/mac/release/`, notarized, stapled, and zipped.
- `github-release`: self-signed app in `dist/mac/github-release/` for GitHub
  artifacts that should not expose Apple Developer identity metadata.

Routine app updates increment only the build number: `CFBundleVersion` on
macOS and `CURRENT_PROJECT_VERSION` on iOS. Marketing versions stay fixed
unless a marketing-version change is explicitly requested. The iOS host and
keyboard extension both use `MARKETING_VERSION = 0.1.523` and must remain in
lockstep.

Build, install, and launch the local debug app:

```sh
scripts/run-mac-debug.sh
```

Build a Developer ID release, submit it for notarization, staple the app, and
write a distributable zip:

```sh
scripts/build-mac-release.sh
```

Use `TYPEFORME_NOTARIZE=0 scripts/build-mac-release.sh` only for local signing
checks that do not need Gatekeeper acceptance.

Build a release-config app that Gatekeeper treats as an unidentified developer
without exposing Apple Developer signing identity metadata. This profile
intentionally ignores root `.env` so local signing settings do not leak into the
public artifact. GitHub Releases must use this profile; never upload the
Developer ID artifact produced by `scripts/build-mac-release.sh` to GitHub:

```sh
IDENTITY="Typeforme Unidentified" scripts/create-signing-identity.sh
scripts/build-mac-github-release.sh
```

For advanced signing or install options, call the underlying packager directly:

```sh
scripts/build-app.sh release
IDENTITY="Developer ID Application: ..." scripts/build-app.sh release
```

Run the macOS tests:

```sh
scripts/run-tests.sh
```

Prepare and deploy the iOS host app and keyboard extension:

```sh
scripts/fetch-librime-ios.sh
brew install librime
scripts/build-rime-ios-data.sh
scripts/deploy-ios.sh
```

The public repository defaults to the non-personal bundle prefix `com.example`. For local device signing, create a git-ignored `iOS/LocalSigning.xcconfig`:

```xcconfig
DEVELOPMENT_TEAM = <your-team-id>
TYPEFORME_BUNDLE_PREFIX = <your-reverse-dns-prefix>
```

Or inject them as script environment variables:

```sh
TEAM=<your-team-id> TYPEFORME_BUNDLE_PREFIX=<your-reverse-dns-prefix> scripts/deploy-ios.sh
```

You can also open `iOS/TypeformeIOS.xcodeproj` in Xcode and build there; the project picks up `iOS/LocalSigning.xcconfig` automatically.

## Runtime Files

`scripts/vendor-llama.sh` copies `llama-server-arm64` and its dynamic libraries into `vendor/`. `scripts/build-nvidia-nemotron-helper.sh` writes the NVIDIA helper into `vendor/nvidia-nemotron/`. `scripts/build-app.sh debug` packages available helpers into `dist/mac/dev/Typeforme.app`; `scripts/build-app.sh release` writes the signed Developer ID bundle to `dist/mac/release/Typeforme.app`; `scripts/build-mac-release.sh` notarizes, staples, and zips that Developer ID bundle for direct distribution; `scripts/build-mac-github-release.sh` writes the self-signed GitHub Release artifact build and versioned zip to `dist/mac/github-release/`.

Runtime data lives by default in:

```text
~/Library/Application Support/Typeforme/
```

Main subdirectories and files:

- `Models/`: local refinement models.
- `Models/Qwen3ASR/`: Qwen3-ASR GGUF and mmproj files.
- `Models/NvidiaNemotron/`: NVIDIA Nemotron ONNX and tokenizer files.
- `prompts/`: custom prompt overrides.
- `Bridge/`: temporary audio uploaded to the Bridge.
- `ASRWork/`: temporary transcoded audio ahead of ASR.
- `DebugCaptures/`: diagnostic captures kept while Debug mode is on.
- `Logs/`: local service logs.
- `user_vocabulary.json`: user vocabulary used for refinement and iOS candidate hints.
- `llama.pid` and `qwen3-asr-llama.pid`: local helper process state.

## Project Layout

```text
Sources/Typeforme/
  App/             macOS app lifecycle, command-line handling, DictationCoordinator
  ASR/             Qwen3-ASR, NVIDIA Nemotron, Apple Speech, audio transcoding
  Audio/           macOS recording
  Bridge/          local HTTP Bridge, remote Bridge client, shared protocol models
  Diagnostics/     debug captures and error logs
  Hotkey/          hotkeys and double-tap modifier monitoring
  LLM/             refinement backends, validators, llama-server management
  Memory/          settings, paths, model downloads, user vocabulary
  Models/          shared domain models and catalogs
  Prompts/         built-in prompts and prompt override support
  TextCommit/      text insertion, target capture, clipboard fallback
  UI/              Settings, HUD, menu bar UI
  Utils/           permissions, logging, launch-at-login, text utilities

iOS/
  Config/              public xcconfig defaults and local signing include
  TypeformeIOS.xcodeproj
  TypeformeIOS/        iOS host app, recording, pairing, Mac settings UI
  TypeformeKeyboard/   custom keyboard extension and Rime data
  Shared/              host/keyboard shared models and design tokens

Tools/
  NvidiaNemotronHelper/  Rust helper for local NVIDIA Nemotron ASR

Tests/TypeformeTests/
Resources/
docs/screenshots/
scripts/

Generated or local-only:
  .build/
  dist/
  vendor/
```

## Verification

Use the script gate for the current diff first:

```sh
scripts/agent-required-checks.sh
```

Common checks:

```sh
scripts/run-tests.sh
scripts/verify-ios-simulator.sh
```

Bridge and iOS keyboard behavior need verification over a real device link. After changing iOS recording, keyboard standby, URL handoff, Darwin notifications, or `AVAudioSession` behavior, verify the iOS flow on simulator and deploy to a real device when microphone behavior is affected.

## Development Notes

- iOS keyboard recording is owned by the host app. The code keeps three audio paths: host UI recording, keyboard-triggered recording, and background reachability.
- The Host audio session setting in Keyboard Settings controls how long keyboard dictation stays ready; fresh installs default to 15 minutes.
- Use Release builds for on-device keyboard extension verification.
- Missing runtime helpers or model files fail explicitly instead of silently falling back.
- Use the Xcode-backed scripts in `scripts/`; local `xcode-select` may point to Command Line Tools.
