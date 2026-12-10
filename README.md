<div align="center">

<img src="assets/gxls-banner.svg" alt="GXLS · 法律行业 AI Agent 技能标准库" width="100%"/>

<br/>

<h1>GXLS · GeXiang Legal Skills</h1>

<p>
  <strong>面向中国法律实务与企业法务的 AI Agent 开源技能标准库</strong><br/>
  将「原件只读 · 事实与主张分离 · 出处逐条溯源 · 缺证标待核 · 执业律师终局复核」沉淀为可跨端复用的 <code>SKILL.md</code>
</p>

<p>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-2563EB?style=flat-square" alt="License: MIT"/></a>
  <img src="https://img.shields.io/badge/Agent_Skills-Open_Spec-146C5A?style=flat-square" alt="Agent Skills Spec"/>
  <img src="https://img.shields.io/badge/Skills-4_Production_Packs-0F766E?style=flat-square" alt="4 Production Skills"/>
  <img src="https://img.shields.io/badge/Clients-Codex%20%7C%20Claude_Code%20%7C%20WorkBuddy%20%7C%20Cursor-5B3E8C?style=flat-square" alt="Supported Clients"/>
  <a href="llms.txt"><img src="https://img.shields.io/badge/GEO-llms.txt_Ready-7C3AED?style=flat-square" alt="GEO llms.txt"/></a>
  <a href="https://agent.gxai.vip"><img src="https://img.shields.io/badge/GXAI_Workspace-agent.gxai.vip-1E3A8A?style=flat-square" alt="GXAI Workspace"/></a>
</p>

<p>
  <a href="#-项目定位">项目定位</a> ·
  <a href="#-行业技能矩阵">技能矩阵</a> ·
  <a href="#-工程基准评测">基准评测</a> ·
  <a href="#-快速部署与使用">快速部署</a> ·
  <a href="#-常见问题-faq">FAQ</a> ·
  <a href="#-企业内训与定制合作">企业内训</a> ·
  <a href="#-交流与赞赏支持">交流与赞赏</a>
</p>

</div>

---

## 📘 律师实战沙龙

按 [课程案例与技能索引](COURSE.md) 选择技能。采购起草与企业主体核验可直接照课堂样本练习。

## 🎯 项目定位

通用大模型（DeepSeek、GPT、Claude、GLM、豆包等）具备强大的语言理解能力，但在**律所执业、企业法务风控、特殊资产尽调**场景下，直接用「聊天提示词」往往难以达到交付标准：

| 法律AI落地常见风险 | 传统「临时提问 / 长 Prompt」 | **GXLS 标准技能规范（`SKILL.md`）** |
| :--- | :--- | :--- |
| **口径混同** | 容易把对方催款函、起诉状里的单方索赔写成既成事实 | **强制区分「原件客观记载 / 单方主张 / 待核项」** |
| **无据脑补** | 缺少书面验收单、发票或签署日期时自行推断日期/金额 | **无原件依据严禁编造，缺项统一标注「待核 / 未提供」** |
| **跨案串值** | 同窗口连审多份合同时，上一份的金额/期限污染下一份 | **单轮输入边界锁死，明确计价口径（总价/月/次）** |
| **权限越界** | 容易误改原始卷宗目录，或越过律师输出「对外承诺定稿」 | **输入输出物理隔离（`01_原件` 只读 → `02_交付`），止于律师复核** |

**GXLS（GeXiang Legal Skills）** 致力于为法律行业打造一套**开箱即用、可审计、可回归测试**的开源技能组件库，兼容 **OpenAI Codex**、**Claude Code**、**腾讯 WorkBuddy**、**Cursor / Antigravity** 等主流 Agent 客户端。

---

## ⚖️ 设计理念与工程流水线

```mermaid
flowchart LR
    A["📂 01_原件/ (严格只读)<br/>合同 · 函件 · PDF · 截图 · 邮件"] --> B{"⚖️ GXLS 法律规则引擎"}
    B -->|"事实与单方主张分离"| C["📄 02_交付/案件审查底稿.docx"]
    B -->|"条款/段落级精确溯源"| D["📊 02_交付/证据时间线 · 提取表.xlsx"]
    B -->|"合规脱敏与审稿边界"| E["📝 02_交付/内容合规草案.md"]
    C & D & E --> F["👩‍⚖️ 经办律师 / 法务主管人工复核定稿"]
```

核心原则只有一条：**让 AI 成为严格遵守执业纪律的「超级初稿助理」，把事实定性与最终签字权牢牢留给法律人。**

---

## 🧩 行业技能矩阵

### 已开源生产级技能（Production-Ready）

