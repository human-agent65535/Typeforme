# Typeforme

**English** · [简体中文](README.zh-CN.md)

[![Release](https://img.shields.io/github/v/release/human-agent65535/Typeforme)](https://github.com/human-agent65535/Typeforme/releases)
[![macOS 14+](https://img.shields.io/badge/macOS-14%2B%20Apple%20Silicon-black)](#install)
[![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue)](LICENSE)

![Rambling speech turns into one clean sentence](docs/images/typeforme.svg)

**Talk the way you talk. Get text you would have typed.** Typeforme listens, drops
the ums, follows you when you change your mind, and puts the finished sentence where
your cursor is. The speech and language models run on your own Mac.

## What it does

- **Dictate anywhere on the Mac.** Press a shortcut, or double-tap and hold a modifier
  key, and the text appears in the app you are using.
- **Choose how much it edits.** *Clean* keeps your words, *Polish+* smooths them,
  *Structure+* turns a ramble into a list, *Formal+* makes it fit for work.
- **Fix text by voice.** Select a passage and say what should change.
- **Type on the iPhone.** A full keyboard with dictation, English, and Chinese pinyin
  built on Rime that learns how you tap.
- **Use one Mac for everything.** Your iPhone and other Macs send their audio to the Mac
  you paired them with, and it does the work.
- **Teach it your words.** Names and jargon you add are used on every device.

| iPhone keyboard | Dictation | How it learns your taps |
| --- | --- | --- |
| <img src="docs/screenshots/ios-keyboard.png" alt="Typeforme keyboard on iPhone" width="260"> | <img src="docs/screenshots/ios-dictation.png" alt="Dictation controls on iPhone" width="260"> | <img src="docs/screenshots/ios-touch-learning.png" alt="Touch map with learned key areas" width="200"> |

## Your voice stays yours

Audio is recorded to a temporary file and handled by models on your Mac. Normal logs leave
out what you said. Typeforme uses the network to download models and to reach the Mac you
paired. Two more uses are off until you choose them:

- **An outside AI service** for clean-up, if you set one up.
- **Cloud Fallback** for the live preview on iPhone, which lets Apple's servers recognize
  languages the phone cannot handle by itself.

Debug mode saves recordings and results on your Mac for troubleshooting.

## Install

You need a Mac with Apple Silicon and macOS 14 or later.

1. Download the zip from [Releases](https://github.com/human-agent65535/Typeforme/releases)
   and move Typeforme to Applications.
2. The app is signed by an unidentified developer, so macOS blocks the first start. Allow
   it in **System Settings → Privacy & Security → Open Anyway**.
3. Allow the microphone, and Accessibility so it can type for you.
4. Pick your models in Settings. Start with a small one if your Mac is short on memory.

| Job | Runs on your Mac | Or |
| --- | --- | --- |
| Speech to text | Qwen3-ASR, NVIDIA Nemotron 3.5, Apple Speech | |
| Clean-up | Qwen3.5 in 2B, 4B or 9B, through llama.cpp | Any OpenAI- or Anthropic-compatible service |

### Add your iPhone

The iPhone app needs iOS 17 or later. For now you [build it yourself](docs/development.md)
with Xcode.

1. On the Mac, open **Settings → General** and set *This Mac* to **Server**.
2. In **Connection**, turn on *Enable Bridge* and *Allow LAN access*, then show the QR
   code under *Pair Clients*.
3. Scan it in the iPhone app.
4. In iOS Settings, add the Typeforme keyboard and allow Full Access. The keyboard needs
   it to reach the app and your Mac.

Away from home, put the Bridge behind a tunnel such as Cloudflare Tunnel and enter its
HTTPS address as the Public Bridge URL. Do not open the port to the internet directly.

## Good to know

- The iPhone keyboard can only dictate while your paired Mac is reachable.
- The larger local models need a lot of disk space and memory.
- If a model or helper is missing, Typeforme says so. It does not quietly switch to
  something else.

## For developers

Swift for the apps, a Rust helper for Nemotron, llama.cpp for local models, librime for
pinyin. [docs/development.md](docs/development.md) covers building, signing, the project
layout and the tests.

## License

[Apache License 2.0](LICENSE). Models and third-party parts keep their own licenses, listed
in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Chinese input stands on
[librime](https://github.com/rime/librime); thank you to the Rime project.
