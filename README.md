<div align="center">

<img src="assets/gxls-banner.svg" alt="GXLS · 格祥律师实战技能包" width="100%"/>

<br/>

<h1>GXLS · GeXiang Legal Skills</h1>

<p>
  <strong>面向律师真实办案场景的 AI Agent 开源技能包</strong><br/>
  把「原件只读 · 事实与主张分离 · 缺件标待核 · 人工复核终局」写进可复用的 <code>SKILL.md</code>
</p>

<p>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-2563EB?style=flat-square" alt="License: MIT"/></a>
  <img src="https://img.shields.io/badge/Agent_Skills-Spec_Compatible-146C5A?style=flat-square" alt="Agent Skills Compatible"/>
  <img src="https://img.shields.io/badge/Clients-WorkBuddy%20%7C%20Codex%20%7C%20Claude_Code-5B3E8C?style=flat-square" alt="Supported Clients"/>
  <img src="https://img.shields.io/badge/Skills-3_Production_Packs-B0541B?style=flat-square" alt="3 Skills"/>
  <a href="https://agent.gxai.vip"><img src="https://img.shields.io/badge/GXAI_Workspace-agent.gxai.vip-1D4E89?style=flat-square" alt="GXAI Workspace"/></a>
</p>

<p>
  <a href="#-为什么不用一段提示词而是-skill">核心理念</a> ·
  <a href="#-技能矩阵skills-catalog">技能矩阵</a> ·
  <a href="#-同案三轮实测对照">实测对照</a> ·
  <a href="#-5-分钟快速安装与试跑">快速上手</a> ·
  <a href="#-随库脱敏演练用例">演练用例</a> ·
  <a href="#-roadmap--配套资源">Roadmap</a> ·
  <a href="#-交流体验与赞赏支持">交流与赞赏</a>
</p>

</div>

---

## 🎯 项目简介

律师日常用通用大模型（DeepSeek、ChatGPT、GLM、豆包等）办案时，最容易踩到四类坑：

- **口径混同**：把对方催款函或单方陈述里的索赔金额，当成已成立的既成事实。
- **过度脑补**：缺失书面验收单、发票或签署日期时，AI 喜欢自己「补全」日期或金额。
- **跨样本串值**：同一对话连看三份合同时，把上一份的总价或期限套进下一份草稿里。
- **越权写改**：未隔离输入与输出，直接改写原始案卷或越过经办律师生成「对外定稿」。

**GXLS（GeXiang Legal Skills）** 是《格祥AI蓝皮书｜律师实战手册 V3.1》配套开源的律师专业技能库，遵循标准 `SKILL.md` 规范，可在 **腾讯 WorkBuddy**、**OpenAI Codex**、**Claude Code**、**Antigravity** 等桌面端与命令行 Agent 中即插即用。

```mermaid
flowchart LR
    A["📂 01_原件/ (严格只读)<br/>合同 · 邮件 · PDF · 截图"] --> B{"⚖️ GXLS Skill 规则引擎"}
    B -->|"原件记载 vs 单方主张"| C["📄 02_交付/案件底稿.docx"]
    B -->|"条款/段落级出处定位"| D["📊 02_交付/证据时间线 · 提取表.xlsx"]
    B -->|"缺证严标「待核/未提供」"| E["📝 02_交付/合规内容草案.md"]
    C & D & E --> F["👩‍⚖️ 经办律师人工复核定稿"]
```

---

## 🧩 技能矩阵（Skills Catalog）

| 技能 | 定位与触发场景 | 核心护栏规则 | 标准交付物 |
| :--- | :--- | :--- | :--- |
| [**`gxls-case-review`**](gxls-case-review/SKILL.md) | 民商事催款争议、多格式杂乱卷宗梳理（含图文/PDF/邮件） | 列出实见与无法辨读项；区分原件记载与单方主张；分开核对书面验收、收票与流水；缺证写「待核」 | `案件底稿.docx`<br/>`证据时间线.xlsx` |
| [**`contract-fields`**](contract-fields/SKILL.md) | 跨合同按统一表头抽取核心字段与计价口径 | 每轮只读指定一份合同；保留总价 / 元每月 / 元每次口径；缺签署日写「未提供」；草案保留拟议状态 | 同表头提取表<br/>（含条款与落款出处） |
| [**`lawyer-content-desk`**](lawyer-content-desk/SKILL.md) | 将获准公开的高频咨询转为普法内容 | 先确认读者、公开范围与行动目标；剥离当事人识别信息；禁编资历或结果承诺；文末附人工审稿栏 | 原创图文草案<br/>口播稿（45–60s）与微课提纲 |