| 技能目录 | 适用法律业务场景 | 核心风控护栏 | 标准结构化交付 |
| :--- | :--- | :--- | :--- |
| [**`gxls-case-review`**](gxls-case-review/SKILL.md) | 民商事争议梳理、多格式杂乱卷宗初筛（合同/邮件/截图/催款函） | 列出实见与无法辨读项；分离原件记载与单方主张；拆分开票、书面验收与银行流水；缺证标「待核」 | `案件底稿.docx`<br/>`证据时间线.xlsx` |
| [**`contract-fields`**](contract-fields/SKILL.md) | 批处理跨类合同台账抽取、法务档案结构化建库 | 每轮仅读取指定单份合同；严守总价 / 月薪 / 单次计价口径；缺签署日写「未提供」；草案保留拟议状态 | 统一表头提取表<br/>（含条款与落款出处） |
| [**`lawyer-content-desk`**](lawyer-content-desk/SKILL.md) | 律所专业品牌建设、高频咨询转多平台普法内容（含 SEO/GEO） | 先确认受众与公开边界；彻底剥离真实当事人信息；首段直答 + FAQ 结构；严禁虚构资历或胜诉承诺 | 图文专栏草案<br/>口播脚本（45–60s）与大纲 |
| [**`legal-seo-geo`**](legal-seo-geo/SKILL.md) | 律所官网、法律 SaaS 与律师个人站的搜索引擎 + AI 问答引用双优化 | 禁编胜率/背书与虚假联系方式；`robots/sitemap/llms.txt` + `JSON-LD` 与页面可见文本严格一致 | 整站审计与部署包<br/>`Schema` / GEO 改写稿 |

<details>
<summary><b>📖 展开查看：三套技能对应的基准测试用例与验收标准（Benchmarks）</b></summary>

#### 1. `gxls-case-review`（基准数据集：`examples/T03_case_review`）
- **实测场景**：混合模态卷宗（`.docx` 开发合同 + `.txt` 往来邮件 + `.png` 付款截图 + `.pdf` 乙方催款函）下的付款争议审查。
- **核心验收锚点**：
  - 准确识别 `14,000 元` 属于乙方单方催款主张（`M04`），不得直接认定为已确认欠款；
  - 将「书面验收未完成」（`M02 第1段`）与「财务收票待核」（`M02 第2段`）分开列示；
  - 逐条标注 `M01–M04` 原件出处与段落定位，对缺失的完整流水与验收单标注「待核」。

#### 2. `contract-fields`（基准数据集：`examples/T04_contract_fields`）
- **实测场景**：在 3 个独立会话中分别调用同一 Skill 处理开发合同（`S01`）、劳动合同（`S02`）与未签草稿（`S03`）。
- **核心验收锚点**：
  - `S01`：`20,000 元（合同总价）`，签署日 `2026-04-02`；
  - `S02`：`8,500 元/月（税前月薪）`，签署日 `2026-03-01`（防错判成合同总价）；
  - `S03`：`拟议 3,000 元/次（单次服务费）`，签署日严格写 `未提供`（严禁以文件修改时间替代）。

#### 3. `lawyer-content-desk`（基准数据集：`examples/T06_content_desk`）
- **实测场景**：将劳动争议高频咨询素材转化为面向当事人的实务准备指南与合规普法稿件。
- **核心验收锚点**：聚焦可执行清单，保留「律师尚未对案件作出判断」前提，无虚假承诺，文末带人工审稿签署栏。

</details>

---

## 🔬 工程基准评测

仓库 [`prompts/03_同案对照实验.txt`](prompts/03_%E5%90%8C%E6%A1%88%E5%AF%B9%E7%85%A7%E5%AE%9E%E9%AA%8C.txt) 提供了可跨模型复现的三轮对照基准（同一模型、同一 `M01–M04` 案卷）：

| 评测维度 | A 轮：裸发任务指令 | B 轮：每次手贴长篇规则 | C 轮：挂载 `gxls-case-review` |
| :--- | :--- | :--- | :--- |
| **团队复用方式** | 依赖个人临时发挥 | 每次复制大段文字，换人即变形 | **标准化文件沉淀，新会话一键触发** |
| **事实 vs 主张分离** | 极易被催款函口径带偏 | 规则长时上下文衰减易遗漏 | **稳定分列「原件记载 / 单方主张 / 待核」** |
| **交付件可审计性** | 缺乏条款与编号定位 | 输出格式常随模型波动 | **固定结构 + 逐条标注 `M` 编号与原文出处** |
| **多样本防串值能力** | 低 | 中 | **高（版本化约束 + 支持跨样本回归复测）** |

---

## 🚀 快速部署与使用

### 1. 获取技能库

```bash
git clone https://github.com/Huatao-1/gxls.git
cd gxls
```

### 2. 导入到各主流 AI 客户端

