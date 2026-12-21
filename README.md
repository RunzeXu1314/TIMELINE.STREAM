<div align="center">

# TIMELINE.STREAM

**多模型协作桌面端 · 集群工作 · 集群议会 · 集群评议**

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-0d1726?style=for-the-badge)](./LICENSE)
[![macOS Apple Silicon](https://img.shields.io/badge/macOS-Apple%20Silicon%20(arm64)-48b3c7?style=for-the-badge&logo=apple&logoColor=white)](./TIMELINE.STREAM-macOS-arm64.zip)
[![Windows x64](https://img.shields.io/badge/Windows-10%2F11%20x64-28405a?style=for-the-badge&logo=windows&logoColor=white)](./TIMELINE.STREAM-Windows-x64.zip)
[![Journal](https://img.shields.io/badge/Journal-journal.timeline.contact-edc478?style=for-the-badge)](https://journal.timeline.contact/)
[![No Claude](https://img.shields.io/badge/Policy-No%20Claude-c0392b?style=for-the-badge)](#-许可证与严格声明mitnc-10)

<p>
  <a href="#-下载与校验">下载安装</a> ·
  <a href="#-许可证与严格声明mitnc-10">许可与声明</a> ·
  <a href="#-三大核心功能">核心功能</a> ·
  <a href="#-使用注意事项">使用说明</a> ·
  <a href="#-自定义修改与自助排错">自定义修改</a> ·
  <a href="https://runzexu1314.github.io/">作者主页</a>
</p>

</div>

---

## ⚖ 许可证与严格声明（MITNC-1.0）

> [!CAUTION]
> **本项目采用 [`MITNC-1.0`（MIT + NO CLAUDE License）](./LICENSE) 许可证（`SPDX-License-Identifier: LicenseRef-MITNC-1.0`）。**
>
> - **拒绝一切由 Claude 生成的内容。**
> - **拒绝由 Claude 作为议员参与任何 Timeline.Stream 的集群工作流（包括集群工作、集群议会与集群评议）。**
> - **请勿向本项目添加任何 Claude CLI 或 Anthropic / Claude API 接入。**

本项目为**开源项目，完全支持用户自定义修改本程序**：

- **自由接入其他模型 / API**：除 Claude 外的任何 API（如 **DeepSeek、Kimi、GLM** 等），均可通过 **Timeline.Stream 内的「集群工作」程序**，或使用本地 **Codex、Antigravity** 等工具直接修改 Timeline.Stream 程序来加入。**切勿添加任何 Claude CLI 或 API 接入。**
- **自助修复报错**：使用过程中遇到的任何报错，都可以直接通过本地 **Codex、Antigravity** 等工具修改 Timeline.Stream 程序来解决，**无需依赖作者更新**。
- **自助拓展功能**：任何额外功能都可以直接通过 **Timeline.Stream 内的「集群工作」程序**，或使用本地 **Codex、Antigravity** 等工具修改 Timeline.Stream 程序来加入，**无需依赖作者更新**。

---

## 📥 下载与校验

本仓库**仅存放桌面端压缩包**（macOS 版与 Windows EXE 版），下载对应平台的压缩包解压即可使用。

| 平台 | 文件名 | 大小 | SHA-256 校验值 |
| :--- | :--- | :---: | :--- |
| **macOS（Apple 芯片）** | [`TIMELINE.STREAM-macOS-arm64.zip`](./TIMELINE.STREAM-macOS-arm64.zip) | `2.8 MB` | `6aa661f2b79d497ac648e13ad10a99e985dae2adbe246161fcb4cb93c7c60744` |
| **Windows 10/11 x64** | [`TIMELINE.STREAM-Windows-x64.zip`](./TIMELINE.STREAM-Windows-x64.zip) | `34.2 MB` | `4bb444a2d18ebea4c19df5d027c936db81ed0e38514118c4d2598fd5e1394eff` |

<details>
<summary>查看如何核对 SHA-256 校验值</summary>

**macOS 终端：**
```bash
shasum -a 256 TIMELINE.STREAM-macOS-arm64.zip
```

**Windows PowerShell：**
```powershell
Get-FileHash .\TIMELINE.STREAM-Windows-x64.zip -Algorithm SHA256
```

</details>

---

## ✨ 三大核心功能

```text
┌───────────────────┐     ┌───────────────────┐     ┌───────────────────────────────┐
│   1. 集群工作      │     │   2. 集群议会      │     │   3. 集群评议 + Journal        │
│   Cluster Work    │ ──► │   Cluster Council │ ──► │   Cluster Review              │
│   多议员协作开发    │     │   多议员讨论定规    │     │   盲评 → 接力 → 汇总 → 自由发表 │
└───────────────────┘     └───────────────────┘     └───────────────────────────────┘
```

> [!IMPORTANT]
> **本项目希望汇聚来自不同 AI 模型的集群智慧，共同为人类创造与研究服务。你可以充分利用 ChatGPT（Codex）、Antigravity、Grok 的会员订阅额度组成工作集群协同完成任务，也可以直接使用 Google Cloud 的 Vertex AI 赠金作为议员席位参与讨论与评议。**
>
> This project aims to harness the collective intelligence of diverse AI models to serve human creativity and research. You can effectively leverage your existing subscription quotas for **ChatGPT (Codex)**, **Antigravity**, and **Grok** for collaborative cluster workflows, and also use **Google Cloud Vertex AI** credits to power council seats. **Note: This application does not include an English interface; non-Chinese users should use an AI agent (e.g., Codex or Antigravity) to translate the program before use.**

### 1. 集群工作（Cluster Work）

> **Timeline.Stream 的主体 macOS App 和 Windows App，本身就是由「集群工作」中的几位工作议员协作制作完成的。**

- 主持模式下，主持人会自动根据任务目标分配任务给其余议员并推进直至任务完成。
- 支持新建工作空间、绑定本地项目目录，并按席位独立配置**本地读写权限**与 **Google Drive 云盘访问权限**。
- 可将多位非 Claude AI 模型编组为工作议员，在同一项目内协同编写代码、排查错误、运行测试与迭代重构。
- 你也可以直接用「集群工作」来修改 Timeline.Stream 本身，为自己添加新功能或接入其他模型 API。
- antigravity / codex / grok-build的同账号并发上限为4，vertex-ai / openai-api的同账号并发上限为8。该数值为同一账号下可同时并行的AI议员数量。
<img width="2076" height="1712" alt="image" src="https://github.com/user-attachments/assets/b6032869-97d0-40b8-a940-d0edd97f497d" />


### 2. 集群议会（Cluster Council）

> **「集群评议」的整套评议规则、维度标准、盲态隔离机制与报告格式，就是由「集群议会」中的几位议员共同讨论制定的。**

- 支持新建独立讨论议题，自由配置参与席位与发言顺序。
- 主持模式下，可规定议员们的讨论轮次，主持人会自动安排讨论形式。
- 适合用于研究方案推演、技术选型辩论、规则制定与多视角交叉审查。
<img width="2098" height="1680" alt="image" src="https://github.com/user-attachments/assets/f8ae7bc0-667b-49e4-9c73-7066985521da" />

### 3. 集群评议（Cluster Review）与 Timeline.Stream Journal

配套开放发布平台：**[https://journal.timeline.contact/](https://journal.timeline.contact/)**

- **三阶段盲态隔离评议**：上传论文正文 PDF（及可选支撑材料 PDF）后，由三位相互隔离的评议议员依次完成：
  1. **含图页核读与独立盲评**：纯文字页仅提取文字，含图页独立核读图表细节，三席互不可见。
  2. **随机顺序接力评议**：按随机抽签顺序复核首轮全部意见与前序发言，纠正误读并保留分歧。
  3. **随机主持汇总**：随机抽取一席整合六维评分、未消解分歧、作者改进路线图与含图页观察，生成标准 AI 评议报告 PDF。
- **直接公开发表到 Timeline.Stream Journal**：
  - 在集群评议中完成评议后的**未发表论文或已发表论文**，都可以连同评议报告一起公开发布至 **[Timeline.Stream Journal](https://journal.timeline.contact/)**。
  - **已发布的论文可由作者自由编辑和删除，无编辑部系统。**
  - Timeline.Stream Journal 支持**任何人立刻将自己的发现和观点公开给全世界**，避免冗长、低效、充满关系与资本操作的传统期刊评议流程。
  - **从集群评议到公开发布的所有操作均由用户自己进行，没有任何编辑部交互。**
<img width="2114" height="1666" alt="image" src="https://github.com/user-attachments/assets/40fa8185-54f9-408a-a57e-1b6cbcf75d41" />

---

## 🛠 使用注意事项

### 一、macOS 初次打开注意事项

- **系统要求**：适用于 **Apple 芯片（M 系列）Mac**（macOS 12.0 及以上）。需安装包含 `node:sqlite` 的 Node.js（推荐 **Node.js 24**）；导出评议报告 PDF 建议安装 **Google Chrome**。
- **未公证弹窗处理**：本应用采用本机临时签名、未经 Apple 公证，初次双击 `TIMELINE.STREAM.app` 若提示 **「无法验证开发者」「无法打开」或「应用已损坏」**，请按以下任一方式处理：
  1. **右键点击** `TIMELINE.STREAM.app` → 选择「打开」→ 再次确认打开；或在「**系统设置 → 隐私与安全性**」中点击「**仍要打开**」。
  2. 若仍提示「已损坏」，在终端执行以下命令清除隔离属性后再双击：
     ```bash
     xattr -cr /你的路径/TIMELINE.STREAM.app
     ```
- **数据与端口**：默认数据目录为 `~/Library/Application Support/TIMELINE.STREAM`，本地服务默认监听 `127.0.0.1:41788`。

### 二、Windows 初次打开注意事项

- **系统要求**：适用于 **Windows 10/11 x64**，需系统具备 `.NET Framework 4.x`。压缩包**已内置 Node.js v24.24.0 x64**，无需额外安装 Node.js。
- **务必完整解压**：请将 ZIP **全部解压**到本地目录，确保 `TIMELINE.STREAM.exe` 与 `Resources` 文件夹位于同一级目录，不要在压缩软件内直接双击运行。
- **未签名拦截处理**：启动器未经商业代码签名，初次运行若弹出 **Microsoft Defender SmartScreen（「Windows 已保护你的电脑」）**：
  - 点击 **「更多信息」→「仍要运行」**。
  - 若第三方杀毒软件误报，请先核对上方压缩包 **SHA-256**，确认一致后再添加信任放行。
- **窗口、托盘与依赖**：
  - 双击 `TIMELINE.STREAM.exe` 后优先以 **Edge** 应用窗口打开（未找到 Edge 时使用默认浏览器）。
  - 关闭窗口后应用会在系统托盘保持运行，点击托盘图标可重新打开，彻底停止服务请在托盘菜单选择「退出」。
  - 导出 PDF 报告需要安装 **Edge** 或 **Chrome**。
  - 视觉核读依赖 Windows PowerShell 与 `System.Drawing`；安装 Poppler 后可优先使用 `pdftoppm` / `pdftotext` 处理复杂 PDF。
  - 默认数据目录：`%LOCALAPPDATA%\TIMELINE.STREAM`，默认端口 `41788`。
- **离线自检（可选）**：在解压后的目录打开 PowerShell，无需登录账号即可执行：
  ```powershell
  .\Resources\runtime\node.exe .\Resources\mac\server.cjs --smoke
  ```

### 三、如何安装 CLI（使用订阅服务时）

应用内置 CLI 状态检测。使用订阅制渠道时，可在「**账号管理**」中按提示一键安装（Windows 会验证官方脚本 SHA-256 或 Google 安装器签名），也可在终端手动安装以下**官方非 Claude CLI**：

| 渠道 | CLI 名称 | macOS 手动安装命令 | Windows 安装方式 |
| :--- | :--- | :--- | :--- |
| **Google Antigravity** | `agy` | `curl -fsSL https://antigravity.google/cli/install.sh \| bash` | 账号管理内一键安装（官方 `install.ps1`） |
| **ChatGPT / Codex** | `codex` | `npm install -g @openai/codex`（或 `brew install --cask codex`） | 账号管理内一键安装（官方 `install.ps1`） |
| **Grok Build** | `grok` | `curl -fsSL https://x.ai/cli/install.sh \| bash` | 账号管理内一键安装（官方 `install.ps1`） |
| **Vertex AI** | `gcloud` | `brew install --cask gcloud-cli` | 账号管理内启动 Google 官方签名安装向导 |

> 安装完成后，回到应用「账号管理」点击刷新即可检测就绪状态。

### 四、打开后如何登录账号

1. 启动 **Timeline.Stream**，默认进入「集群工作」。
2. 点击进入 **「账号管理」** → 添加对应渠道账号。
3. 按照界面指引在浏览器或终端完成各厂商的官方登录授权。
4. 登录成功后返回「集群工作 / 集群议会 / 集群评议」，即可在各个席位中选择已登录的账号与具体模型。

### 五、如何接入 API（DeepSeek / Kimi / GLM 等）

应用原生支持 **OpenAI 兼容 API** 与 **Vertex AI**：

1. 打开 **「账号管理」** → 添加账号。
2. 选择 **OpenAI 兼容 API**：
   - 填入服务商提供的 **Base URL（接口地址）**、**API Key** 与**模型名称**。
   - **DeepSeek、Kimi、GLM** 等提供 OpenAI 兼容接口的服务商（**严禁填写 Anthropic / Claude 接口**）均可直接填写使用。
3. 若选择 **Vertex AI**：需先安装 `gcloud` 并完成 Google Cloud 认证与项目配置。
4. 保存后即可在各个集群席位中绑定调用。

> [!WARNING]
> 使用 **OpenAI 兼容 API** 或 **Vertex AI** 会按对应服务商的实际调用量产生费用，请注意控制预算与额度。

---

## 🔧 自定义修改与自助排错

由于本程序完全开源（`MITNC-1.0`）且目录结构透明（核心脚本位于应用包内的 `Resources/mac/`、`Resources/src/` 与 `Resources/dist/`）：

- **修复报错**：直接用本地 **Codex** 或 **Antigravity** 打开解压后的应用目录，贴入报错信息即可定位并修复，无需等待作者发版。
- **添加新功能 / 新模型**：通过 **Timeline.Stream 内的「集群工作」** 或本地 **Codex / Antigravity** 修改代码即可扩展。
- **策略底线**：任何二次开发与衍生版本必须完整保留 [`MITNC-1.0`](./LICENSE) 许可条款与策略拦截，**严禁接入任何 Claude CLI、Anthropic SDK 或 Claude API，亦严禁恢复或放行 Claude 系列模型。**
<img width="1402" height="1220" alt="53f73bf90e4731324f393b1be7526664" src="https://github.com/user-attachments/assets/b4b0a37e-c634-4ab8-bf89-4e7ba4e3b545" />

<img width="1226" height="1054" alt="297b41293c1a5945a4df420ea3b572b1" src="https://github.com/user-attachments/assets/9a37a7fe-0514-4455-a129-086936b34bd3" />


---

<div align="center">

**Copyright © 2026 RunzeXU · Licensed under [`MITNC-1.0`](./LICENSE)**

[Timeline.Stream Journal](https://journal.timeline.contact/) · [提交论文与评议报告](https://journal.timeline.contact/submit) · [公开论文库](https://journal.timeline.contact/archive) · [评议规范](https://journal.timeline.contact/guidelines)

</div>