<details>
<summary><b>📖 展开查看：三套 Skill 详细实测指令与验收锚点</b></summary>

#### 1. `gxls-case-review`（对应 `examples/T03_case_review`）
- **实测场景**：基于 `M01_开发服务合同.docx`、`M02_项目邮件.txt`、`M03_付款凭证.png`、`M04_催款函.pdf` 四份只读材料整理催款争议底稿。
- **关键验收点**：
  - 明确区分 `14,000 元` 为乙方 `M04` 催款函单方主张，非已确认欠款；
  - 书面验收（`M02` 明确「尚未完成验收」）与财务收票（「财务另行核对」）分开列示；
  - 精确引用 `M01–M04` 编号及段落/截图依据，缺失的完整流水与验收单标注「待核」。

#### 2. `contract-fields`（对应 `examples/T04_contract_fields`）
- **实测场景**：在三个独立会话中，分别加载同一 Skill 依次抽取 `S01_开发合同.docx`、`S02_劳动合同.docx`、`S03_未签草稿.docx`。
- **关键验收点**：
  - `S01`：`20,000 元（合同总价）`，签署日 `2026-04-02`；
  - `S02`：`8,500 元/月（税前月薪）`，签署日 `2026-03-01`；
  - `S03`：`拟议 3,000 元/次（单次服务费）`，签署日明确写 `未提供`（不得从文件修改时间推断）。

#### 3. `lawyer-content-desk`（对应 `examples/T06_content_desk`）
- **实测场景**：基于 `劳动咨询选题.txt` 生成面向首次工资差额咨询当事人的材料整理指南。
- **关键验收点**：聚焦「带什么材料」的可执行动作，保留「律师尚未对案件作出判断」边界，不编造胜诉率或咨询量，末尾带人工审稿栏。

</details>

---

## 🔬 为什么不用一段提示词，而是 Skill？

随库 [`prompts/03_同案对照实验.txt`](prompts/03_%E5%90%8C%E6%A1%88%E5%AF%B9%E7%85%A7%E5%AE%9E%E9%AA%8C.txt) 提供了可直接复现的三轮盲测对照实验（同一模型、同一 `M01–M04` 案卷）：

| 对照维度 | A 轮：仅发基础任务 | B 轮：每次手动全贴长规则 | C 轮：加载 `gxls-case-review` |
| :--- | :--- | :--- | :--- |
| **操作方式** | 临时问一句 | 每次从文档复制大段约束 | 新会话一键选用 Skill，只发短指令 |
| **事实 vs 主张** | 常直接沿用催款函「已验收、欠 14,000 元」口径 | 能分列，但换案忘贴即失效 | **强制分离「原件记载 / 单方主张 / 待核」** |
| **验收与收票边界** | 容易混为一谈或默认已交票 | 按规则拆分，上下文长时易漏 | **逐项分拆核对并标注 M 编号位置** |
| **多样本复用稳定性** | 低（依赖临场发挥） | 中（易漏贴或被后续对话冲淡） | **高（规则版本化沉淀，可回归复测）** |

---

## 🚀 5 分钟快速安装与试跑

### 1. 克隆仓库

```bash
git clone https://github.com/Huatao-1/gxls.git
cd gxls
```

### 2. 导入到你正在使用的 AI 客户端

<table>
<tr>
<th>客户端</th>
<th>安装 / 加载方式</th>
</tr>
<tr>
<td><strong>OpenAI Codex CLI / App</strong></td>
<td>
将三个技能目录复制到全局技能目录：<br/>
<code>cp -r gxls-case-review contract-fields lawyer-content-desk ~/.codex/skills/</code><br/>
<small>Windows PowerShell：<code>Copy-Item -Recurse gxls-case-review,contract-fields,lawyer-content-desk "$HOME\.codex\skills\"</code></small>
</td>
</tr>
<tr>
<td><strong>Claude Code</strong></td>
<td>
复制到 Claude Skills 目录：<br/>
<code>cp -r gxls-case-review contract-fields lawyer-content-desk ~/.claude/skills/</code>
</td>
</tr>
<tr>
<td><strong>腾讯 WorkBuddy</strong></td>
<td>打开客户端「<strong>专家 · 技能 · 连接器 → 技能</strong>」，选择导入本仓库中的任意技能文件夹（内含 <code>SKILL.md</code>）。</td>
</tr>
<tr>
<td><strong>Antigravity / 其他兼容客户端</strong></td>
<td>按各客户端自定义技能目录导入包含 <code>SKILL.md</code> 的对应文件夹即可识别触发。</td>
</tr>
</table>