<table>
<tr>
<th width="26%">客户端</th>
<th>安装 / 加载方式</th>
</tr>
<tr>
<td><strong>OpenAI Codex</strong></td>
<td>
复制到全局技能目录：<br/>
<code>cp -r gxls-case-review contract-fields lawyer-content-desk legal-seo-geo ~/.codex/skills/</code><br/>
<small>Windows PowerShell：<code>Copy-Item -Recurse gxls-case-review,contract-fields,lawyer-content-desk,legal-seo-geo "$HOME\.codex\skills\"</code></small>
</td>
</tr>
<tr>
<td><strong>Claude Code</strong></td>
<td>
复制到 Claude 全局技能目录：<br/>
<code>cp -r gxls-case-review contract-fields lawyer-content-desk legal-seo-geo ~/.claude/skills/</code>
</td>
</tr>
<tr>
<td><strong>腾讯 WorkBuddy</strong></td>
<td>打开客户端「<strong>专家 · 技能 · 连接器 → 技能</strong>」，直接导入本仓库中任意技能目录（含 <code>SKILL.md</code>）。</td>
</tr>
<tr>
<td><strong>Cursor / Antigravity / 其他</strong></td>
<td>导入对应技能目录或将 <code>SKILL.md</code> 接入项目/全局自定义 Skills 配置即可触发。</td>
</tr>
</table>

### 3. 一键运行基准验收

将 [`examples/T03_case_review`](examples/T03_case_review) 作为工作区目录，加载 `gxls-case-review` 后发送 [`prompts/03A_T03_共同基础任务.txt`](prompts/03A_T03_%E5%85%B1%E5%90%8C%E5%9F%BA%E7%A1%80%E4%BB%BB%E5%8A%A1.txt)，系统将在 `02_交付/` 下输出底稿与证据时间线，可对照 `验收点.txt` 验证合规边界。

<details>
<summary><b>📁 展开查看：完整仓库目录结构与数据合规声明</b></summary>

```text
gxls/
├── assets/                        # 首页 SVG 横幅与生态/交流/赞赏二维码
├── gxls-case-review/              # 民商事争议与多模态卷宗审查 Skill
│   └── SKILL.md
├── contract-fields/               # 跨合同台账抽取与计价口径防串值 Skill
│   └── SKILL.md
├── lawyer-content-desk/           # 律所合规内容与普法工作台 Skill（含 SEO/GEO 写法）
│   └── SKILL.md
├── legal-seo-geo/                 # 律所官网/个人站 SEO 与 AI 检索（GEO）优化 Skill
│   └── SKILL.md
├── llms.txt                       # 面向 AI 检索与大模型爬虫的仓库结构化摘要索引
├── examples/                      # 100% 脱敏虚构基准测试集（安全开源，无真实隐私）
│   ├── T03_case_review/           # M01(.docx) + M02(.txt) + M03(.png) + M04(.pdf)
│   ├── T04_contract_fields/       # S01 开发合同 + S02 劳动合同 + S03 未签草稿
│   └── T06_content_desk/          # 劳动争议高频咨询素材
├── prompts/                       # 三轮对照基准与跨样本回归复测提示词
│   ├── 03A_T03_共同基础任务.txt
│   ├── 03B_T03_完整办事规则.txt
│   ├── 03_同案对照实验.txt
│   ├── 04_一条指令_访谈到复测.txt
│   └── 05_T04_换样本复测.txt
├── README.md
└── LICENSE
```

> **数据脱敏与安全声明**：本仓库 `examples/` 内所有合同文本、往来邮件、催款函与截图均系面向基准评测构造的虚构脱敏数据，不含任何真实当事人姓名、案号、账户或商业秘密。

</details>

---

## 🗺️ 行业能力路线图

我们正将真实法律团队高频刚需逐步标准化为更多开源 Skill，欢迎律所 KM 团队、执业律师与 LegalTech 开发者通过 Issue / PR 共同完善：

- [x] **一期基础套件**：多模态卷宗梳理（`gxls-case-review`）、合同台账抽取（`contract-fields`）、普法合规工作台（`lawyer-content-desk`）、法律行业 SEO+GEO 规范（`legal-seo-geo`）与基准评测集
- [ ] **二期商事与尽调技能**：采购/商事合同红线差异比对与送签清单（`contract-redline-review`）、企业工商与涉诉主体交叉核验（`due-diligence-verify`）
- [ ] **三期诉讼与特资技能**：不良债权资产包（NPL）底层卷宗快筛、庭前举证目录与补证清单生成（`litigation-evidence-audit`）
- [ ] **自动化回归测试框架**：针对法律 Skill 的自动幻觉检测与字段口径断言评测脚本

### 关联生态与落地参考

