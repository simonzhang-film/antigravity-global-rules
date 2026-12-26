# Antigravity 全局工作偏好规则 · 轻量双版本（`GEMINI.md`）

<p align="center">
  <img src="https://img.shields.io/badge/Antigravity-GEMINI.md%20%2F%20AGENTS.md-2ea44f" alt="Antigravity Global Rules" />
  <img src="https://img.shields.io/badge/Context-~600--700%20Tokens-6f42c1" alt="Lightweight Context" />
  <img src="https://img.shields.io/badge/Editions-With%20Codex%20%7C%20Standard-0071E3" alt="Dual Editions" />
  <img src="https://img.shields.io/badge/License-MIT-blue" alt="MIT License" />
</p>

<p align="center">
  <strong>简体中文</strong> | <a href="./README_EN.md">English</a>
</p>

两套经过实战裁剪、**低常驻开销（约 600–700 tokens）、零强制重动作拖慢** 的 **Google Antigravity 全局工作偏好规则**，兼顾日常代码开发、轻量前端审美、跨 Mac/Windows 影视及 AIGC 生产安全，以及多语言仓库维护习惯。

本仓库同时提供**面向已装 Codex CLI 用户**与**零外部依赖开箱即用**的两个完整版本：

1. **含 Codex CLI 交叉评审版（8 条 · [`rules/GEMINI.with-codex.md`](./rules/GEMINI.with-codex.md)）** — 在核心护栏基础上增加高复杂度代码交叉评审，**强制先弹窗征求确认再调用本机 Codex CLI**，不静默偷跑、不浪费额度。
2. **无 Codex CLI 交叉评审版（7 条 · [`rules/GEMINI.standard.md`](./rules/GEMINI.standard.md)）** — 零外部 CLI 依赖，聚焦简体中文命名、决策推荐、客观直白反馈、凭证交互脚本、界面文案克制、原始素材只读与跨端编码安全。

---

## 双版本规格对比

