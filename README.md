<div align="center">

# SillyTavern Preset for Gemini

**面向 Gemini 与本地大语言模型的 SillyTavern 中文沉浸式角色扮演预设**

长篇中文叙事 · NPC 独立行为 · 多角色状态追踪 · 可视化交互

[![SillyTavern](https://img.shields.io/badge/Platform-SillyTavern-8B5CF6?style=flat-square)](https://github.com/SillyTavern/SillyTavern)
[![Gemini](https://img.shields.io/badge/Model-Gemini-4285F4?style=flat-square)](https://ai.google.dev/)
[![Local LLM](https://img.shields.io/badge/Model-Local%2031B-10B981?style=flat-square)](#local-31b)
[![Gemini Preset](https://img.shields.io/badge/Gemini-CN4000%20v8-orange?style=flat-square)](./Stabs-Gemini-Directives-v3.0.1-CN4000-v8.json)
[![Stars](https://img.shields.io/github/stars/Yukikaze030/SillyTavern_Preset_for_Gemini?style=flat-square)](https://github.com/Yukikaze030/SillyTavern_Preset_for_Gemini/stargazers)

[预设下载](#download) · [功能特性](#features) · [安装教程](#installation) · [推荐配置](#configuration) · [常见问题](#faq)

</div>

---

## 📖 项目简介

本仓库用于整理和分享个人使用的 SillyTavern（酒馆）角色扮演预设（Preset），主要面向简体中文交互式剧情、长篇故事创作和多角色场景模拟。

Gemini 版本基于 [Stab's Directives v3.0.1（Stabs-EDH）](https://github.com/Zorgonatis/Stabs-EDH) 进行二次调整，在保留其模块化提示词体系的基础上，着重优化中文叙事、角色一致性、环境追踪、长篇输出、剧情选项和 HTML 状态面板。

此外，仓库提供面向本地 31B 级模型的轻量预设，以较短的提示词和适中的回复篇幅，保留核心角色扮演体验，减少上下文开销。

设计目标不是让 AI 一味迎合玩家，而是让 NPC 拥有独立的性格、动机和认知边界，让世界与剧情根据交互持续发展，并将玩家角色的主动行动和决策权交还给玩家。

> [!NOTE]
> 本项目是个人维护的 JSON 预设集合，不是独立聊天软件，不包含模型权重、角色卡、API 密钥或 API 服务。使用前需要安装 SillyTavern 并自行配置可用的模型后端。

<a id="download"></a>
## 📦 预设下载

| 预设 | 定位 | 默认正文篇幅 | 下载 |
| :--- | :--- | :--- | :---: |
| **Gemini CN4000 v8** | Gemini 长篇沉浸式剧情、复杂场景、多 NPC 互动 | Epic：目标 ≥ 4,000 Tokens / ≥ 3,200 汉字 | [⬇ JSON](https://raw.githubusercontent.com/Yukikaze030/SillyTavern_Preset_for_Gemini/main/Stabs-Gemini-Directives-v3.0.1-CN4000-v8.json) |
| **Local 31B** | 本地 31B 级模型、较低上下文开销、日常互动 | 目标 800–1,300 汉字 | [⬇ JSON](https://raw.githubusercontent.com/Yukikaze030/SillyTavern_Preset_for_Gemini/main/Local_31B_SillyTavern_Preset.json) |

如果点击 JSON 链接后浏览器直接显示文件内容，请使用 **Ctrl + S** 保存，或在仓库文件页面点击 **Download raw file**。确保文件后缀为 `.json`。

- Gemini 版：[`Stabs-Gemini-Directives-v3.0.1-CN4000-v8.json`](./Stabs-Gemini-Directives-v3.0.1-CN4000-v8.json)
- 本地版：[`Local_31B_SillyTavern_Preset.json`](./Local_31B_SillyTavern_Preset.json)

也可以通过 [Download ZIP](https://github.com/Yukikaze030/SillyTavern_Preset_for_Gemini/archive/refs/heads/main.zip) 下载整个仓库。当前预设直接维护在 `main` 分支。

<a id="features"></a>
## ✨ 功能特性

| 功能 | Gemini CN4000 v8 | Local 31B |
| :--- | :---: | :---: |
| 简体中文叙事与去 AI 味规范 | ✅ | ✅ |
| 保留玩家角色控制权 | ✅ | ✅ |
| NPC 独立意志与认知边界 | ✅ | ✅ |
| OOC 场外指令 | ✅ | ✅ |
| 中文时间 / 地点 / 天气状态栏 | ✅ | ✅ |
| NPC 台词高亮与配色 | ✅ | ✅ |
| 每轮 3 个下一步剧情选项 | ✅ | ✅ |
| 多卡片 HTML 状态面板 | ✅ | ✅ |
| 可切换叙事视角、时态与篇幅 | ✅ | 固定轻量规则 |
| VTK 可视化工具集 | ✅ | — |
| BTS 幕后状态追踪 | ✅ | — |
| 预设附带 Regex 脚本 | 4 个 | — |

> 表格描述的是 JSON 中提供的提示词能力，而非所有模型、角色卡或 API 后端均已通过实机兼容性测试。

### 1. 中文叙事与去 AI 味

- 强调自然中文表达、贴合角色身份的口语化对白，减少翻译腔、客服腔和重复句式。
- 通过篇幅、节奏和场景连续性规则引导剧情，避免机械复述玩家输入或不必要的总结。
- Gemini 版支持在 Prompt Manager 中调整叙事长度，适应日常互动、场景切换与长篇剧情。

### 2. NPC 独立行为与剧情连续性

- NPC 根据各自的性格、目标、关系与已知信息行动，而非无条件服从玩家。
- 角色应遵循合理的认知边界，避免无依据获知其他角色的秘密或未发生的事件。
- 不擅自替玩家角色发言、行动或做出主动决策；通过环境与 NPC 的反应推进剧情。
- 结合角色卡、世界书和聊天历史，尽量维持人物关系与场景状态的一致性。

### 3. 可视化叙事界面

两套预设均包含顶部环境栏、角色台词配色、剧情选项和底部多卡片状态面板。Gemini 版还提供 Visual Toolkit（VTK）及 Behind the Scenes（BTS）等模块。

以下为**示意性输出**，不是模型实测截图：

```text
[ 🌆 2026年12月7日 周一 18:30 | 📍 城市·咖啡馆 | 🌧️ 小雨 ]

窗外的雨还没有停，街道上的灯光映在玻璃上。
林晓放下手中的咖啡，望向门口。
“再等一会儿吧，他应该快到了。”

────────────────────────────────
下一步走向：
1. 向林晓询问对方迟到的原因。
2. 查看窗外街道，观察是否有人接近。
3. 提议换个地方继续等待。

╭─ 场景状态 ────────────────────╮
│ 时间：18:30                    │
│ 地点：咖啡馆                    │
│ 简况：等待约定对象              │
╰──────────────────────────────╯
╭─ 角色状态 · 林晓 ──────────────╮
│ 情绪：略显焦急                  │
│ 当前行动：等待、观察门口        │
╰──────────────────────────────╯
```

实际回复中的状态卡片由模型生成 HTML，NPC 台词使用颜色标签区分。显示效果取决于模型的格式遵循能力及 SillyTavern 的渲染设置。剧情选项仅供参考，玩家仍然可以自由输入其他行动。

<a id="installation"></a>
## 🚀 安装与使用

### 1. 准备环境

- 安装并启动 [SillyTavern](https://github.com/SillyTavern/SillyTavern)，建议使用支持新宏引擎的版本。
- 准备可正常使用的 Google Gemini API、其他兼容的 Chat Completion 服务，或本地 OpenAI 兼容推理后端。
- 准备角色卡，可按需配合 Persona（用户角色）、World Info / Lorebook（世界书）使用。

### 2. 导入预设

1. 从上方下载需要的 JSON 预设。
2. 在 SillyTavern 的 **API Connections（API 连接）** 中选择 **Chat Completion（聊天补全）**，并配置模型与连接信息。
3. 点击顶部滑块图标，打开 **AI Response Configuration（AI 回复配置）**。
4. 在 Chat Completion 预设区域点击 **Import（导入）**，选择下载的 JSON 文件。
5. 如果导入 Gemini 版时弹出 Regex 脚本导入提示，可先审阅脚本，再按需一并导入。
6. 选中导入的预设，检查 **Prompt Manager（提示词管理器）** 中的模块开关，保存配置并开启聊天。

如果切换预设后 API 来源发生变化，请重新选择实际使用的后端并确认连接状态。

<a id="configuration"></a>
## ⚙️ 推荐配置

### Gemini CN4000 v8

以下参数来自当前仓库中的预设 JSON，**不是 Gemini 服务端能力上限**。

| 参数 | 预设值 | 说明 |
| :--- | :---: | :--- |
| Max Context Size | 200,000 | 上下文配置上限（Tokens） |
| Max Response Tokens | 32,768 | 单轮生成预算配置上限 |
| Temperature | 1.0 | 采样温度 |
| Top P | 0.95 | 核采样参数 |
| Reasoning Effort | Medium | 预设中的推理档位字段 |
| Verbosity | High | 预设中的详细度字段 |
| Streaming | ON | 流式输出 |
| Use System Prompt | ON | 使用系统指令（后端支持时） |
| Continue Prefill | OFF | 不使用续写预填充 |

实际使用时，请根据所选模型和 API 服务商支持的上下文、输出上限及采样参数调整。推理档位与详细度字段可能被不同后端映射、忽略或拒绝；界面设为 200,000 不代表实际可用 200,000 Tokens。

**需要在 SillyTavern 中额外确认的设置：**

| 设置 | 建议 |
| :--- | :--- |
| Experimental Macro Engine | **开启**；新版宏引擎用于处理条件宏及模块变量 |
| Prompt Post-Processing | 按预设内说明选择 Semi-strict 或 Strict，并以实际 Gemini 接口兼容性为准 |
| Assistant Prefill | **关闭**；部分 Gemini 接口不接受以 Assistant 预填充结尾的请求 |
| Continue Prefill | 关闭 |
| Show tags in responses | 按需开启，以显示受支持的 HTML 标签 |

启用新宏引擎的路径通常为 `User Settings → Chat/Message Handling → Experimental Macro Engine`。如果新版本已经默认开启，只需确认即可。

> [!IMPORTANT]
> CN4000 版的长篇目标会增加输出 Tokens、响应时间及 API 费用。4,000 Tokens / 3,200 汉字是提示词设定的正文目标，并非每轮必然达到的最小长度。Tokens 与汉字也没有固定换算比例。

#### 叙事长度模块

在 Prompt Manager 的 **NARRATIVE LENGTH** 分组中选择一种篇幅档位：

| 档位 | 正文目标（约） | 推荐场景 |
| :--- | :--- | :--- |
| Small | 400 Tokens | 简短对话、快速决策 |
| Medium | 800 Tokens | 日常互动、探索与过渡 |
| Large | 1,500 Tokens | 重要剧情、复杂场景 |
| **Epic（CN4000 默认档）** | ≥ 4,000 Tokens / ≥ 3,200 汉字 | 长篇叙事、重点剧情 |

状态栏、剧情选项、HTML 卡片等内容会额外占用生成预算。日常聊天若不需要长篇输出，可切换为 Medium 或 Large，并相应调整输出上限。

#### 模块化设置

| 模块 | 用途 |
| :--- | :--- |
| PERSPECTIVE | 叙事人称、视角范围、玩家称谓及时态 |
| BRAIN POWER | 调整提示词层面的任务规划强度；不等同于 API 原生推理参数 |
| SETTINGS | 调整题材、风格与基调 |
| AI Roles | 选择导演、模拟器或其他叙事角色模式 |
| Env Tracking | 生成中文时间、地点和天气栏 |
| Color Dialogue/Thoughts | 区分不同角色的台词与思绪配色 |
| Next-Turn Options | 输出三个可选的后续剧情方向 |
| Status Card Panel | 输出多卡片 HTML 状态面板 |
| Visual Toolkit（VTK） | 按场景需要生成可视化内容 |
| Behind the Scenes（BTS） | 跟踪角色、关系、物品及叙事状态等信息 |

当前 Gemini 版的 `prompt_order` 包含不同的配置记录。导入后实际启用状态以 Prompt Manager 为准，不应仅根据 JSON 中单个 `prompts[].enabled` 字段判断。修改模块后记得保存预设。

<a id="local-31b"></a>
### Local 31B 轻量版

适合使用 OpenAI 兼容 Chat Completion 接口的本地 31B 级模型。文件名表示预设定位，并不限定特定模型架构，也不保证所有 31B 模型均能达到相同效果。

| 参数 | 预设值 |
| :--- | :---: |
| API Source | OpenAI |
| Max Context Size | 16,384 |
| Max Response Tokens | 2,048 |
| Temperature | 0.8 |
| Top P | 0.95 |
| Top K | 40 |
| Min P | 0.05 |
| Repetition Penalty | 1.06 |
| Streaming | ON |

根据实际本地服务选择 OpenAI 兼容连接方式（如 Custom 等），配置 API Base URL 与模型名称。Top K、Min P、Repetition Penalty 等参数是否生效取决于后端是否支持及 SillyTavern 是否发送对应字段。

轻量版将自定义提示词集中为五个模块：

- `01_核心身份与互动铁律`：人物行为、互动边界与 OOC 规则。
- `02_文风节奏与去AI味规范`：正文篇幅、节奏及中文表达。
- `03_对话配色与版面格式`：环境栏、对话高亮、剧情选项。
- `04_多卡片HTML状态面板`：当前场景与角色状态的结构化呈现。
- `05_底部执行强化锚点`：在聊天历史之后重申关键互动约束。

如果本地模型回复容易被截断，可在实际输出上限允许的范围内增加 Max Response Tokens，或关闭暂时不需要的状态面板、降低篇幅目标。

<a id="faq"></a>
## ❓ 常见问题

<details>
<summary><strong>导入后出现宏语法残留、模块不生效怎么办？</strong></summary>

确认使用支持新宏引擎的 SillyTavern 版本，并检查 Experimental Macro Engine 是否开启。检查 Prompt Manager 中相关模块是否启用，以及角色卡或其他预设是否存在冲突的提示词。

</details>

<details>
<summary><strong>Gemini 返回 400 Bad Request 或请求参数错误怎么办？</strong></summary>

先确认 API 连接、模型名称和服务端支持的参数，检查是否存在 Assistant Prefill、Continue Prefill、消息角色顺序或上下文超限问题。根据 API 返回的具体错误调整配置，而不是直接反复重试。

</details>

<details>
<summary><strong>为什么没有生成 HTML 状态卡片或彩色台词？</strong></summary>

检查对应的格式模块和 HTML 显示设置。如果模型将 HTML 包裹在 Markdown 代码块中，或生成不完整标签，页面可能只显示源码。也可检查其他 Regex 脚本是否与本预设冲突。不要为了渲染卡片而放宽必要的安全过滤。

</details>

<details>
<summary><strong>为什么输出达不到 CN4000 的篇幅目标？</strong></summary>

检查 Epic 档是否生效、模型的输出上限、当前上下文剩余空间，以及是否因模型自身的停止条件而提前结束。提示词只能引导输出，不能保证实际生成长度。若回复频繁截断，可以选择更短的篇幅档位。

</details>

<details>
<summary><strong>Gemini 版的 Regex 脚本有什么作用？</strong></summary>

当前文件内附四个用于发送上下文的 Regex 脚本，分别处理 VTK、Assistant Block 和 BTS Delta 等内容，旨在减少重复发送的格式化文本。若出现显示或上下文异常，可逐项检查脚本的作用范围和冲突情况。

</details>

<details>
<summary><strong>可以用于其他云端模型或本地模型吗？</strong></summary>

可以尝试，但本项目没有提供完整的跨模型兼容性测试矩阵。轻量版更适合从较小上下文预算起步；复杂宏、输出格式及采样参数需按实际模型与后端调整。

</details>

## 📁 仓库结构

```text
SillyTavern_Preset_for_Gemini/
├── README.md
├── Stabs-Gemini-Directives-v3.0.1-CN4000-v8.json
└── Local_31B_SillyTavern_Preset.json
```

## 🛠️ 问题反馈

欢迎通过 [GitHub Issues](https://github.com/Yukikaze030/SillyTavern_Preset_for_Gemini/issues) 反馈预设问题或提出改进建议。

提交问题时，建议附上预设文件名、SillyTavern 版本、模型名称、API 后端、相关模块开关，以及经过脱敏的错误日志或复现步骤。请勿上传 API Key、私人聊天记录或未经授权的角色资料。

## 🙏 致谢与版权说明

- [SillyTavern](https://github.com/SillyTavern/SillyTavern)：角色扮演客户端。
- [Zorgonatis / Stabs-EDH](https://github.com/Zorgonatis/Stabs-EDH)：Gemini 版预设的上游项目，原始提示词框架的贡献应归功于其作者及相关贡献者。
- [SillyTavern 官方文档](https://docs.sillytavern.app/)：[Prompt Manager](https://docs.sillytavern.app/usage/prompts/prompt-manager/) · [Macros](https://docs.sillytavern.app/usage/core-concepts/macros/)。

本仓库为个人调整与分享的预设项目，与 Google、SillyTavern 官方及上游项目不存在官方隶属关系。

当前仓库未声明独立的开源许可证。涉及上游内容的使用、修改与再分发，应遵循适用的权利及授权要求；公开可访问不等于已获得任意再分发授权。

部分预设包含面向成年用户的内容设置。请遵守所使用平台、API 服务商的使用条款及当地法律法规，按自身需求审阅和配置提示词。模型输出具有不确定性，请自行判断其适用性。

---

<div align="center">

**Maintained by [Yukikaze030](https://github.com/Yukikaze030)**

如果这个项目对你有所帮助，欢迎点亮 ⭐ Star。

</div>