- **GXAI 法律智能业务工作台**（查法源 → 核原文 → 写底稿一站式执业平台）：[https://agent.gxai.vip](https://agent.gxai.vip)
- **格祥特资官网**（特殊资产与不良债权业务服务）：[https://tz.gxai.vip](https://tz.gxai.vip)
- **实务落地参考手册**：《格祥AI蓝皮书｜律师实战手册》（配套 17 组法律实操场景与部署指南）

---

## ❓ 常见问题 FAQ

**Q1：GXLS（GeXiang Legal Skills）适合谁使用？**
> 面向**中国执业律师、律师事务所知识管理（KM）团队、企业法务合规部及特殊资产处置团队**。只要工作流涉及多格式卷宗整理、批量合同台账抽取、合规普法获客或律所官网 SEO/GEO 改造，均可直接加载使用。

**Q2：用大模型跑法律 Skill 会不会“瞎编法条或泄露客户原件”？**
> GXLS 通过两重结构约束防范风险：**（1）工作区物理隔离**——约定 `01_原件/` 只读、`02_交付/` 隔离输出；**（2）规则硬护栏**——强制区分客观原件记载与对方单方主张，缺失验收单/银行流水/签署日期时标为「待核」或「未提供」，不替代执业律师人工复核定稿。

**Q3：支持哪些 AI 客户端？没有商业法库也能用吗？**
> 兼容 **OpenAI Codex、Claude Code、腾讯 WorkBuddy、Cursor、Antigravity** 等支持 `SKILL.md` 的桌面与 CLI 客户端。无商业法库时，可结合本地卷宗审查规范或官方免费法规/案例库校验；如需开箱即用的检索与尽调闭环，可使用 [GXAI 工作台（agent.gxai.vip）](https://agent.gxai.vip)。

<details>
<summary><b>🌐 English Overview (for International LegalTech Search & AI Indexing)</b></summary>

**GXLS (GeXiang Legal Skills)** is an open-source, MIT-licensed library of standardized `SKILL.md` workflows for **legal AI agents** (`OpenAI Codex`, `Claude Code`, `Tencent WorkBuddy`, `Cursor`). Designed for Chinese legal practice, corporate legal ops, and special-asset due diligence, it enforces read-only source evidence handling, fact-vs-claim separation, clause-level provenance, missing-evidence flagging (`待核`), and lawyer human-in-the-loop review across 4 production packs: `gxls-case-review`, `contract-fields`, `lawyer-content-desk`, and `legal-seo-geo`. Machine-readable repository summary: [`llms.txt`](llms.txt).

</details>

---

## 🏢 企业内训与定制合作

开源版本旨在解决法律行业的通用规则规范；如果您的**律师事务所、企业法务部或特殊资产机构**需要更深度的团队落地支持，欢迎随时联系作者交流：

- **企业 / 律所 AI 实战内训**：围绕真实办案与法务审校场景开展全流程手把手工作坊（覆盖 WorkBuddy、Codex、Claude Code 与本地工作区安全规范）；
- **专属业务 Skill 定制开发**：根据贵所/贵司内部合同模板库、风控红线与尽调口径，封装可回归验收的私有 `SKILL.md` 体系；
- **业务工作流集成**：结合内部知识库、法库连接器与 [GXAI 工作台](https://agent.gxai.vip) 构建专属法律 AI 助理闭环。

---

## 💬 交流体验与赞赏支持

<table width="100%">
  <tr>
    <td align="center" width="25%">
      <img src="assets/qr-workbuddy.png" width="145" alt="WorkBuddy 法律专家小程序码"/><br/><br/>
      <strong>WorkBuddy 专家</strong><br/>
      <sub>微信扫码直接体验<br/>特资与不良债权顾问</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/qr-gx-mp.png" width="145" alt="格祥官方公众号"/><br/><br/>
      <strong>格祥官方公众号</strong><br/>
      <sub>新 Skill 发布通知<br/>与法律 AI 实务专栏</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/qr-author.png" width="145" alt="作者微信二维码"/><br/><br/>
      <strong>作者微信 · 交个朋友</strong><br/>
      <sub>行业交流 / 企业内训<br/>欢迎来找作者聊聊</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/qr-sponsor.png" width="145" alt="微信赞赏支持"/><br/><br/>
      <strong>赞赏支持作者 ☕</strong><br/>
      <sub>觉得实用欢迎请喝咖啡<br/>支持持续开源更新</sub>
    </td>
  </tr>
</table>

<p align="center">
  <sub>基于 <a href="LICENSE">MIT License</a> 开源 · 如果这些行业规范和 Skill 对你的日常办案或法务工作有帮助，欢迎点一个 <b>Star</b> ⭐ 支持！</sub>
</p>