| 对比维度 | 含 Codex 交叉评审版 ([查看](./rules/GEMINI.with-codex.md) · [Raw 下载](https://raw.githubusercontent.com/simonzhang-film/antigravity-global-rules/main/rules/GEMINI.with-codex.md)) | 无 Codex 交叉评审版 ([查看](./rules/GEMINI.standard.md) · [Raw 下载](https://raw.githubusercontent.com/simonzhang-film/antigravity-global-rules/main/rules/GEMINI.standard.md)) |
| :--- | :--- | :--- |
| **规则条目数** | **8 条** | **7 条** |
| **常驻上下文开销** | 约 `650–700 tokens`（远低于 `24 KB` 单文件上限） | 约 `500–550 tokens` |
| **外部工具依赖** | 需本机已安装并登录 `codex` CLI（实测适配 `codex-cli 0.179.0`） | **无（0 外部依赖）** |
| **代码交叉评审** | 中/高复杂度改动前**弹窗确认** → `codex review` → 核实修复 P0/P1/P2 | 不包含 |
| **日常速度影响** | 几乎零影响（仅用户弹窗同意后才执行 Codex 评审） | 零额外工具耗时 |
| **适用人群** | 同时使用 Antigravity 与 ChatGPT/Codex CLI 的开发者 | 所有 Antigravity 用户，追求极简快速、开箱即用 |

---

## 规则触发与协作流程

### 1. 含 Codex CLI（GPT）交叉评审版（`rules/GEMINI.with-codex.md`）

```mermaid
flowchart LR
    subgraph G1["① 常驻轻规则（每轮生效 · 零额外工具耗时）"]
        R1["简体中文与自然中文命名"]
        R2["决策必附推荐项与理由"]
        R3["客观直白 · 禁止无脑迎合"]
        R4["界面文案克制 · 真实语境"]
        R5["素材只读 · UTF-8 无 BOM + LF"]
        R6["多语言项目同步提醒"]
    end

    subgraph G2["② 场景触发（命中才执行）"]
        CFG["多字段 .env / 密钥初始化"] --> SCRIPT["生成中文交互脚本 + chmod 600 + 校验"]
        CODE["代码交付复杂度评估"] --> CHK{"≥3 文件或核心/高风险改动?"}
    end

    subgraph G3["③ Codex CLI（GPT）交叉评审"]
        ASK["交互确认弹窗：运行评审 / 跳过交付"]
        RUN["调用本机 Codex CLI（GPT）执行 codex review"]
        FALLBACK["断网自动回退：本地独立 git diff 复核"]
        FIX["核实修复 P0/P1/P2 · 重跑检查与测试"]
        DONE["交付结果"]
    end

    G1 --> G2
    SCRIPT --> DONE
    CHK -- "否（轻量改动）" --> DONE
    CHK -- "是（命中门槛）" --> ASK
    ASK -- "同意执行" --> RUN
    ASK -- "跳过" --> DONE
    RUN -- "正常返回" --> FIX
    RUN -. "网络不可达" .-> FALLBACK
    FALLBACK --> FIX
    FIX --> DONE
```

### 2. 不含 Codex CLI（GPT）标准版（`rules/GEMINI.standard.md`）

```mermaid
flowchart LR
    subgraph S1["① 常驻轻规则（每轮生效 · 零额外工具耗时）"]
        SR1["简体中文与自然中文命名"]
        SR2["决策必附推荐项与理由"]
        SR3["客观直白 · 禁止无脑迎合"]
        SR4["界面文案克制 · 真实语境"]
        SR5["素材只读 · UTF-8 无 BOM + LF"]
        SR6["多语言项目同步提醒"]
    end

    subgraph S2["② 场景触发（零外部 CLI 依赖）"]
        SCFG{"涉及配置或密钥填写?"}
        SSCRIPT["多字段/敏感凭证：生成中文交互脚本 + chmod 600 + 校验"]
        SDIRECT["1–2 个简单非敏感参数：对话确认后直接代写"]
        STASK["常规开发 / 文档 / 影视与脚本任务"]
    end

    subgraph S3["③ 直接交付"]
        SDONE["交付结果（不调用 GPT / 无外部评审开销）"]
    end

    S1 --> S2
    SCFG -- "复杂/敏感配置" --> SSCRIPT
    SCFG -- "简单参数" --> SDIRECT
    SSCRIPT --> SDONE
    SDIRECT --> SDONE
    STASK --> SDONE
```

---

## 核心规则一览

| 规则模块 | 核心约束摘要 | 含 Codex 版 | 无 Codex 版 |
| :--- | :--- | :---: | :---: |
| **语言与中文命名** | 全程简体中文沟通、注释与计划；助手可控标题/文件名默认自然中文，保留代码标识符、对外多语言文件（`README_EN.md`、`en.js`）与固定编号（`EP01_S02`）例外 | 必含（第 1 条） | 必含（第 1 条） |
| **决策选项与推荐** | 遇不确定决策提供多选项时，必须标注「推荐选项」并附简明理由（收益/风险/成本） | 必含（第 2 条） | 必含（第 2 条） |
| **客观直白禁迎合** | 严禁客套吹捧与无脑迎合；发现逻辑漏洞、数据隐患或更优方案直接指出 | 必含（第 3 条） | 必含（第 3 条） |
| **Codex CLI 交叉评审** | 仅中/高复杂度改动评估触发，**强制先弹窗确认**，通过后再跑 `codex review` 并修复有效问题；断网自动回退本地独立 `git diff` 复核 | 必含（第 4 条） | — |
| **凭证交互脚本** | 多字段 `.env`、API 密钥/Token 或跨端连接配置不甩路径让用户手改，直接提供中文交互脚本（脱敏、回退原值、`chmod 600`、自动校验）；1–2 个简单非敏感项直接对话代写 | 必含（第 5 条） | 必含（第 4 条） |
| **界面文案克制** | 不在卡片/工具栏堆砌大段副标题，补充说明收纳进 `i` 浮层（安全警示与必填报错保持直显）；正文禁用「示例」「测试数据」「占位」等原型词 | 必含（第 6 条） | 必含（第 5 条） |
| **素材保护与跨端编码** | 相机原素材（`.RSV`/`.MP4`/RAW）、参考原图、已冻结分镜默认只读不覆写；跨 Mac/Win 交接文本默认 UTF-8（无 BOM）+ LF | 必含（第 7 条） | 必含（第 6 条） |
| **多语言同步提醒** | 识别到仓库含双语/多语言结构时，修改中文核心说明或文案后主动询问是否同步其他语言 | 必含（第 8 条） | 必含（第 7 条） |

---

## 快速上手

### 方式 A：通过 Antigravity 界面粘贴（推荐新手）

1. 点开上方对照表中的目标版本链接（[含 Codex 版](./rules/GEMINI.with-codex.md) 或 [无 Codex 版](./rules/GEMINI.standard.md)），复制正文。
2. 在 Antigravity 左侧边栏进入 **`Customizations → Installed → Rules`**。
3. 打开全局规则文件（对应 `~/.gemini/config/GEMINI.md`），粘贴保存并新开对话即可生效。

### 方式 B：终端一键安装（自动备份已有 `GEMINI.md`）

**macOS / Linux（Bash / Zsh）：**

```bash
# 1. 自动备份现有全局规则（如存在）
mkdir -p ~/.gemini/config
[ -f ~/.gemini/config/GEMINI.md ] && cp ~/.gemini/config/GEMINI.md ~/.gemini/config/GEMINI.md.bak

# 2. 二选一：下载【含 Codex CLI 交叉评审版】
curl -fsSL https://raw.githubusercontent.com/simonzhang-film/antigravity-global-rules/main/rules/GEMINI.with-codex.md \
  -o ~/.gemini/config/GEMINI.md

# 或下载【无 Codex CLI 交叉评审版】
# curl -fsSL https://raw.githubusercontent.com/simonzhang-film/antigravity-global-rules/main/rules/GEMINI.standard.md \
#   -o ~/.gemini/config/GEMINI.md
```

**Windows（PowerShell）：**

```powershell
$Dir = "$HOME\.gemini\config"
$Target = "$Dir\GEMINI.md"
New-Item -ItemType Directory -Force -Path $Dir | Out-Null
if (Test-Path $Target) { Copy-Item $Target "$Target.bak" -Force }

# 二选一：下载【含 Codex CLI 交叉评审版】（如需无 Codex 版，将 GEMINI.with-codex.md 改为 GEMINI.standard.md）
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/simonzhang-film/antigravity-global-rules/main/rules/GEMINI.with-codex.md" `
  -OutFile $Target
```

### 含 Codex 版前置检查

如选择 `GEMINI.with-codex.md`，建议先确认本机 Codex CLI 已就绪且已登录：

```bash
codex --version
codex login status
```

---

## 仓库目录结构

```text
antigravity-global-rules/
├── rules/
│   ├── GEMINI.with-codex.md    # 含 Codex CLI 交叉评审版（8 条）
│   └── GEMINI.standard.md      # 无 Codex CLI 交叉评审版（7 条 · 零外部依赖）
├── .github/
│   └── FUNDING.yml             # 赞助渠道配置
├── README.md                   # 中文主文档（本文件）
├── README_EN.md                # 英文文档
├── .gitignore
└── LICENSE                     # MIT License
```

---

## 开源协议与致谢

本仓库基于 [MIT License](./LICENSE) 开源，欢迎自由定制与二次分发。规则结构由 `simonzhang-film` 与 **Gemini / Google Antigravity** 结合实战环境共同梳理验证。
