![Cooper · Industrial software & real-time voice AI](banner.png)

我是 Cooper，一名软件工程师和独立开发者。我做工业通信软件，也开发实时语音 AI 应用。

## 工业通信与诊断

**[DComEasy](https://github.com/Todayos/DComEasy)** 是我用 C# 和 .NET 开发的 Windows 开源工具。遇到 OPC DA 服务器能连上、点位却不刷新的情况，可以先检查 DCOM 权限和 RPC 通信，再对照实时趋势和采样记录排查。修改配置前可以预览变更，排查后可以导出报告。

[下载最新版](https://github.com/Todayos/DComEasy/releases/latest) · [观看演示](https://lifangti.chat/dcomeasy/) · [中文文档](https://github.com/Todayos/DComEasy/blob/main/README.zh-CN.md) · [English docs](https://github.com/Todayos/DComEasy#readme)

我也做过工业数据采集，用 OPC UA 和 Modbus RTU 读取设备数据，按点位映射整理后，通过 Kafka 分发给下游服务。

## 实时语音 AI

用户说完一句话，多久能听到回复？用户中途插话，上一段语音能否及时停下？这是我开发语音应用时最关注的两个问题。

我用 Swift 和 LiveKit 处理 iOS 端的录音、传输和播放，在 Python 服务端串联语音活动检测、流式识别、对话生成和语音合成。为了找出等待时间花在哪里，我会分阶段测量延迟。

## 工程与交付

我用 Vue 和 Python 开发配套管理后台，处理权限、订单和运行数据。交付桌面软件时，我会把现场排查步骤整理成多语言文档，并为关键操作编写自动化测试。

欢迎在 [DComEasy Issues](https://github.com/Todayos/DComEasy/issues) 交流 OPC DA 排障经验。贴日志前请隐去客户信息和内网地址。
