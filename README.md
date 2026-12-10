# π RuView

> **本仓库是 [ruvnet/RuView](https://github.com/ruvnet/RuView) 的中文翻译版，不是源码镜像。**
> 上游约 **10.6 万 star**、MIT 许可、Rust 实现：把普通 WiFi 的无线电信号变成空间感知——穿墙检测人员、测呼吸与心率、还原身体姿态，全程不用摄像头。
>
> 本仓库**只包含中文文档**：这份 README 的全文翻译。仓库里没有上游代码——图片、源码与其余文档的链接都已改写为上游的绝对地址，因此不会随上游更新而失效，也不复制上游的代码。
> 上游 `docs/` 下另有 590 余篇英文文档，未在本仓库翻译，请直接读上游。
>
> 原文：[ruvnet/RuView](https://github.com/ruvnet/RuView)（MIT © 2024 rUv）· 同步基线 `ac573401e290` · 翻译若有出入以上游为准。

## 📺 视频演示

<p align="center">
  <video src="assets/ruview-demo.mp4" poster="assets/ruview-demo-poster.jpg" controls autoplay muted loop playsinline preload="metadata" width="380"></video>
</p>

<p align="center"><sub>44 秒手机实拍：家里的 WiFi 变成能穿墙的雷达 —— 两个人同时被追踪、姿态与生命体征实时显示。<br>
视频作者 <a href="https://x.com/0xluffy_eth">路飞 @0xluffy_eth</a>，<a href="https://x.com/0xluffy_eth/status/2130935572361605560/video/1">原推文 ↗</a>（中文）。版权归原作者。<br>
播放不了？<a href="assets/ruview-demo.mp4">直接打开视频文件</a>。</sub></p>

> 原推文：「这个项目牛逼，直接把家里的 Wi-Fi 改造成了能穿墙的雷达。已经拿到超过 105000 颗星，全程不用任何摄像头就能追踪人。」

<p align="center">
  <a href="https://cognitum.one/seed">
    <img src="https://raw.githubusercontent.com/ruvnet/RuView/main/assets/ruview-hero-h3-v3.gif" alt="RuView - WiFi DensePose —— 通过 WiFi 实时感知姿态、呼吸与心率的动画演示" width="100%">
  </a>
</p>

[![RuView：空间化为信号，动态 RF 场概念图](https://raw.githubusercontent.com/ruvnet/RuView/main/assets/readme/hero-spatial-v6.svg)](https://github.com/ruvnet/RuView/blob/main/docs/user-guide.md)

<table>
<tr>
<td align="center" width="33%"><a href="https://github.com/ruvnet/RuView/blob/main/docs/user-guide.md"><img src="https://raw.githubusercontent.com/ruvnet/RuView/main/assets/readme/nav-start-spatial-v4.svg" width="180" alt="从这里开始" /></a><br/><a href="https://github.com/ruvnet/RuView/blob/main/docs/user-guide.md">从这里开始</a></td>
<td align="center" width="33%"><a href="https://github.com/ruvnet/RuView/blob/main/firmware/esp32-csi-node/README.md"><img src="https://raw.githubusercontent.com/ruvnet/RuView/main/assets/readme/nav-hardware-spatial-v4.svg" width="180" alt="硬件" /></a><br/><a href="https://github.com/ruvnet/RuView/blob/main/firmware/esp32-csi-node/README.md">硬件</a></td>
<td align="center" width="33%"><a href="https://huggingface.co/ruvnet/wifi-densepose-pretrained"><img src="https://raw.githubusercontent.com/ruvnet/RuView/main/assets/readme/nav-models-spatial-v4.svg" width="180" alt="模型" /></a><br/><a href="https://huggingface.co/ruvnet/wifi-densepose-pretrained">模型</a></td>
</tr>
<tr>
<td align="center" width="33%"><a href="https://github.com/ruvnet/RuView/blob/main/harness/ruview/README.md"><img src="https://raw.githubusercontent.com/ruvnet/RuView/main/assets/readme/nav-agents-spatial-v4.svg" width="180" alt="AI 工具链" /></a><br/><a href="https://github.com/ruvnet/RuView/blob/main/harness/ruview/README.md">AI 工具链</a></td>
<td align="center" width="33%"><a href="https://github.com/ruvnet/RuView/blob/main/docs/integrations/home-assistant.md"><img src="https://raw.githubusercontent.com/ruvnet/RuView/main/assets/readme/nav-home-spatial-v4.svg" width="180" alt="智能家居" /></a><br/><a href="https://github.com/ruvnet/RuView/blob/main/docs/integrations/home-assistant.md">智能家居</a></td>
<td align="center" width="33%"><a href="https://cognitum.one/seed"><img src="https://raw.githubusercontent.com/ruvnet/RuView/main/assets/readme/nav-seed-spatial-v4.svg" width="180" alt="Cognitum Seed" /></a><br/><a href="https://cognitum.one/seed">Cognitum Seed</a></td>
</tr>
</table>

<p align="center">
  <a href="https://ruos.cognitum.one">
    <img src="https://raw.githubusercontent.com/ruvnet/RuView/main/assets/ruos-animated.svg" alt="RuView —— WiFi 变成空间感知，配合 Ruflo 协同与 ruOS 感知工作区" width="100%">
  </a>
</p>

## **用 WiFi 穿墙感知**

**把普通 WiFi 变成空间感知系统。** 检测人员、测量呼吸与心率、追踪移动、监控房间——穿墙、黑暗环境皆可，不需要摄像头，也不需要穿戴设备。靠的是物理规律。

原生支持四大智能家居生态：**[Home Assistant](https://github.com/ruvnet/RuView/blob/main/docs/integrations/home-assistant.md)**（通过 HA-DISCO MQTT 发布器）、**[Apple Home 与 HomePod](https://github.com/ruvnet/RuView/blob/main/docs/user-guide-apple-homepod.md)**（作为可被发现的 HAP-1.1 桥接）、**[Google Home](https://github.com/ruvnet/RuView/blob/main/docs/integrations/home-assistant.md)** 与 **[Amazon Alexa](https://github.com/ruvnet/RuView/blob/main/docs/integrations/home-assistant.md)**（通过同一个 HA 桥接或 [Matter](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-122-bfld-ruview-ha-matter-exposure.md) 端点）。Siri、Google Assistant 和 Alexa 可以按房间语音播报存在状态与生命体征，无需任何自定义技能。

[![Works with Home Assistant](https://img.shields.io/badge/Works%20with-Home%20Assistant-blue?logo=home-assistant&logoColor=white&labelColor=41BDF5)](https://github.com/ruvnet/RuView/blob/main/docs/integrations/home-assistant.md) [![Works with Matter](https://img.shields.io/badge/Works%20with-Matter-blue?labelColor=4285F4)](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-122-bfld-ruview-ha-matter-exposure.md) [![Works with Apple Home](https://img.shields.io/badge/Works%20with-Apple%20Home-black?logo=apple)](https://github.com/ruvnet/RuView/blob/main/docs/user-guide-apple-homepod.md) [![Works with Google Home](https://img.shields.io/badge/Works%20with-Google%20Home-blue?logo=googlehome)](https://github.com/ruvnet/RuView/blob/main/docs/integrations/home-assistant.md) [![Works with Alexa](https://img.shields.io/badge/Works%20with-Alexa-blue?logo=amazon&logoColor=white&labelColor=00CAFF)](https://github.com/ruvnet/RuView/blob/main/docs/integrations/home-assistant.md)

> 加一个 `--mqtt` 参数就能接入任何 **Home Assistant** 实例。或者作为 Matter 桥接配对到 **Apple Home / Google Home / Alexa / SmartThings**。每个节点默认提供 21 个实体（11 个原始信号 + 10 个推断出的语义状态：有人睡觉、可能遇险、房间活跃、老人久无活动异常、会议进行中、卫生间占用、跌倒风险升高、离床、无移动、跨房间移动），外加 3 个入门 HA Blueprint。见 [`docs/integrations/home-assistant.md`](https://github.com/ruvnet/RuView/blob/main/docs/integrations/home-assistant.md) · [ADR-115](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-115-home-assistant-integration.md)。

### π RuView 是一个把无线电信号变成空间感知的 WiFi 感知平台。

每个 WiFi 路由器都在用无线电波填满你的空间。当人移动、呼吸、甚至静坐时，都会以可测量的方式扰动这些波。RuView 用低成本 ESP32 传感器采集**信道状态信息（CSI）**来捕捉这些扰动，并把它转成可操作的数据：谁在场、在做什么、是否安好。

[![探索 RuView 的感知、模型与自动化](https://raw.githubusercontent.com/ruvnet/RuView/main/assets/readme/header-features-spatial-v4.svg)](https://github.com/ruvnet/RuView/blob/main/docs/user-guide.md)

**它能感知什么：**
- **存在与占用** —— 穿墙检测有人、清点人数、追踪进出
- **生命体征** —— 呼吸率与心率，无接触，睡眠或静坐时均可测量
- **活动识别** —— 行走、静坐、手势、跌倒，基于 CSI 的时序模式
- **环境建图** —— 射频指纹识别房间、发现家具被移动、识别新增物体
- **睡眠质量** —— 整夜监测，含睡眠分期与呼吸暂停筛查

**另外还包含：**

- **无摄像头姿态** —— 从 WiFi CSI 估计 17 个身体关键点
- **内置模型工作流** —— 录制 CSI、训练模型、加载 RVF 文件、切换 LoRA 配置
- **本地自动化** —— HOMECORE 提供状态、历史、自动化、签名 Wasm 插件、语音钩子与 HomeKit 支持
- **统一 RF 世界模型** —— 把 WiFi CSI、雷达、UWB 与蜂窝感知合入一个带隐私边界的场景模型；在真实数据验证之前，精度仍是合成数据结果
- **可溯源的证据** —— 为感知事件附加隐私策略、不确定度、来源与见证记录
- **RuView MetaHarness** —— 用 AI 操作员完成上手、校准、训练、验证与声明核查

<!-- ruview-capability-cards -->
<table>
<tr>
<td width="50%"><a href="https://github.com/ruvnet/RuView/blob/main/docs/user-guide.md"><img src="https://raw.githubusercontent.com/ruvnet/RuView/main/assets/readme/feature-presence-spatial-v4.svg" width="580" alt="存在与移动：打开文档查看当前限制" /></a><br/><a href="https://github.com/ruvnet/RuView/blob/main/docs/user-guide.md">存在与移动</a></td>
<td width="50%"><a href="https://github.com/ruvnet/RuView/blob/main/v2/crates/wifi-densepose-signal/README.md"><img src="https://raw.githubusercontent.com/ruvnet/RuView/main/assets/readme/feature-vitals-spatial-v4.svg" width="580" alt="呼吸与生命体征：打开文档查看当前限制" /></a><br/><a href="https://github.com/ruvnet/RuView/blob/main/v2/crates/wifi-densepose-signal/README.md">呼吸与生命体征</a></td>
</tr>
<tr>
<td width="50%"><a href="https://github.com/ruvnet/RuView/blob/main/docs/benchmarks/pose-estimation-cog.md"><img src="https://raw.githubusercontent.com/ruvnet/RuView/main/assets/readme/feature-pose-spatial-v6.svg" width="580" alt="姿态研究与限制：打开文档查看当前限制" /></a><br/><a href="https://github.com/ruvnet/RuView/blob/main/docs/benchmarks/pose-estimation-cog.md">姿态研究与限制</a></td>
<td width="50%"><a href="https://github.com/ruvnet/RuView/blob/main/firmware/esp32-csi-node/README.md"><img src="https://raw.githubusercontent.com/ruvnet/RuView/main/assets/readme/feature-edge-spatial-v4.svg" width="580" alt="边缘传感器网络：打开文档查看当前限制" /></a><br/><a href="https://github.com/ruvnet/RuView/blob/main/firmware/esp32-csi-node/README.md">边缘传感器网络</a></td>
</tr>
<tr>
<td width="50%"><a href="https://github.com/ruvnet/RuView/blob/main/docs/integrations/home-assistant.md"><img src="https://raw.githubusercontent.com/ruvnet/RuView/main/assets/readme/feature-automation-spatial-v4.svg" width="580" alt="本地自动化：打开文档查看当前限制" /></a><br/><a href="https://github.com/ruvnet/RuView/blob/main/docs/integrations/home-assistant.md">本地自动化</a></td>
<td width="50%"><a href="https://github.com/ruvnet/RuView/blob/main/harness/ruview/README.md"><img src="https://raw.githubusercontent.com/ruvnet/RuView/main/assets/readme/feature-agents-spatial-v4.svg" width="580" alt="引导式 AI 操作员：打开文档查看当前限制" /></a><br/><a href="https://github.com/ruvnet/RuView/blob/main/harness/ruview/README.md">引导式 AI 操作员</a></td>
</tr>
</table>

<details>
<summary><strong>RuView MetaHarness</strong> —— 给人也给 AI agent 的引导式操作</summary>

我们做的这套 RuView 专用 metaharness 以 [`@ruvnet/ruview`](https://github.com/ruvnet/RuView/blob/main/harness/ruview/README.md) 发布，提供：

- 带出处引用的引导；
- CSI 节点、雷达与 LiDAR 的设备访问；
- 带启动证据的固件烧录；
- 一个 MCP 服务器，可经 stdio 或 HTTP 供 ChatGPT 使用，带实时控制台组件；
- 一个 Claude Code 模组；
- 受约束的 Claude Code/Codex agent；
- 确定性验证；
- 对精度声明的诚实性核查。

配套包：[`homecore`](https://github.com/ruvnet/RuView/blob/main/harness/homecore/README.md)（Homecore 开发者 metaharness）与 [`@ruvnet/ruview-kernel`](https://github.com/ruvnet/RuView/blob/main/harness/ruview-kernel/README.md)（把生命体征流水线做成 WASM）。

```bash
# Check the local setup and get source-cited guidance
npx @ruvnet/ruview@0.9.1 doctor
npx @ruvnet/ruview@0.9.1 guidance --topic sensing --query "model loading"

# Hardware: what is plugged in, live CSI from your nodes, a 60 GHz radar kit
npx @ruvnet/ruview@0.9.1 devices
npx @ruvnet/ruview@0.9.1 esp32 --watch                       # ESP32 + Realtek RAC1 nodes, live view
npx @ruvnet/ruview@0.9.1 esp32 --seconds 45 --analyze        # live CSI through the vitals kernel
npx @ruvnet/ruview@0.9.1 mmwave --source esphome --host <kit-ip>

# Agents: MCP over stdio, or over HTTP for ChatGPT (token-protected, read tools only)
npx @ruvnet/ruview@0.9.1 mcp start
RUVIEW_MCP_GRANTS=device-access npx @ruvnet/ruview@0.9.1 mcp start --http

# Claude Code: a live sensing pane (/ruview), shipped in the package
npx @ruvnet/ruview@0.9.1 mod

# Run a read-only RuView agent through Codex
npx @ruvnet/ruview@0.9.1 agent run --host codex --repo . \
  --prompt "Find the nearest tests and cite the source files"

# Check claims, replay the deterministic proof, search the reviewed brain
npx @ruvnet/ruview@0.9.1 claim-check --file REPORT.md
npx @ruvnet/ruview@0.9.1 verify
npx @ruvnet/ruview@0.9.1 brain search --query "calibration"
```

**安全性：**
- Agent 运行默认只读。写入工作区必须同时给出 `--allow-write` 与 `--confirm`。
- 读取硬件需要 `device-access` 授权。
- 烧录与校准永不通过 HTTP 传输执行。
- 设备上报的生命体征标记为「未经验证」。
- 检索到的 brain 内容只作证据，不作权威。

把这些打包成单一 `npx ruview` 包的方案已就绪（ADR-376），正在等 npm 释放无作用域包名。

完整讲解见：[用户指南 → RuView npm 工具链](https://github.com/ruvnet/RuView/blob/main/docs/user-guide.md#ruview-npm-toolkit-ruvnetruview)。

</details>

RuView 基于 [RuVector](https://github.com/ruvnet/ruvector/) 与 [Cognitum Seed](https://cognitum.one) 构建，全程跑在边缘硬件上——一个 ESP32 网络（每节点低至 9 美元）加一台 Cognitum Seed 提供持久记忆、密码学存证与 AI 集成。不需要云、不需要摄像头、不需要联网。

系统用脉冲神经网络在本地学习每个环境，30 秒内即可自适应；多频网络扫描横跨 6 个 WiFi 信道，把你邻居的路由器当作免费的雷达照射源。每一次测量都通过 Ed25519 见证链进行密码学存证。

RuView 把普通 WiFi 变成非接触式传感器。一块 9 美元的 ESP32 板读取房间里人体对无线电的反射，一个小型预训练模型——发布在 Hugging Face 的 [`ruvnet/wifi-densepose-pretrained`](https://huggingface.co/ruvnet/wifi-densepose-pretrained)——告诉你谁在场、呼吸状况如何、心率趋势怎样。这个模型只有 8 KB（4 位量化），在树莓派上微秒级完成推理。（[v2 编码器](https://huggingface.co/ruvnet/wifi-densepose-pretrained)报告了一个诚实的、无标签留出集上的**时序三元组准确率 82.3%**——原始指标为 66.4%；早先「100% 存在检测」的数字是在单类别录音上测的，已撤回并以该数字取代。）不需要摄像头、不需要穿戴设备、用户手机上也不需要装 App。

### 为低功耗边缘应用而生

[边缘模块](#edge-intelligence-adr-041)是直接跑在 ESP32 传感器上的小程序——不需要联网、没有云端费用、即时响应。

[![Rust 1.85+](https://img.shields.io/badge/rust-1.85+-orange.svg)](https://www.rust-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Tests: 1463](https://img.shields.io/badge/tests-1463%20passed-brightgreen.svg)](https://github.com/ruvnet/RuView)
[![Docker: multi-arch](https://img.shields.io/badge/docker-amd64%20%2B%20arm64-blue.svg)](https://hub.docker.com/r/ruvnet/wifi-densepose)
[![Vital Signs](https://img.shields.io/badge/vital%20signs-breathing%20%2B%20heartbeat-red.svg)](#vital-sign-detection)
[![ESP32 Ready](https://img.shields.io/badge/ESP32--S3-CSI%20streaming-purple.svg)](#esp32-s3-hardware-pipeline)
[![crates.io](https://img.shields.io/crates/v/wifi-densepose-ruvector.svg)](https://crates.io/crates/wifi-densepose-ruvector)
[![Downloads](https://img.shields.io/badge/downloads-10M%2B-brightgreen.svg)](#-edge-module-catalog)

 
> | 能力 | 实现方式 | 速度 / 规模 |
> |------|-----|---------------|
> | 🫁 **呼吸率** | 在卷绕相位上做 0.1–0.5 Hz 带通、圆方差、过零点 BPM（[#593](https://github.com/ruvnet/RuView/issues/593)） | 6–30 BPM，实时 |
> | 💓 **心率** | 0.8–2.0 Hz 带通、过零点 BPM | 40–120 BPM，实时 |
> | 👤 **存在检测** | Hugging Face 上的训练头（[`ruvnet/wifi-densepose-pretrained`](https://huggingface.co/ruvnet/wifi-densepose-pretrained)；v2 编码器 = 留出集时序三元组准确率 82.3%，已重新诚实基准测试）+ 一个不需要模型的相位方差兜底 | < 1 ms，约 30 秒环境校准 |
> | 🧬 **CSI 嵌入** | 128 维对比编码器，已发布在 Hugging Face，4 位量化版仅 8 KB | M4 Pro 上 **164,183 嵌入/秒** |
> | 🦴 **17 关键点姿态估计** | `cog-pose-estimation` Cog v0.0.1 —— 签名的 aarch64 + x86_64 二进制托管于 GCS，通过 Candle 加载 `pose_v1.safetensors`（仓库里提交的 `pose_v1` 是**初版**端侧模型：PCK@20 = 3.0%，低于 ADR-079 的 ≥35% 目标，且其运行时路径仍是 `confidence=0` 的桩实现——见 [模型权重：哪些是真的，哪些不是](#model-weights-whats-real-whats-not)；下面那个 **82.69%** 是另外发布的 MM-Fi 基准，不是这个实时 Cog）。可在 RTX 5080 上用成对数据 2.1 秒训练自己的模型（[ADR-101](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-101-pose-estimation-cog.md)、[基准](https://github.com/ruvnet/RuView/blob/main/docs/benchmarks/pose-estimation-cog.md)）。**MM-Fi 上的 SOTA：**[`ruvnet/wifi-densepose-mmfi-pose`](https://huggingface.co/ruvnet/wifi-densepose-mmfi-pose) 在匹配的 MM-Fi `random_split` 协议上达到 **torso-PCK@20 82.69%**（集成 83.59%），超过 MultiFormer（72.25%）与 CSI2Pose（68.41%）——已在 [AetherArena](https://huggingface.co/spaces/ruvnet/aether-arena) 上自我校正并可审计 | Pi 5 上冷启动 8.4 ms |
> | 🚶 **移动 / 活动** | 运动频带功率 + 相位加速度 | 实时 |
> | 🤸 **跌倒检测** | 相位加速度阈值 + 3 帧防抖 + 5 秒冷却（[#263](https://github.com/ruvnet/RuView/issues/263)） | < 200 ms |
> | 🧮 **多人计数** | 自适应 P95 归一化 + 可运行时调整的去重因子（`/api/v1/config/dedup-factor`，[#491](https://github.com/ruvnet/RuView/pull/491)）。六个专用学习计数器以 Cog 形式提供：`occupancy-zones`、`elevator-count`、`queue-length`、`customer-flow`、`clean-room`、`person-matching` | 实时、自校准 |
> | 🌍 **世界模型预测** | OccWorld TransVQVAE——预测未来 15 帧占用，RTX 5080 上 209 ms 推理、3.4 GB 显存；用 `occworld_retrain.py` 在自己的空间上微调（[ADR-147](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-147-nvidia-cosmos-world-foundation-model-integration.md)） | 15 帧 × 200×200×16 体素 |
> | 🧱 **穿墙感知** | 菲涅尔区几何 + 多径建模 | 最远约 5 米，依赖信号条件 |
> | 🧠 **边缘智能** | **105 个 Cog 的目录**（[ADR-102](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-102-edge-module-registry.md)）从 `app-registry.json` 实时加载——健康、安全、建筑、零售、工业、研究、AI、集群、信号、网络与开发者模块。可选的 Cognitum Seed 追加持久向量库 + kNN + 见证链 | BOM 总计 140 美元 |
> | 🎯 **无摄像头预训练** | 自监督对比编码器，60K 帧上 12.2M 训练步，已发布在 Hugging Face | M4 Pro 上重训 84 秒/轮 |
> | 📷 **摄像头监督微调** | MediaPipe + ESP32 CSI 成对训练，RTX 5080 上端到端 Candle 流水线（[ADR-079](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-079-camera-ground-truth-training.md)） | 400 轮 2.1 秒（约 5 ms/轮） |
> | 📡 **多频网络** | 跨 6 个频带跳信道，TDM 时隙调度（[ADR-029](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-029-ruvsense-multistatic-sensing-mode.md)） | 3 倍感知带宽 |
> | 🌐 **3D 点云融合** | 摄像头深度（MiDaS）+ WiFi CSI + 毫米波雷达 → 统一空间模型 | 22 ms 流水线 · 每帧 19K+ 点 |
>
> 完整的 105 模块目录（含实用描述、体积与上手难度）见下方 [🧩 边缘模块目录](#-edge-module-catalog)，或访问 [seed.cognitum.one/store](https://seed.cognitum.one/store)。
>
> 🤗 **预训练权重**：从 [`ruvnet/wifi-densepose-pretrained`](https://huggingface.co/ruvnet/wifi-densepose-pretrained) 下载——一条命令的安装方式见下方[加载预训练模型](#loading-the-pretrained-model)。

<details>
<summary><strong>快速开始选项</strong> —— Docker、ESP32-S3/C6、Cognitum Seed 与 Python</summary>

```bash
# Option 1: Docker (simulated data, no hardware needed)
docker pull ruvnet/wifi-densepose:latest
export RUVIEW_API_TOKEN=$(openssl rand -hex 32)   # required; the container exits 64 without it
docker run -p 127.0.0.1:3000:3000 -e RUVIEW_API_TOKEN ruvnet/wifi-densepose:latest
# Open http://localhost:3000
# ESP32 nodes in Docker also need a UDP source guard (RUVIEW_UDP_ALLOW);
# see docs/user-guide.md "Receiving ESP32 frames in Docker".

# Option 2a: Live sensing with ESP32-S3 hardware ($9)
# Flash firmware, provision WiFi, and start sensing:
python -m esptool --chip esp32s3 --port COM9 --baud 460800 \
  write_flash 0x0 bootloader.bin 0x8000 partition-table.bin \
  0xf000 ota_data_initial.bin 0x20000 esp32-csi-node.bin
python firmware/esp32-csi-node/provision.py --port COM9 \
  --ssid "YourWiFi" --password "secret" --target-ip 192.168.1.20

# Option 2b: WiFi 6 + 802.15.4 research sensing with ESP32-C6 ($6-10, ADR-110)
# Same csi-node firmware compiled for the C6 target — picks up the C6
# overlay (sdkconfig.defaults.esp32c6) automatically.
cd firmware/esp32-csi-node
idf.py set-target esp32c6 && idf.py build
idf.py -p COM6 flash
# C6 boot extras (vs S3): HE-LTF subcarrier tagging in ADR-018 bytes 18-19,
#   802.15.4 mesh time-sync on channel 15, TWT setup when the AP supports it,
#   opt-in LP-core wake-on-motion for ~5 µA battery seed nodes.
# v0.6.7 adds: real LP-core RISC-V motion-gate program (debounce + motion
#   counter) and a Wi-Fi 6 soft-AP with TWT Responder so two C6 boards can
#   benchmark real iTWT without buying an 11ax router. Both default off,
#   flip CONFIG_C6_{LP_CORE,SOFTAP_HE}_ENABLE to turn them on.

# Option 3: Full system with Cognitum Seed ($140)
# ESP32 streams CSI → bridge forwards to Seed for persistent storage + kNN + witness chain
node scripts/rf-scan.js --port 5006           # Live RF room scan
node scripts/snn-csi-processor.js --port 5006  # SNN real-time learning
node scripts/mincut-person-counter.js --port 5006  # Correct person counting

# Option 4: Python — live on PyPI (ADR-117)
pip install ruview                        # or: pip install wifi-densepose
# Both ship the same compiled PyO3 wheel (~250 KB, abi3-py310, Linux/macOS/Windows).
# Add [client] for the asyncio WebSocket + paho-mqtt clients:
pip install "ruview[client]"              # or: pip install "wifi-densepose[client]"

# from ruview import BreathingExtractor, HeartRateExtractor   # equivalent to:
# from wifi_densepose import BreathingExtractor, HeartRateExtractor
# from ruview.client import SensingClient, RuViewMqttClient
```

</details>

[![PyPI ruview](https://img.shields.io/pypi/v/ruview?label=ruview)](https://pypi.org/project/ruview/) [![PyPI wifi-densepose](https://img.shields.io/pypi/v/wifi-densepose?label=wifi-densepose)](https://pypi.org/project/wifi-densepose/)

> [!NOTE]
> **建议使用支持 CSI 的硬件。** 存在检测、生命体征、穿墙感知以及所有进阶能力都需要来自 ESP32-S3（9 美元）或研究级网卡的信道状态信息（CSI）。Docker 镜像用模拟数据运行，便于评估。消费级 WiFi 笔记本只能提供 RSSI 级别的存在检测。

> **实时 CSI 采集的硬件选项**：
>
> | 方案 | 硬件 | 成本 | 完整 CSI | 能力 |
> |--------|----------|------|----------|-------------|
> | **ESP32 + Cognitum Seed**（推荐） | ESP32-S3 + [Cognitum Seed](https://cognitum.one) | 约 140 美元 | 是 | 存在、移动、呼吸、心率、跌倒检测、多人计数、17 关键点姿态（签名 Cog 二进制——初版端侧模型，见 [模型权重：哪些是真的，哪些不是](#model-weights-whats-real-whats-not)）、105 个 Cog 目录、持久向量库、kNN 检索、见证链、MCP 代理 |
> | **ESP32 网状网络** | 3–6 块 ESP32-S3 + WiFi 路由器 | 约 54 美元 | 是 | 同上，但没有持久记忆相关功能 |
> | **ESP32-C6 研究节点**（[ADR-110](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-110-esp32-c6-firmware-extension.md)、[见证](https://github.com/ruvnet/RuView/blob/main/docs/WITNESS-LOG-110.md)、[评审指南](https://github.com/ruvnet/RuView/blob/main/docs/ADR-110-REVIEW-GUIDE.md)、[固件 v0.7.0](https://github.com/ruvnet/RuView/releases/tag/v0.7.0-esp32)） | ESP32-C6-DevKit（6–10 美元） | 约 10 美元 | 是（支持 Wi-Fi 6） | 双目标 CSI，**实测 ESP-NOW 同步匹配率 99.56%**，并在 IDF 5.5.2 上实测到 HE-LTF 采集。TWT 与约 5 µA 运行仍待硬件验证。 |
> | **研究级网卡** | Intel 5300 / Atheros AR9580 | 约 50–100 美元 | 是 | 3×3 MIMO 的完整 CSI |
> | **Qualcomm CSI 测试版**（[ADR-268](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-268-qualcomm-atheros-csi-platform.md)） | 现支持 QCA9300；QCN9074/QCN9274 为实验性 | 约 30–200 美元 | 目前为模拟器；硬件适配器受限 | Rust 的 `QCS1` 编解码、确定性回放、UDP/API 集成；现代 ath11k/ath12k 平台不宣称可公开导出 CSI |
> | **厂商 provider 测试版**（[ADR-270](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-270-vendor-rf-sensing-integration-program.md)） | Origin、Plume、Mist、NETGEAR、Electric Imp、RF Solutions、Luma、Nest、Linksys、Wifigarden | 不等 | 取决于厂商能力 | 有界的 Rust 适配器与确定性夹具；仅遥测、仅网络、不支持这三种状态不能冒充 CSI |
> | **任意 WiFi** | Windows、macOS 或 Linux 笔记本 | 0 美元 | 否 | 仅 RSSI：粗粒度存在与移动（见[教程 #36](https://github.com/ruvnet/RuView/issues/36)） |
>
> 没有硬件？用确定性参考信号验证信号处理流水线：`python archive/v1/data/proof/verify.py`
>
---


  <a href="https://ruvnet.github.io/RuView/">
    <img src="https://raw.githubusercontent.com/ruvnet/RuView/main/assets/v2-screen.png" alt="WiFi DensePose —— 带设置引导的实时姿态检测" width="800">
  </a>
  <br>
  <em>从 WiFi CSI 信号还原的实时姿态骨架——无摄像头、无穿戴设备（演示用可视化；纯 CSI 的单 ESP32 17 关键点模型仍是初版——见 <a href="#model-weights-whats-real-whats-not">模型权重：哪些是真的，哪些不是</a>）</em>
  <br><br>
  <a href="https://ruvnet.github.io/RuView/"><strong>▶ 实时观测台演示</strong></a>
  &nbsp;|&nbsp;
  <a href="https://ruvnet.github.io/RuView/pose-fusion.html"><strong>▶ 双模态姿态融合演示</strong></a>
  &nbsp;|&nbsp;
  <a href="https://ruvnet.github.io/RuView/pointcloud/"><strong>▶ 实时 3D 点云</strong></a>
  &nbsp;|&nbsp;
  <a href="https://ruvnet.github.io/RuView/three.js/"><strong>▶ three.js 演示（5 个）</strong></a>

> [服务端](#-quick-start)对于可视化与聚合是可选的——ESP32 可[独立运行](#esp32-s3-hardware-pipeline)，完成存在检测、生命体征与跌倒告警。
>
> **实时 ESP32 流水线**：连接一块 ESP32-S3 节点 → 运行[感知服务端](#sensing-server) → 打开[姿态融合演示](https://ruvnet.github.io/RuView/pose-fusion.html)，即可看到实时双模态姿态估计（网络摄像头 + WiFi CSI）。见 [ADR-059](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-059-live-esp32-csi-pipeline.md)。（在这个双模态演示里，摄像头提供的是真值姿态；纯 CSI 的端侧 17 关键点模型仍是初版——见 [模型权重：哪些是真的，哪些不是](#model-weights-whats-real-whats-not)。）
>
> **three.js 场景库**在 [`/three.js/`](https://ruvnet.github.io/RuView/three.js/)——五个逐步增强的 ADR-097 演示：helpers、电影感、GLTF 蒙皮、FBX 蒙皮，以及由 ESP32 CSI 驱动的实时 MediaPipe→Mixamo 重定向流。第 04 与 05 个演示需要本地 Mixamo 的 `X Bot.fbx`（许可边界，未随仓库分发）。


## 🤗 Hugging Face 上的预训练模型

预训练 CSI 权重位于 [`ruvnet/wifi-densepose-pretrained`](https://huggingface.co/ruvnet/wifi-densepose-pretrained)——在 60K 帧 / 610K 对比三元组上训练 12.2M 步，**留出集时序三元组准确率 82.3%**（原始指标 66.4%；早先「100% 存在检测」的数字是在单类别录音上测的，已撤回），4 位量化版仅 8 KB。该发布包含一个产出 128 维嵌入的对比式 **CSI 编码器**（M4 Pro 上 164,183 嵌入/秒）和一个**存在检测头**。另附每节点 LoRA 适配器，用于按环境微调。

```bash
# Download the model bundle
pip install huggingface_hub
huggingface-cli download ruvnet/wifi-densepose-pretrained --local-dir models/wifi-densepose-pretrained
```

**哪些今天就能用，哪些还等着接线：**

| 使用方 | 使用的格式 | 状态 |
|----------|-------------|--------|
| Python 训练 / 评估 / 提嵌入 | `model.safetensors` | ⚠️ 已发布文件的头部被 NUL 填充，参考实现 `safetensors.torch.load_file` 会拒绝加载（issue [#1522](https://github.com/ruvnet/RuView/issues/1522)）——待重新上传修正版。同仓库的 `csi-embed-v2.safetensors` 不受影响，可正常加载。 |
| 检视 / 重新导出 bundle | `model.rvf.jsonl`（逐行 JSON） | ✅ 可用——纯 JSONL |
| 感知服务端 `--model <PATH>` 参数 | 原生 RVF、`model.safetensors` 或 `model.rvf.jsonl` | ✅ 原生 RVF 直接加载；safetensors 与 JSONL 在内存中自动转换 |

**加载器范围：** `--model` 现在接受原生 RVF，并自动转换已发布的 safetensors 或 JSONL。量化的 `model-q*.bin` 文件仍需配套的读取器；而且加载权重并不会一并提供匹配的姿态解码器架构，也不代表端到端姿态精度成立。

**量化选项**（都在 HF 仓库里）：`model-q2.bin`（4 KB）· `model-q4.bin` ⭐ 推荐（8 KB）· `model-q8.bin`（16 KB）· `model.safetensors` 完整版（48 KB）

另一个独立的 **17 关键点姿态估计模型**已发布在 [`ruvnet/wifi-densepose-mmfi-pose`](https://huggingface.co/ruvnet/wifi-densepose-mmfi-pose)——MM-Fi 上 **torso-PCK@20 82.69%**（单模型）/ **83.59%**（3 模型集成 + TTA），在匹配的 `random_split` 协议上超过此前公开发表的 SOTA：MultiFormer（72.25%）与 CSI2Pose（68.41%）。详见下方 **结果与证明**。

### 结果与证明

[![RuView 视觉指南：header-evidence](https://raw.githubusercontent.com/ruvnet/RuView/main/assets/readme/header-evidence-spatial-v4.svg)](https://github.com/ruvnet/RuView/blob/main/docs/benchmarks/pose-estimation-cog.md)

查看实测基准、见证记录与一条命令的可复现性检查。

<details>
<summary><strong>查看基准与证明细节</strong></summary>

| 内容 | 位置 | 数字 |
|------|-------|---------|
| **MM-Fi 姿态模型（SOTA）** | [`ruvnet/wifi-densepose-mmfi-pose`](https://huggingface.co/ruvnet/wifi-densepose-mmfi-pose) | torso-PCK@20 82.69%（单模型）· 83.59%（集成 + TTA）· 75K 参数微型版 74.30% |
| **AetherArena 基准 Space** | [`ruvnet/aether-arena`](https://huggingface.co/spaces/ruvnet/aether-arena) | 可自我校正、可审计的 MM-Fi 榜单 |
| **完整 MM-Fi 研究（诚实的全貌）** | [`docs/benchmarks/mmfi-wifi-sensing-study.md`](https://github.com/ruvnet/RuView/blob/main/docs/benchmarks/mmfi-wifi-sensing-study.md) | 姿态 + 动作；零样本跨受试者约 64%，有标注的室内校准后 → 72.2% |
| **效率前沿** | [`docs/benchmarks/wifi-pose-efficiency-frontier.md`](https://github.com/ruvnet/RuView/blob/main/docs/benchmarks/wifi-pose-efficiency-frontier.md) | 在约 37 KB 的 int4 模型里跑出超过 SOTA 的 MM-Fi 姿态；尚未确立与实机 ESP32 的兼容性 |
| **预训练编码器** | [`ruvnet/wifi-densepose-pretrained`](https://huggingface.co/ruvnet/wifi-densepose-pretrained) | 留出集时序三元组 82.3%，int4 8 KB |
| **可复现证明（信任急停开关）** | [`archive/v1/data/proof/verify.py`](https://github.com/ruvnet/RuView/blob/main/archive/v1/data/proof/verify.py) + [`expected_features.sha256`](https://github.com/ruvnet/RuView/blob/main/archive/v1/data/proof/expected_features.sha256) | 一条命令确定性重放整条流水线（比对输出与已发布哈希的 SHA-256） |
| **基准证明 ADR** | [ADR-168](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-168-benchmark-proof.md) | 这些数字是如何产生与验证的 |
| **见证存证** | [`docs/WITNESS-LOG-028.md`](https://github.com/ruvnet/RuView/blob/main/docs/WITNESS-LOG-028.md) | 33 行能力存证矩阵，逐条声明附证据 |

```bash
# Reproduce the deterministic pipeline proof yourself (must print VERDICT: PASS):
python archive/v1/data/proof/verify.py
```

相关追踪：[#509](https://github.com/ruvnet/RuView/issues/509)；摄像头监督微调路径见 [ADR-079](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-079-camera-ground-truth-training.md) 的 P7–P9 阶段。

</details>

<a id="model-weights-whats-real-whats-not"></a>
### 模型权重：哪些是真的，哪些不是

查看哪些 checkpoint 已验证、哪些是实验性的、哪些只有架构。

<details>
<summary><strong>查看模型成熟度细节</strong></summary>

在本仓库里，「WiFi → 姿态」指的是三件不同的事，成熟度也分三档。请看标签，别只看标题（[ADR-187](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-187-archive-v1-deprecation-honest-labeling.md)）：

| 档次 | Checkpoint | 诚实的现状 |
|------|---------------|---------------|
| **真实且已验证** | [`ruvnet/wifi-densepose-pretrained`](https://huggingface.co/ruvnet/wifi-densepose-pretrained)（CSI 编码器 + 存在头）· [`ruvnet/wifi-densepose-mmfi-pose`](https://huggingface.co/ruvnet/wifi-densepose-mmfi-pose)（17 关键点姿态）· `cog-person-count/count_v1` | **已实测 / 已发表。** 存在检测 = 留出集时序三元组准确率 82.3%（旧的「100% 存在检测」已撤回）；MM-Fi 姿态 = `random_split` 协议上 torso-PCK@20 82.69%。这些是项目今天能为之背书的那组姿态/存在数字。 |
| **真实但偏弱（已诚实标注）** | 已提交的 `v2/crates/cog-pose-estimation/cog/artifacts/pose_v1.safetensors` | 初版端侧模型。在 217 个样本的留出集上 **PCK@20 = 3.0% / PCK@50 = 18.5%**——**低于 ADR-079 的 ≥ 35% 目标。** 只学到粗粒度结构（`r_hip` PCK@50 为 77%）；末端与面部关节接近随机。它在 `cog-pose-estimation/src/inference.rs` 里的运行时路径仍是一个返回 `confidence=0` 的居中骨架**桩实现**——权重尚未接入。完整披露见 [cog README](https://github.com/ruvnet/RuView/blob/main/v2/crates/cog-pose-estimation/cog/README.md)。 |
| **只有架构，没有权重** | `archive/v1` 的 `DensePoseHead` | 随机 `kaiming_normal_` 初始化，**没有任何形式的 checkpoint**（`archive/v1/` 下零个 `.pth`/`.onnx`/`.safetensors` 文件）。已弃用并被取代——见 [`archive/v1/DEPRECATED.md`](https://github.com/ruvnet/RuView/blob/main/archive/v1/DEPRECATED.md)。不要指望它输出真实姿态。 |

**关于 ESP32-SISO 那个问题（[#509](https://github.com/ruvnet/RuView/issues/509)）：** 单天线、56 子载波、20 帧窗口的 CSI 流，*并不*携带多天线网卡研究所依赖的细粒度空间信息——上面那些 Cog 测量已经显示末端/面部关节接近随机。项目今天能为之背书的可交付姿态精度，是 **MM-Fi 基准数字**，不是单个 ESP32 的实机数字。通往第一个*可复现*端侧基线的路径（PCK@20 ≥ 35%）记录在 [ADR-079](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-079-camera-ground-truth-training.md) / [#645](https://github.com/ruvnet/RuView/issues/645)——在该基线测出来之前，宣传实机单 ESP32 的 17 关键点功能时必须带上「初版、未达标、运行时桩实现」这一限定。

</details>

<a id="-edge-module-catalog"></a>
## 🧩 边缘模块目录

[![RuView visual guide: header-edge](https://raw.githubusercontent.com/ruvnet/RuView/main/assets/readme/header-edge-spatial-v4.svg)](https://github.com/ruvnet/RuView/blob/main/firmware/esp32-csi-node/README.md)

添加用于健康、安全、建筑、工业、研究、AI 等场景的签名模块。

<details>
<summary><strong>浏览完整的边缘模块目录</strong></summary>

在 [seed.cognitum.one/store](https://seed.cognitum.one/store) 或你的主机上的 `http://<appliance>:9000/cogs` 浏览并安装模块。每个模块都是一个运行在感知栈旁边的小型签名二进制文件。主机会通过空中升级（OTA）更新目录，并在安装前校验每个模块（[ADR-100](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-100-cog-packaging-specification.md)、[ADR-102](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-102-edge-module-registry.md)）。

### 🫀 健康 &mdash; <sub>14 个模块</sub>

| ID | 功能 | 大小 | 难度 |
|----|--------------|-----:|:----------:|
| `air-quality-index` | 结合 CO2 与颗粒物传感器跟踪室内空气质量 | 8 KB | 简单 |
| `baby-cry` | 用于婴儿房／婴幼儿监护的持续中频段能量检测器。仅音频，无摄像头。 | 451 KB | 简单 |
| `breathing-sync` | 检测两人呼吸是否同步 | 10 KB | 困难 |
| `cardiac-arrhythmia` | 识别不规则心跳与异常心律 | 8 KB | 困难 |
| `cough-detect` | 声学瞬态 + 频谱咳嗽检测器，带 30 秒聚类聚合。呼吸系统疾病的预警信号。 | 451 KB | 简单 |
| `dream-stage` | 跟踪你的睡眠分期——浅睡、深睡与做梦 | 14 KB | 困难 |
| `fall-detect` | 基于环境特征流（ESP32 运动／麦克风）的两阶段冲击 + 静止跌倒检测器。可选 ruview 模式用于基于 CSI 的姿态增强。 | 402 KB | 简单 |
| `gait-analysis` | 检测步态问题并评估跌倒风险 | 12 KB | 困难 |
| `health-monitor` | 非接触式心率、呼吸、睡眠与跌倒告警 | 30 KB | 中等 |
| `respiratory-distress` | 呼吸变得费力或急促到危险程度时告警 | 10 KB | 困难 |
| `seizure-detect` | 识别癫痫发作并立即发送告警 | 10 KB | 困难 |
| `sleep-apnea` | 检测睡眠中呼吸暂停 | 4 KB | 简单 |
| `snore-monitor` | 周期性低频段能量跟踪器，用于睡眠质量／呼吸暂停风险趋势分析。sleep-apnea 模块的配套组件。 | 451 KB | 简单 |
| `vital-trend` | 跟踪数周内的呼吸与心率趋势 | 6 KB | 中等 |

### 🔒 安全 &mdash; <sub>14 个模块</sub>

| ID | 功能 | 大小 | 难度 |
|----|--------------|-----:|:----------:|
| `audit-logger` | 为合规记录每个操作——防篡改日志 | 8 KB | 简单 |
| `behavioral-profiler` | 学习正常行为并标记任何异常 | 12 KB | 困难 |
| `fleet-auth` | 在所有 seed 上管理设备证书与访问权限 | 12 KB | 中等 |
| `glass-break` | 两阶段爆响 + 碎裂声学检测器。可将玻璃破碎声与普通脉冲噪声区分开。 | 451 KB | 简单 |
| `gunshot-detect` | 饱和峰值 + 指数衰减声学检测器，可选 ruview CSI 运动骤降增强。 | 451 KB | 简单 |
| `intrusion` | 未授权人员进入房间时告警 | 6 KB | 中等 |
| `intrusion-detect-ml` | 使用机器学习检测网络攻击 | 14 KB | 困难 |
| `loitering` | 有人在某一位置停留过久时告警 | 3 KB | 简单 |
| `network-firewall` | 按模块阻断未授权的网络访问 | 6 KB | 简单 |
| `panic-motion` | 检测突发的惊慌或失常动作 | 6 KB | 中等 |
| `perimeter-breach` | 防护多个区域并显示进入方向 | 10 KB | 中等 |
| `prompt-shield` | 阻断针对 seed 的信号重放与注入攻击 | 10 KB | 中等 |
| `tailgating` | 捕捉尾随持卡人进入的行为 | 6 KB | 中等 |
| `weapon-detect` | 检测人身上藏匿的金属物体 | 8 KB | 困难 |

### 🏢 建筑 &mdash; <sub>11 个模块</sub>

| ID | 功能 | 大小 | 难度 |
|----|--------------|-----:|:----------:|
| `beehive-monitor` | 蜂箱状态声学分类器。通过嗡鸣频段能量 + 混沌度 + 蜂王鸣叫自相关，识别健康／混乱／失王／分蜂／盗蜂状态。 | 451 KB | 简单 |
| `elevator-count` | 统计电梯内人数 | 8 KB | 中等 |
| `energy-audit` | 学习你的作息并减少能源浪费 | 6 KB | 中等 |
| `frost-warning` | 通过温度趋势 + 露点差门限提前 6 小时预测霜冻。适用于大田／果园农业。 | 451 KB | 简单 |
| `hvac-presence` | 有人到达时开启供暖与制冷 | 3 KB | 简单 |
| `lighting-zones` | 随人员在各房间之间移动开关灯光 | 4 KB | 简单 |
| `meeting-room` | 显示会议室是否空闲或被占用 | 5 KB | 简单 |
| `occupancy-zones` | 穿墙统计各房间人数 | 8 KB | 中等 |
| `predictive-maintenance` | 用于旋转设备的振动谐波分析器。跟踪 F1 / 2×F1 / 高阶 / 边带能量，评估劣化严重程度。 | 451 KB | 简单 |
| `smoke-fire` | 多信号烟雾与火灾检测器。融合声学噼啪声、热漂移代理指标，以及可选的 ruview CSI 羽流特征。不能替代规范要求的 UL 认证烟雾报警器。 | 451 KB | 简单 |
| `water-leak` | 持续低幅嘶声 + 周期性滴漏声学检测器，带多分钟持续性门限。两阶段：可能 → 确认。 | 451 KB | 简单 |

### 🛍️ 零售 &mdash; <sub>7 个模块</sub>

| ID | 功能 | 大小 | 难度 |
|----|--------------|-----:|:----------:|
| `customer-flow` | 统计每个出入口的进出客流 | 8 KB | 中等 |
| `dwell-heatmap` | 展示顾客停留时间最长的区域 | 6 KB | 中等 |
| `package-detect` | 用于门廊／装卸区包裹到达与离开的持续 CSI 偏移检测器。需要 ESP32 CSI ruview 输入。 | 451 KB | 简单 |
| `parking-occupancy` | 通过 ESP32 CSI 子载波幅度偏移检测分区停车占用。跟踪使用率与每小时周转率。需要 ruview。 | 451 KB | 简单 |
| `queue-length` | 估算排队长度与等待时间 | 6 KB | 中等 |
| `shelf-engagement` | 检测顾客与商品的互动 | 6 KB | 中等 |
| `table-turnover` | 跟踪餐厅桌位空闲或占用状态 | 4 KB | 简单 |

### 🏭 工业 &mdash; <sub>7 个模块</sub>

| ID | 功能 | 大小 | 难度 |
|----|--------------|-----:|:----------:|
| `clean-room` | 在受控环境中强制执行人数上限 | 4 KB | 简单 |
| `confined-space` | 为狭小空间内的工作人员提供安全监测 | 5 KB | 中等 |
| `forklift-proximity` | 叉车过于靠近工人时告警 | 10 KB | 困难 |
| `livestock-monitor` | 监测动物的应激、逃逸或患病情况 | 6 KB | 中等 |
| `ppe-compliance` | 模块组合层：当 ruview-densepose 在受限区域检测到人员存在，却缺少配套的 PPE-camera-cog 确认向量时告警。 | 387 KB | 简单 |
| `slip-fall-zone` | 跌倒前风险检测器。当运动方差下降、泼溅声以及可选的谨慎步态 CSI 均指示滑倒风险升高时触发。 | 451 KB | 简单 |
| `structural-vibration` | 检测建筑或机械中的危险振动 | 8 KB | 困难 |

### 🔬 研究 &mdash; <sub>12 个模块</sub>

| ID | 功能 | 大小 | 难度 |
|----|--------------|-----:|:----------:|
| `emotion-detect` | 从肢体语言与呼吸判断压力与平静状态 | 10 KB | 困难 |
| `energy-harvester` | 为离网部署的 seed 优化太阳能与电池 | 6 KB | 中等 |
| `gesture-language` | 实时识别手语手势 | 12 KB | 困难 |
| `ghost-hunter` | 寻找无法解释的环境异常——纯属娱乐 | 10 KB | 困难 |
| `happiness-score` | 从运动与情绪信号估算幸福度 | 8 KB | 中等 |
| `hyperbolic-space` | 将数据映射到弯曲空间以处理树状结构 | 12 KB | 困难 |
| `music-conductor` | 解读指挥家的手势以获取速度与力度 | 12 KB | 困难 |
| `plant-growth` | 跟踪植物生长速率与昼夜周期 | 8 KB | 中等 |
| `rain-detect` | 检测降雨的开始、停止及强度 | 6 KB | 中等 |
| `ruview-densepose` | 通过 WiFi 进行全身姿态跟踪——无需摄像头 | 50 KB | 困难 |
| `sound-classifier` | 识别玻璃破碎、警报或婴儿啼哭等声音 | 16 KB | 困难 |
| `time-crystal` | 探索重复时间模式的对称性 | 12 KB | 困难 |

### 🤖 AI &mdash; <sub>15 个模块</sub>

| ID | 功能 | 大小 | 难度 |
|----|--------------|-----:|:----------:|
| `anomaly-attractor` | 学习何为正常，并捕获任何异常 | 10 KB | 困难 |
| `cognitive-pipeline` | FastGRNN 异常门控 + SmolLM2 稀疏 LLM 推理，用于 Pi Zero 2W 上的端侧认知事件 | 320 KB | 困难 |
| `dtw-gesture-learn` | 通过示例示教自定义手势 | 14 KB | 中等 |
| `ewc-lifelong` | 学习新知识而不遗忘旧内容 | 8 KB | 困难 |
| `federated-learning` | 跨 seed 训练 AI，无需共享原始数据 | 18 KB | 困难 |
| `goap-autonomy` | 自主规划并执行目标 | 14 KB | 困难 |
| `meta-adapt` | 自动调优以获得最佳性能 | 10 KB | 困难 |
| `micro-hnsw` | 端侧快速指纹匹配与分类 | 12 KB | 中等 |
| `neural-trader` | 从实时数据中识别市场模式与趋势 | 20 KB | 困难 |
| `pagerank-influence` | 找出群体中最具影响力的人 | 12 KB | 中等 |
| `pattern-sequence` | 检测日常规律与重复习惯 | 10 KB | 中等 |
| `rag-local` | 使用 AI 检索你的文档——在 seed 上运行 | 14 KB | 中等 |
| `spiking-tracker` | 类脑跟踪器，可在微型硬件上运行 | 16 KB | 困难 |
| `temporal-logic` | 在实时事件流上强制执行安全规则 | 12 KB | 困难 |
| `time-series-forecast` | 使用历史模式预测传感器趋势 | 12 KB | 中等 |

### 🐝 集群 &mdash; <sub>11 个模块</sub>

| ID | 功能 | 大小 | 难度 |
|----|--------------|-----:|:----------:|
| `swarm-backup-restore` | 自动将数据备份到其他 seed——一键恢复 | 8 KB | 简单 |
| `swarm-cluster-monitor` | 每个 seed 健康与状态的实时仪表板 | 6 KB | 简单 |
| `swarm-consensus` | 各 seed 在共同执行关键变更前先投票 | 16 KB | 困难 |
| `swarm-delta-sync` | 在 seed 之间自动同步数据——仅发送变更 | 8 KB | 中等 |
| `swarm-deploy` | 一次性在所有 seed 上安装或移除模块 | 10 KB | 中等 |
| `swarm-distributed-store` | 将数据分散到多个 seed 并同时检索全部 | 14 KB | 困难 |
| `swarm-edge-orchestrator` | 从一处管理所有 ESP32 传感器节点 | 14 KB | 困难 |
| `swarm-load-balancer` | 将查询分摊到各 seed，避免单个过载 | 10 KB | 中等 |
| `swarm-mesh-manager` | 发现、连接并监测网络中的所有 seed | 12 KB | 简单 |
| `swarm-mqtt-bridge` | 通过 MQTT 消息在各 seed 间共享事件 | 6 KB | 简单 |
| `swarm-witness-federation` | 在 seed 之间共享防篡改审计记录 | 12 KB | 困难 |

### 📡 信号 &mdash; <sub>6 个模块</sub>

| ID | 功能 | 大小 | 难度 |
|----|--------------|-----:|:----------:|
| `coherence-gate` | 滤除噪声信号，保留干净信号 | 8 KB | 中等 |
| `flash-attention` | 将感知聚焦到特定区域以提高精度 | 12 KB | 中等 |
| `optimal-transport` | 使用形状感知的信号比较来度量运动 | 12 KB | 困难 |
| `person-matching` | 区分同一房间中的多个人 | 18 KB | 困难 |
| `sparse-recovery` | 从部分读数恢复缺失的信号数据 | 16 KB | 困难 |
| `temporal-compress` | 压缩旧数据以节省内存而不丢失语义 | 14 KB | 中等 |

### 🌐 网络 &mdash; <sub>1 个模块</sub>

| ID | 功能 | 大小 | 难度 |
|----|--------------|-----:|:----------:|
| `tailscale` | 通过私有 WireGuard 网络（Tailscale）从任意位置访问 seed。用户态模式——无需 root。 | 700 KB | 中等 |

### 🛠️ 开发者 &mdash; <sub>7 个模块</sub>

| ID | 功能 | 大小 | 难度 |
|----|--------------|-----:|:----------:|
| `adversarial` | 检测被篡改或伪造的传感器信号 | 4 KB | 简单 |
| `coherence` | 跨多个通道监测信号质量 | 4 KB | 简单 |
| `gesture` | 模块的核心手势识别基础组件 | 6 KB | 中等 |
| `interference-search` | 同时搜索多种可能性以快速得到答案 | 14 KB | 困难 |
| `psycho-symbolic` | 以多种风格在知识图谱上进行推理 | 16 KB | 困难 |
| `quantum-coherence` | 面向高级信号状态的量子启发模型 | 16 KB | 困难 |
| `self-healing-mesh` | 即使节点掉线也能保持传感器网状网络运行 | 14 KB | 困难 |

> ℹ️ 构建你自己的模块：打包规范见 [ADR-100](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-100-cog-packaging-specification.md)。本仓库交付到目录的首个模块位于 [v2/crates/cog-pose-estimation/](https://github.com/ruvnet/RuView/blob/main/v2/crates/cog-pose-estimation/)（17 关键点 WiFi 姿态，[ADR-101](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-101-pose-estimation-cog.md)）。

</details>




## 🔬 工作原理

[![RuView 视觉指南：overview](https://raw.githubusercontent.com/ruvnet/RuView/main/assets/readme/overview-spatial-v4.svg)](https://github.com/ruvnet/RuView/blob/main/docs/user-guide.md)

WiFi 路由器用无线电波充满每个房间。当人移动——甚至只是呼吸——这些波就会以不同方式散射。WiFi DensePose 读取这种散射模式，重建出发生了什么：

```
WiFi Router → radio waves pass through room → hit human body → scatter
    ↓
ESP32 mesh (4-6 nodes) captures CSI on channels 1/6/11 via TDM protocol
    ↓
Multi-Band Fusion: 3 channels × 56 subcarriers = 168 virtual subcarriers per link
    ↓
Multistatic Fusion: N×(N-1) links → attention-weighted cross-viewpoint embedding
    ↓
Coherence Gate: accept/reject measurements → stable for days without tuning
    ↓
Signal Processing: Hampel, SpotFi, Fresnel, BVP, spectrogram → clean features
    ↓
AI Backbone (RuVector): attention, graph algorithms, compression, field model
    ↓
Signal-Line Protocol (CRV): 6-stage gestalt → sensory → topology → coherence → search → model
    ↓
Neural Network: processed signals → 17 body keypoints + vital signs + room model
    ↓
Output: real-time pose, breathing, heart rate, room fingerprint, drift alerts
```

[自学习系统（ADR-024）](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-024-contrastive-csi-embedding-model.md)提供了无摄像头的表征学习组件。跨房间姿态仍是一个独立的、受数据制约的问题：[MERIDIAN（ADR-027）](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-027-cross-environment-domain-generalization.md)目前是**提案**状态，而实测校准参考需要带标注的 CSI/关键点成对数据以及针对具体模型的适配器。见[模型与采集兼容性边界](https://github.com/ruvnet/RuView/blob/main/docs/user-guide.md#model-and-capture-compatibility)。

---

## 🏢 使用场景与应用

> **安全边界：** 这些属于研究与原型应用，并非医疗器械、应急系统或通过安全认证的控制装置。
> 生命体征与姿态输出在实际投入使用前，必须在完全相同的硬件、房间、受试者与故障条件下经过
> 独立验证。

WiFi 感知在任何存在 WiFi 的地方都能工作。多数情况下无需新增硬件——只需在现有接入点上部署软件，或加装一块 8 美元的 ESP32 扩展板。由于不使用摄像头，此类部署在设计上即规避了隐私法规（GDPR 视频、HIPAA 影像）的约束。

**扩展能力：** 每个 AP 可区分约 3-5 人（56 个子载波）。多 AP 呈线性叠加——由 4 个 AP 组成的零售 mesh 可覆盖约 15-20 人。软件层面没有硬性上限；实际天花板取决于信号物理特性。

| | WiFi 感知的优势 | 传统替代方案 |
|---|----------------------|----------------------|
| 🔒 | **无视频，不受 GDPR/HIPAA 影像规则约束** | 摄像头需要同意书、告知标识和数据留存策略 |
| 🧱 | **可穿透墙体、货架与碎屑** | 摄像头需要每个房间内视线直达 |
| 🌙 | **完全黑暗环境可用** | 摄像头需要红外或可见光 |
| 💰 | **每区域 0-8 美元**（复用现有 WiFi 或 ESP32） | 摄像头系统：每区域 200-2000 美元 |
| 🔌 | **WiFi 已在各处部署** | PIR/雷达传感器需要为每个房间重新布线 |

<details>
<summary><strong>🏥 日常场景</strong> — 医疗、零售、办公、酒店（通用 WiFi）</summary>

| 使用场景 | 功能 | 硬件 | 关键指标 | 边缘模块 |
|----------|-------------|----------|------------|-------------|
| **养老护理 / 辅助生活** | 跌倒检测、夜间活动监测、睡眠期间呼吸率监测——无需佩戴设备，不存在依从性问题 | 每房间 1 块 ESP32-S3（8 美元） | 跌倒告警 <2s | [睡眠呼吸暂停](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/medical.md)、[步态分析](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/medical.md) |
| **医院患者监护** | 为非重症床位提供连续呼吸率 + 心率监测，无需有线传感器；出现异常时提醒护士 | 每病区 1-2 个 AP | 呼吸：6-30 BPM | [呼吸窘迫](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/medical.md)、[心律失常](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/medical.md) |
| **急诊分诊** | 自动统计占用人数 + 估算等待时间；在候诊区识别患者窘迫状态（呼吸异常） | 现有医院 WiFi | 占用准确率 >95% | [排队长度](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/retail.md)、[恐慌动作](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/security.md) |
| **零售占用与人流** | 实时人流、分区停留时长、排队长度——无摄像头、无需用户主动授权、符合 GDPR | 现有门店 WiFi + 1 块 ESP32 | 停留定位精度约 1m | [顾客动线](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/retail.md)、[停留热力图](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/retail.md) |
| **办公空间利用** | 哪些工位/房间真正被占用、会议室爽约情况、基于真实存在的 HVAC 优化 | 现有企业 WiFi | 存在检测延迟 <1s | [会议室](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/building.md)、[HVAC 存在感知](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/building.md) |
| **酒店与住宿业** | 无需门磁的房间占用判断、迷你吧/卫生间使用模式、空房节能 | 现有酒店 WiFi | HVAC 节能 15-30% | [能耗审计](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/building.md)、[照明分区](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/building.md) |
| **餐厅与餐饮服务** | 翻台率跟踪、后厨人员存在感知、卫生间占用显示屏——就餐区不安装摄像头 | 现有 WiFi | 排队等待 ±30s | [翻台率](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/retail.md)、[排队长度](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/retail.md) |
| **停车楼** | 楼梯间和电梯等摄像头盲区的人体存在检测；有人长时间逗留时触发安防告警 | 现有 WiFi | 可穿透混凝土墙 | [徘徊检测](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/security.md)、[电梯计数](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/building.md) |

</details>

<details>
<summary><strong>🏟️ 专用场景</strong> — 活动、健身、教育、市政（支持 CSI 的硬件）</summary>

| 使用场景 | 功能 | 硬件 | 关键指标 | 边缘模块 |
|----------|-------------|----------|------------|-------------|
| **智能家居自动化** | 房间级存在触发（灯光、HVAC、音乐），可穿透墙体——无盲区、无运动传感器超时问题 | 2-3 个 ESP32-S3 节点（24 美元） | 穿墙距离约 5m | [HVAC 存在感知](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/building.md)、[照明分区](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/building.md) |
| **健身与运动研究** | 无需可穿戴设备或摄像头即可探索动作与呼吸节律；可靠的姿态纠正需要经过验证的兼容姿态模型 | 3 个以上 ESP32-S3 mesh + 边缘主机 | 原型阶段；不宣称 S3 上的实时姿态精度 | [呼吸同步](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/exotic.md)、[步态分析](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/medical.md) |
| **托育与学校** | 午睡呼吸监测、操场人数统计、限制区域告警——对未成年人隐私安全 | 每区域 2-4 块 ESP32-S3 | 呼吸：±1 BPM | [睡眠呼吸暂停](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/medical.md)、[周界入侵](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/security.md) |
| **活动场馆与演唱会** | 人群密度图、通过呼吸受压缩判断踩踏风险、应急疏散流向跟踪 | 多 AP mesh（4-8 个 AP） | 每平方米密度 | [顾客动线](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/retail.md)、[恐慌动作](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/security.md) |
| **体育场与竞技场** | 分区级占用用于动态定价、餐饮人员配置、应急疏散流建模 | 企业级 AP 网格 | 每个 AP mesh 15-20 人 | [停留热力图](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/retail.md)、[排队长度](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/retail.md) |
| **宗教场所** | 无需人脸识别的出席统计——照顾隐私敏感的会众、多房间园区跟踪 | 现有 WiFi | 区域级准确率 | [电梯计数](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/building.md)、[能耗审计](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/building.md) |
| **仓储与物流** | 人员安全区、叉车接近告警、危险区域占用——可穿透货架与托盘 | 工业级 AP mesh | 告警延迟 <500ms | [叉车接近](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/industrial.md)、[受限空间](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/industrial.md) |
| **市政基础设施** | 公共卫生间占用（无法安装摄像头）、地铁站台拥挤度、紧急情况下避难所人数统计 | 市政 WiFi + ESP32 | 实时人数统计 | [顾客动线](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/retail.md)、[徘徊检测](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/security.md) |
| **博物馆与画廊** | 访客动线热力图、展品停留时长、拥堵瓶颈告警——艺术品附近不安装摄像头（闪光/盗窃风险） | 现有 WiFi | 分区停留 ±5s | [停留热力图](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/retail.md)、[货架互动](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/retail.md) |

</details>

<details>
<summary><strong>🤖 机器人与工业</strong> — 自主系统、制造业、仿人机器人的空间感知</summary>

WiFi 感知为机器人和自主系统提供空间感知层，可在 LiDAR 和摄像头失效的场景中工作——穿过粉尘、烟雾、雾气与拐角。CSI 信号场可作为"第六感"，无需视线直达即可检测环境中的人。

| 使用场景 | 功能 | 硬件 | 关键指标 | 边缘模块 |
|----------|-------------|----------|------------|-------------|
| **协作机器人安全区** | 检测协作机器人附近的人体存在——在接触前自动减速或停机，即使存在遮挡 | 每工位 2-3 块 ESP32-S3 | 存在检测延迟 <100ms | [叉车接近](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/industrial.md)、[周界入侵](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/security.md) |
| **仓库 AMR 导航** | 自主移动机器人感知盲区拐角、货架后方的人员——不受 LiDAR 遮挡影响 | 沿通道布置 ESP32 mesh | 穿透货架检测 | [叉车接近](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/industrial.md)、[徘徊检测](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/security.md) |
| **仿人机器人空间感知** | 面向社交机器人的环境人体姿态感知——无需摄像头常开即可识别手势、接近方向和个人空间 | 板载 ESP32-S3 模块 | 17 关键点姿态 | [手势语言](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/exotic.md)、[情绪识别](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/exotic.md) |
| **产线监测** | 各工位人员存在、人体工学姿态告警、班次合规人数统计——可穿透设备 | 每区域工业 AP | 姿态 + 呼吸 | [受限空间](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/industrial.md)、[步态分析](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/medical.md) |
| **施工现场安全** | 重型机械周边禁区管控、脚手架跌落检测、人员人数统计 | 加固版 ESP32 mesh | 告警 <2s，可穿透粉尘 | [恐慌动作](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/security.md)、[结构振动](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/industrial.md) |
| **农业机器人** | 在摄像头不可靠的多尘/雾天田间条件下，检测自主收割机附近的农场工人 | 防风雨 ESP32 节点 | 开阔地距离约 10m | [叉车接近](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/industrial.md)、[降雨检测](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/exotic.md) |
| **无人机降落区** | 确认降落区无人——WiFi 感知在雨、尘和弱光条件下仍可用，而下视摄像头在这些条件下失效 | 地面 ESP32 节点 | 存在检测：准确率 >95% | [周界入侵](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/security.md)、[尾随进入](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/security.md) |
| **洁净室监测** | 无摄像头的人员跟踪（摄像头风扇存在颗粒污染风险）——通过姿态检查洁净服穿着合规 | 现有洁净室 WiFi | 无颗粒排放 | [洁净室](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/industrial.md)、[牲畜监测](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/industrial.md) |

</details>

<details>
<summary><strong>🔥 极端场景</strong> — 穿墙、灾害、国防、地下</summary>

这些场景利用 WiFi 穿透固体材料的能力——混凝土、瓦砾、土壤——抵达光学或红外传感器无法到达的位置。WiFi-Mat 灾害模块（ADR-001）正是为这一层级设计。

| 使用场景 | 功能 | 硬件 | 关键指标 | 边缘模块 |
|----------|-------------|----------|------------|-------------|
| **搜救（WiFi-Mat）** | 通过呼吸特征在瓦砾/废墟中探测幸存者、START 分诊颜色分级、3D 定位 | 便携式 ESP32 mesh + 笔记本电脑 | 可穿透 30cm 混凝土 | [呼吸窘迫](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/medical.md)、[癫痫检测](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/medical.md) |
| **消防** | 进入前穿透烟雾和墙体定位被困人员；呼吸检测可远程确认生命迹象 | 车载便携 mesh | 零能见度可用 | [睡眠呼吸暂停](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/medical.md)、[恐慌动作](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/security.md) |
| **监狱与安保设施** | 牢房占用核验、窘迫检测（生命体征异常）、周界感知——无摄像头盲区 | 专用 AP 基础设施 | 7×24 生命体征 | [心律失常](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/medical.md)、[徘徊检测](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/security.md) |
| **军事 / 战术** | 穿墙人员探测、房间清剿确认、对峙距离下的人质生命体征 | 定向 WiFi + 定制固件 | 距离：穿墙 5m | [周界入侵](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/security.md)、[武器检测](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/security.md) |
| **边境与周界安防** | 检测隧道内、围栏后、车辆内的人体存在——被动感知，无主动照射暴露自身位置 | 隐蔽式 ESP32 mesh | 被动 / 隐蔽 | [周界入侵](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/security.md)、[尾随进入](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/security.md) |
| **采矿与地下** | GPS/摄像头失效的巷道内人员存在、塌方后呼吸检测、安全点人数统计 | 加固版 ESP32 mesh | 可穿透岩石/土层 | [受限空间](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/industrial.md)、[呼吸窘迫](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/medical.md) |
| **海事与海军** | 穿透钢制舱壁跟踪甲板下人员（距离有限，需要调校）、落水检测 | 船舶 WiFi + ESP32 | 穿透 1-2 层舱壁 | [结构振动](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/industrial.md)、[恐慌动作](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/security.md) |
| **野生动物研究** | 围栏或兽穴内非侵入式动物活动监测——无光污染、不造成视觉干扰 | 防风雨 ESP32 节点 | 零光辐射 | [牲畜监测](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/industrial.md)、[梦境阶段](https://github.com/ruvnet/RuView/blob/main/docs/edge-modules/exotic.md) |

</details>


---

## 🧠 自学习的 WiFi AI

[![RuView 可视化指南：header-learning](https://raw.githubusercontent.com/ruvnet/RuView/main/assets/readme/header-learning-spatial-v4.svg)](https://github.com/ruvnet/RuView/blob/main/docs/user-guide.md)

从原始 CSI 学习紧凑的房间指纹，并让模型适配每个环境。

<details>
<summary><strong>查看自学习架构与命令</strong></summary>

每个穿过房间的 WiFi 信号都会生成该空间独有的指纹。WiFi-DensePose 已经通过读取这些指纹来跟踪人员，但此前每次读取之后都会丢弃内部的"理解"。自学习的 WiFi AI 会捕获并保留这份理解，将其转为紧凑、可复用的向量——并针对每个新环境持续优化自身。

**通俗地说，它能做什么：**
- 将任意 WiFi 信号转换为一组 128 个数字的"指纹"，唯一地描述房间内正在发生的事
- 完全从原始 WiFi 数据中自主学习——不需要摄像头、不需要标注、不需要人工监督
- 仅用 WiFi 识别房间、检测入侵者并对活动分类（具名身份识别属于实验性、受数据条件限制的研究能力——见下文，并非已发布功能）
- 可运行在 8 美元的 ESP32 芯片上（整个模型仅占 55 KB 内存）
- 在一次计算中同时输出人体姿态跟踪与环境指纹

**关键能力**

| 能力 | 工作原理 | 意义 |
|------|-------------|----------------|
| **自监督学习** | 模型观察 WiFi 信号，自行学习什么算"相似"、什么算"不同"，无需任何人工标注数据 | 随处部署——插上 WiFi 传感器，等待 10 分钟即可 |
| **房间识别** | 每个房间都会产生独特的 WiFi 指纹模式 | 无需 GPS 或信标即可知道有人在哪个房间 |
| **异常检测** | 意外出现的人或事件会生成与以往任何样本都不匹配的指纹 | 自动入侵与跌倒检测成为顺带的产出 |
| **人员重识别** *(实验性，研究)* | 一个真实的逐通道相似度匹配器（Soul Signature §3.6，`wifi-densepose-bfld`）；**实测**结果：仅用 WiFi 的心搏 + 呼吸通道时，两个人*无法*区分（差距约 0.0005） | 诚实的研究能力——**不宣称具名身份识别**，且受数据条件限制，需借助决定性的 AETHER/身体共振通道完成注册。见 [#1021](https://github.com/ruvnet/RuView/issues/1021) |
| **环境适配** | MicroLoRA 适配器（每个房间 1,792 个参数）为新空间微调模型 | 用极少数据即可适配新房间——比从头重训少 93% |
| **记忆保持** | EWC++ 正则化会记住预训练阶段学到的内容 | 切换到新任务不会抹掉已有知识 |
| **难负样本挖掘** | 训练聚焦于最易混淆的样本，从而学得更快 | 同等训练数据下获得更高精度 |

**架构**

```
WiFi Signal [56 channels] → Transformer + Graph Neural Network
                                  ├→ 128-dim environment fingerprint (for search + identification)
                                  └→ 17-joint body pose (for human tracking)
```

**快速开始**

```bash
# Step 1: Learn from raw WiFi data (no labels needed)
cargo run -p wifi-densepose-sensing-server -- --pretrain --dataset data/csi/ --pretrain-epochs 50

# Step 2: Fine-tune with pose labels for full capability
cargo run -p wifi-densepose-sensing-server -- --train --dataset data/mmfi/ --epochs 100 --save-rvf model.rvf

# Step 3: Use the model — extract fingerprints from live WiFi
cargo run -p wifi-densepose-sensing-server -- --model model.rvf --embed

# Step 4: Search — find similar environments or detect anomalies
cargo run -p wifi-densepose-sensing-server -- --model model.rvf --build-index env
```

**训练模式**

| 模式 | 所需数据 | 产出 |
|------|--------------|-------------|
| 自监督 | 仅原始 WiFi 数据 | 理解 WiFi 信号结构的模型 |
| 监督 | WiFi 数据 + 人体姿态标注 | 完整姿态跟踪 + 环境指纹 |
| 跨模态 | WiFi 数据 + 摄像头视频 | 与视觉理解对齐的指纹 |

**指纹索引类型**

| 索引 | 存储内容 | 实际用途 |
|-------|---------------|----------------|
| `env_fingerprint` | 房间平均指纹 | "这是厨房还是卧室？" |
| `activity_pattern` | 活动边界 | "有人在做菜、睡觉还是在锻炼？" |
| `temporal_baseline` | 正常状态 | "这个房间刚刚发生了异常情况" |
| `person_track` | 个体运动特征 | "A 刚刚进入客厅" |

**模型规模**

| 组件 | 参数量 | 内存（ESP32 上） |
|-----------|-----------|-------------------|
| Transformer 主干 | ~28,000 | 28 KB |
| 嵌入投影头 | ~25,000 | 25 KB |
| 每房间 MicroLoRA 适配器 | ~1,800 | 2 KB |
| **合计** | **~55,000** | **55 KB**（可用 520 KB） |

该自学习系统构建在 [AI Backbone (RuVector)](#ai-backbone-ruvector) 信号处理层之上——注意力、图算法与压缩——并在其上叠加对比学习。

完整架构细节见 [`docs/adr/ADR-024-contrastive-csi-embedding-model.md`](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-024-contrastive-csi-embedding-model.md)。

</details>

---



## 🧩 Claude Code 与 Codex 插件

在 Claude Code 或 Codex 里使用仓库内置插件，完成引导式安装、感知、训练与验证。

<details>
<summary><strong>查看插件安装与命令</strong></summary>

RuView 的 [Claude Code](https://docs.anthropic.com/en/docs/claude-code) 插件与 Codex prompt 镜像覆盖：上手引导、ESP32 设置、感知应用、模型训练、进阶感知、CLI/API/WASM、毫米波雷达与见证验证。源码在 [`plugins/ruview/`](https://github.com/ruvnet/RuView/blob/main/plugins/ruview/README.md)；市场清单是 [`.claude-plugin/marketplace.json`](https://github.com/ruvnet/RuView/blob/main/.claude-plugin/marketplace.json)。

```bash
# In Claude Code — add this repo as a plugin marketplace, then install:
/plugin marketplace add ruvnet/RuView
/plugin install ruview@ruview

# Or try it for one session without installing (from a local clone of the repo):
claude --plugin-dir ./plugins/ruview

# Then, in Claude Code:
#   /ruview-start      → onboarding (Docker demo / repo build / live ESP32)
#   /ruview-flash      → build + flash ESP32 firmware
#   /ruview-provision  → provision WiFi creds, sink IP, channel/MAC, mesh slots
#   /ruview-app        → run a sensing application (presence / vitals / pose / sleep / MAT / point cloud)
#   /ruview-train      → train / evaluate / publish a model (incl. GPU on GCloud)
#   /ruview-advanced   → multistatic / tomography / cross-viewpoint / mesh-security
#   /ruview-verify     → tests + deterministic proof + witness bundle
```

**Codex（OpenAI CLI）：** `cp plugins/ruview/codex/prompts/*.md ~/.codex/prompts/` —— 七个 `/ruview-*` 命令已镜像为 Codex prompt；[`plugins/ruview/codex/AGENTS.md`](https://github.com/ruvnet/RuView/blob/main/plugins/ruview/codex/AGENTS.md) 承载项目规则。见 [`plugins/ruview/codex/README.md`](https://github.com/ruvnet/RuView/blob/main/plugins/ruview/codex/README.md)。

验证插件结构：`bash plugins/ruview/scripts/smoke.sh`。完整细节：[`plugins/ruview/README.md`](https://github.com/ruvnet/RuView/blob/main/plugins/ruview/README.md)。

**实时感知面板（Claude Code 模组）：** 同一个市场里还列有 `ruview-live`，一个 Claude Code 模组。

- 用 `/plugin install ruview-live@ruview` 安装，或运行 `npx @ruvnet/ruview@0.9.1 mod` 定位它在 npm 包内的路径。
- `/ruview` 会在对话记录旁打开一个面板，显示你的 CSI 节点与雷达，定时刷新，并附一行状态。
- 它是只读的。
- 模组属早期访问功能；如果 `/ruview` 不出现，用 `CLAUDE_CODE_ENABLE_FUNCTION_HOOKS=1` 启动 Claude Code。见 [ADR-377](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-377-ruview-live-claude-code-mod.md)。

要使用可移植的 RuView MetaHarness，请用 `npx @ruvnet/ruview@0.9.1`。快捷命令与更完整的说明见本 README 靠上方的 MetaHarness 折叠段、[`harness/ruview/`](https://github.com/ruvnet/RuView/blob/main/harness/ruview/README.md) 以及[用户指南](https://github.com/ruvnet/RuView/blob/main/docs/user-guide.md#ruview-npm-toolkit-ruvnetruview)。

</details>

---

## 📖 文档

[![RuView 视觉指南：header-docs](https://raw.githubusercontent.com/ruvnet/RuView/main/assets/readme/header-docs-spatial-v4.svg)](https://github.com/ruvnet/RuView/blob/main/docs/user-guide.md)

先读用户、构建与校准指南；需要时再展开完整参考地图。

<details>
<summary><strong>浏览全部文档</strong></summary>

| 文档 | 说明 |
|----------|-------------|
| [用户指南](https://github.com/ruvnet/RuView/blob/main/docs/user-guide.md) | 分步指南：安装、首次运行、API 用法、硬件搭建、训练 |
| [构建指南](https://github.com/ruvnet/RuView/blob/main/docs/build-guide.md) | 从源码构建（Rust 与 Python） |
| [校准与房间训练指南](https://github.com/ruvnet/RuView/blob/main/docs/calibration-guide.md) | `calibrate`/`enroll`/`train-room` 实际强制了什么：最小帧数、逐锚点质量门限、宠物/微动场景下的存在检测注意事项、空房间基线条件——依据真实代码，而不只是 ADR-135/151 |
| [信任状态与引擎错误](https://github.com/ruvnet/RuView/blob/main/docs/trust-and-engine-errors.md) | `/api/v1/status` 上的 `engine_error_count` 与 `demoted` 究竟意味着什么、确切的触发条件、当前的诊断缺口（没有按原因细分）、`WDP_GUARD_INTERVAL_US` 恢复路径，以及为什么在代码里看不出「转换过的 Hugging Face 模型」是原因 |
| [**Home Assistant + Matter 集成**](https://github.com/ruvnet/RuView/blob/main/docs/integrations/home-assistant.md) | 通过 MQTT 自动发现**接入 Home Assistant**，并**支持 Matter**（Apple Home / Google Home / Alexa / SmartThings）——完整实体目录、3 个入门 blueprint、Lovelace 仪表盘、隐私模式、阈值调优（[ADR-115](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-115-home-assistant-integration.md)）。 |
| [**BFLD —— 用于检测的波束成形反馈层**](https://github.com/ruvnet/RuView/blob/main/v2/crates/wifi-densepose-bfld/README.md) | 新的隐私受控 WiFi 感知层，测量并在结构上防止 802.11ac/ax 波束成形反馈信息造成的身份泄漏。三条由类型系统强制的不变量（原始 BFI 永不离开节点、身份嵌入只存在内存中、跨站点关联在密码学上不可能——按站点用 BLAKE3 键控哈希并每日轮换）。提供完整运维接口（`BfldPipeline`、`BfldPipelineHandle`、Soul Signature §3.6 的逐信道匹配器 `EnrolledMatcher`/`SoulMatchOracle`——实验性；具名身份受数据制约，**实测**表明仅凭 WiFi 信道无法区分），MQTT 主题路由 + HA-DISCO + 可用性 + LWT，3 个运维用 HA blueprint，两个可运行示例，eclipse-mosquitto:2 CI 服务容器。327+ 测试。[ADR-118](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-118-bfld-beamforming-feedback-layer-for-detection.md) 总纲 + 子 ADR [119](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-119-bfld-frame-format-and-wire-protocol.md)/[120](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-120-bfld-privacy-class-and-hash-rotation.md)/[121](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-121-bfld-identity-risk-scoring.md)/[122](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-122-bfld-ruview-ha-matter-exposure.md)/[123](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-123-bfld-capture-path-nexmon-and-esp32.md)。研究档案：[`docs/research/BFLD/`](https://github.com/ruvnet/RuView/blob/main/docs/research/BFLD/)（11 个文件，13,544 词）。 |
| [**SENSE-BRIDGE —— rvagent MCP 服务器**](https://github.com/ruvnet/RuView/blob/main/tools/ruview-mcp/README.md) | 双传输 MCP 服务器（`@ruvnet/rvagent`），把 RuView 感知栈桥接到 AI agent（Claude Code、Cursor、ruflo 集群）。已接入 6 个工具：`ruview.presence.now`、`ruview.vitals.get_{breathing,heart_rate,all}`、`ruview.bfld.last_scan`、`ruview.bfld.subscribe`。stdio + Streamable HTTP（`POST /mcp`、校验 Origin、bearer token 鉴权、绑定 `127.0.0.1`）。完整的 20 工具 Zod schema 桶 + 5 个 RUVIEW-POLICY 治理工具。93 个测试。[ADR-124](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-124-rvagent-mcp-ruvector-npm-integration.md)。试一下：`npx @ruvnet/rvagent stdio`。 |
| [语义原语 —— 精确率/召回率](https://github.com/ruvnet/RuView/blob/main/docs/integrations/semantic-primitives-metrics.md) | 留出成对采集集上逐原语的 F1：有人睡觉、可能遇险、房间活跃、老人久无活动异常、会议、卫生间、跌倒风险、离床、无移动、跨房间。 |
| [Claude Code / Codex 插件](https://github.com/ruvnet/RuView/blob/main/plugins/ruview/README.md) | `ruview` 插件 + 市场——技能、`/ruview-*` 命令、agent 与 Codex prompt 镜像 |
| [可移植 harness —— `npx @ruvnet/ruview`](https://github.com/ruvnet/RuView/blob/main/harness/ruview/README.md) | 由 MetaHarness 铸造、可跨宿主移植的 RuView 运维 harness——`ruview.*` MCP 工具 + 在代码里强制的「已实测 vs 仅声明」诚实性护栏（[ADR-182](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-182-npx-ruview-harness-via-metaharness.md)）。是仓库内插件更轻量、可多宿主运行的配套方案。 |
| [CSI 帧选择 —— 实测](https://github.com/ruvnet/RuView/blob/main/docs/csi-frame-selection-measured.md) | 哪种速率门控真能带来跨节点配对，在九节点 ESP32-C6 集群上以 2×2 因子、三个拉丁方区组实测。按 802.11 `rx_seq` 选帧把配对率提高约一倍（+31.7 个百分点），而 mesh 时间对齐只带来 +0.5 个百分点，落在噪声内。文中还写了它付出的代价、一个被证伪的预测、测量的局限，以及 `run_arms.py`，让这个对比可以被重跑而不是只能相信。 |
| [ESP32-C6 固件运行手册](https://github.com/ruvnet/RuView/blob/main/firmware/esp32-csi-node/RUNBOOK.md) | 该跑什么、按什么顺序、检查什么：把 OTA 回滚编进去的三文件构建、烧录前的五键检查门、OTA 能到与不能到的 flash 区域、带回退路径的单板诊断烧录，以及那些正确取值取决于你家而不是芯片的可调参数。 |
| [架构决策](https://github.com/ruvnet/RuView/blob/main/docs/adr/README.md) | 205 份 ADR——每个技术选择为什么这么做，按领域组织（硬件、信号处理、ML、平台、基础设施） |
| [领域模型](https://github.com/ruvnet/RuView/blob/main/docs/ddd/README.md) | 8 个 DDD 模型（RuvSense、信号处理、训练流水线、硬件平台、感知服务端、WiFi-Mat、CHCI、rvCSI）——限界上下文、聚合、领域事件与统一语言 |
| [rvCSI —— 边缘 RF 感知运行时](https://github.com/ruvnet/rvcsi) | Rust 优先 / TypeScript 可访问 / 硬件抽象化的 CSI 运行时：多源接入（含来自**树莓派 5** / Pi 4 / Pi 3B+ 的真实 nexmon_csi `.pcap`——CYW43455 / BCM43455c0）→ 校验 → DSP → 类型化事件 → RuVector RF 记忆（[ADR-095](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-095-rvcsi-edge-rf-sensing-platform.md)、[ADR-096](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-096-rvcsi-ffi-crate-layout.md)、[领域模型](https://github.com/ruvnet/RuView/blob/main/docs/ddd/rvcsi-domain-model.md)）。现在已是独立仓库——[`ruvnet/rvcsi`](https://github.com/ruvnet/rvcsi)——在本仓库 `vendor/rvcsi` 下以 vendor 形式内置；crates.io 上有 9 个 `rvcsi-*` crate，npm 上有 `@ruv/rvcsi`，另有一个 Claude Code 插件。 |
| [桌面应用](https://github.com/ruvnet/RuView/blob/main/v2/crates/wifi-densepose-desktop/README.md) | **开发中**——Tauri v2 桌面应用，用于节点管理、OTA 更新、WASM 部署与网状网络可视化 |
| `ruview-swarm` | 无人机集群控制系统（ADR-148）——分层网状拓扑、Raft 共识、MARL、CSI 感知载荷、兼容 MAVLink/PX4/ArduPilot、集成 Ruflo AI agent |
| `ruview-unified` | 统一 RF 空间世界模型（[ADR-273](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-273-unified-rf-spatial-world-model.md)..[277](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-277-edge-sensing-control-plane.md)）——统一 RF 张量 + 硬件适配器（WiFi CSI / FMCW 雷达 / UWB / 5G SRS）、任务适配器 ≤1% 的通用 RF 基础编码器、支持信道增益查询与逆更新的 RF 感知高斯空间记忆、物理引导的合成 RF 世界，以及与 802.11bf/ETSI-ISAC 对齐的感知策略平面（原始 RF 在结构上不可导出）。在真实数据验证之前，所有精度数字均为**合成结果**。 |
| [医疗示例](https://github.com/ruvnet/RuView/blob/main/examples/medical/README.md) | 通过 60 GHz 毫米波雷达做非接触血压、心率、呼吸率——15 美元硬件，无需穿戴设备 |
| [扩展文档](https://github.com/ruvnet/RuView/blob/main/docs/readme-details.md) | 最新增补、核心特性、安装、快速开始、信号处理、训练、CLI、测试、部署与更新日志 |

</details>

---

## 🚧 Beta 软件

> **Beta 软件** —— 正在积极开发中，API 与固件可能变化。已知限制：
> - 不支持 ESP32-C3 与初代 ESP32（单核，不足以承担 CSI DSP）
> - 单块 ESP32 部署的空间分辨率有限——建议用 2 个以上节点，或加装 [Cognitum Seed](https://cognitum.one) 以获得最佳效果
> - 无摄像头姿态精度有限（使用代理标签时 PCK@20 ≈ 2.5%）——[摄像头真值训练](https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-079-camera-ground-truth-training.md)的目标是 **PCK@20 35%+**；流水线已实现，但数据采集与评估阶段（ADR-079 的 P7–P9）仍在进行中。
>
> 欢迎在 [Issues](https://github.com/ruvnet/RuView/issues) 提交贡献与缺陷报告。

[![Cognitum One：物理世界边缘的环境智能](https://raw.githubusercontent.com/ruvnet/RuView/main/assets/readme/cognitum-spatial-v4.svg)](https://cognitum.one)

## 📄 许可证

MIT 许可证——详见 [LICENSE](https://github.com/ruvnet/RuView/blob/main/LICENSE)。

## 📞 支持

[GitHub Issues](https://github.com/ruvnet/RuView/issues) | [Discussions](https://github.com/ruvnet/RuView/discussions) | [PyPI](https://pypi.org/project/wifi-densepose/)

---

**WiFi DensePose** —— 通过 WiFi 信号实现保护隐私的人体姿态估计。