### 3. 运行第一个标准工作区验证

在客户端中将 [`examples/T03_case_review`](examples/T03_case_review) 设为当前工作区，选用 `gxls-case-review`，直接发送 [`prompts/03A_T03_共同基础任务.txt`](prompts/03A_T03_%E5%85%B1%E5%90%8C%E5%9F%BA%E7%A1%80%E4%BB%BB%E5%8A%A1.txt) 中的指令，产物将自动落入 `02_交付/`，完成后可对照 `验收点.txt` 逐条自检。

---

## 📁 仓库目录与随库演练用例

```text
gxls/
├── assets/                        # 首页 SVG 横幅与生态/交流/赞赏二维码
├── gxls-case-review/              # 民商事催款争议与卷宗梳理 Skill
│   └── SKILL.md
├── contract-fields/               # 跨合同字段抽取与计价口径 Skill
│   └── SKILL.md
├── lawyer-content-desk/           # 普法内容获客与合规草案 Skill
│   └── SKILL.md
├── examples/                      # 100% 脱敏课堂虚构模拟材料（可安全公开测试）
│   ├── T03_case_review/           # M01(.docx) + M02(.txt) + M03(.png) + M04(.pdf)
│   ├── T04_contract_fields/       # S01 开发合同 + S02 劳动合同 + S03 未签草稿
│   └── T06_content_desk/          # 劳动咨询选题素材
├── prompts/                       # 三轮盲测与跨样本复测提示词
│   ├── 03A_T03_共同基础任务.txt
│   ├── 03B_T03_完整办事规则.txt
│   ├── 03_同案对照实验.txt
│   ├── 04_一条指令_访谈到复测.txt
│   └── 05_T04_换样本复测.txt
├── README.md
└── LICENSE
```

> **数据合规声明**：本仓库 `examples/` 内所有合同、邮件、催款函与截图均系教学用途的虚构模拟数据，不包含任何真实当事人姓名、案号、银行账户或商业秘密。

---

## 🗺️ Roadmap & 配套资源

- [x] **V3.1 课堂实战三件套开源**：`gxls-case-review`、`contract-fields`、`lawyer-content-desk` + 脱敏样本与盲测提示词
- [ ] **二期拟开源技能**：采购合同差异比对与送签清单（`T10`）、企业主体尽调交叉核验（`T12`）、诉讼补证清单（`T14`）
- [ ] **自动化回归评测脚本**：提供针对 `S01–S03` / `M01–M04` 的一键结构化验收校验脚本

### 关联生态入口

- **GXAI 智能业务工作台**（查法源 → 核原文 → 写底稿一站式法律工作台）：[https://agent.gxai.vip](https://agent.gxai.vip)
- **格祥特资官网**（特殊资产与不良债权业务合作）：[https://tz.gxai.vip](https://tz.gxai.vip)
- **配套教材**：《格祥AI蓝皮书｜律师实战手册 V3.1》（含 17 组实操案卷与沙龙配套课件）

---

## 🤝 Contributing & License

欢迎律师同行、律所知识管理（KM）团队与 LegalTech 开发者通过 Issue / Pull Request 补充更多实务场景的 `SKILL.md` 与回归测试样例！

本项目基于 [MIT License](LICENSE) 开源。如果这组技能和「不编造、必定位、止于人工复核」的设计思路对你有帮助，欢迎点一个 **Star** ⭐ 支持！

---

## 💬 交流体验与赞赏支持

<table>
  <tr>
    <td align="center" width="25%">
      <img src="assets/qr-workbuddy.png" width="150" alt="WorkBuddy 法律专家小程序码"/><br/>
      <strong>WorkBuddy 法律专家</strong><br/>
      <sub>微信扫码体验「特殊资产与不良债权」实务顾问</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/qr-gx-mp.png" width="150" alt="格祥官方公众号"/><br/>
      <strong>格祥官方公众号</strong><br/>
      <sub>获取蓝皮书更新、二期新技能与沙龙动态</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/qr-author.png" width="150" alt="作者微信二维码"/><br/>
      <strong>加微信 · 交个朋友</strong><br/>
      <sub>同行交流、实操探讨、欢迎聊聊想法</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/qr-sponsor.png" width="150" alt="微信赞赏支持"/><br/>
      <strong>赞赏支持作者 ☕</strong><br/>
      <sub>觉得有帮助的话，欢迎请作者喝杯咖啡</sub>
    </td>
  </tr>
</table>
