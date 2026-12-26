# Typeforme

[English](README.md) · **简体中文**

[![Release](https://img.shields.io/github/v/release/human-agent65535/Typeforme)](https://github.com/human-agent65535/Typeforme/releases)
[![macOS 14+](https://img.shields.io/badge/macOS-14%2B%20Apple%20Silicon-black)](#安装)
[![许可证：Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue)](LICENSE)

![一段绕来绕去的口语变成一句干净的话](docs/images/typeforme.svg)

**怎么说话就怎么说，出来的是你本来想打的字。** Typeforme 听你说，去掉“嗯啊”，
你中途改口它也跟得上，最后把整理好的句子放到光标处。语音和语言模型都跑在你自己的
Mac 上。

## 能做什么

- **在 Mac 上任何地方听写。** 按快捷键，或双击并按住修饰键，文字直接进入正在用的应用。
- **改多少由你定。** *Clean* 保留原话，*Polish+* 理顺语句，*Structure+* 把一段话
  整理成条目，*Formal+* 改成正式说法。
- **用嘴改字。** 选中一段，说要怎么改。
- **iPhone 键盘。** 完整键盘加听写，支持英文和基于 Rime 的拼音，会学习你的按键习惯。
- **一台 Mac 供所有设备用。** iPhone 和其他 Mac 把音频发给配对好的那台 Mac，由它处理。
- **教它你的词。** 加进去的人名和术语，每台设备都能用。

| iPhone 键盘 | 听写 | 学习按键习惯 |
| --- | --- | --- |
| <img src="docs/screenshots/ios-keyboard.png" alt="iPhone 上的 Typeforme 键盘" width="260"> | <img src="docs/screenshots/ios-dictation.png" alt="iPhone 听写界面" width="260"> | <img src="docs/screenshots/ios-touch-learning.png" alt="学习到的按键区域" width="200"> |

## 你的声音归你

录音是临时文件，由你 Mac 上的模型处理，普通日志不记录你说了什么。Typeforme 联网只为
下载模型和连接配对的 Mac。另外两种联网默认关闭，由你决定要不要开：

- **外部 AI 服务**，用来润色文字，需要你自己配置。
- **Cloud Fallback**，iPhone 实时预览遇到手机自己识别不了的语言时，交给苹果的服务器。

Debug 模式会把录音和处理结果存在你的 Mac 上，用来排查问题。

## 安装

需要 Apple 芯片的 Mac 和 macOS 14 及以上版本。

1. 从 [Releases](https://github.com/human-agent65535/Typeforme/releases) 下载 zip，
   把 Typeforme 拖进“应用程序”。
2. 应用没有使用苹果认证的开发者签名，第一次打开会被 macOS 拦下。到
   **系统设置 → 隐私与安全性**，点**仍要打开**。
3. 允许使用麦克风，并打开“辅助功能”权限，它才能替你输入文字。
4. 在设置里选模型。内存不大的 Mac 先从小模型开始。

| 用途 | 在你的 Mac 上运行 | 或者 |
| --- | --- | --- |
| 语音转文字 | Qwen3-ASR、NVIDIA Nemotron 3.5、Apple Speech | |
| 润色 | Qwen3.5 的 2B、4B、9B，通过 llama.cpp 运行 | 任意兼容 OpenAI 或 Anthropic 接口的服务 |

### 连上 iPhone

iPhone 端需要 iOS 17 及以上版本，目前要用 Xcode [自己构建](docs/development.md)。

1. 在 Mac 上打开**设置 → General**，把 *This Mac* 设为 **Server**。
2. 在 **Connection** 里打开 *Enable Bridge* 和 *Allow LAN access*，在 *Pair Clients*
   下显示二维码。
3. 用 iPhone 应用扫码。
4. 在 iOS 设置里添加 Typeforme 键盘，并允许完全访问。键盘要靠它连接应用和你的 Mac。

出门在外时，把 Bridge 放在 Cloudflare Tunnel 之类的隧道后面，把 HTTPS 地址填进
Public Bridge URL。不要把端口直接暴露到公网。

## 使用须知

- iPhone 键盘只有连得上配对的 Mac 时才能听写。
- 较大的本地模型很占硬盘和内存。
- 缺模型或组件时 Typeforme 会直接说明，不会悄悄换成别的。

## 给开发者

应用用 Swift 写，Nemotron 用 Rust 辅助程序，本地模型靠 llama.cpp，拼音靠 librime。
构建、签名、目录结构和测试见 [docs/development.md](docs/development.md)（英文）。

## 许可证

[Apache License 2.0](LICENSE)。模型和第三方组件沿用各自的许可证，见
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。中文输入建立在
[librime](https://github.com/rime/librime) 之上，感谢 Rime 项目。
