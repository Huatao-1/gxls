# GXLS · 格祥律师实战技能包（GeXiang Legal Skills）

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**GXLS** 是《格祥AI蓝皮书｜律师实战手册》配套开源的律师专业 **AI Agent Skills** 技能包，面向律师日常办案中的 **卷宗梳理、合同字段抽取与普法内容合规创作**，可在 **腾讯 WorkBuddy**、**OpenAI Codex**、**Claude Code**、**Antigravity** 等支持 `SKILL.md` 规范的 AI 工具中直接加载使用。

- **GXAI 智能业务工作台**：https://agent.gxai.vip
- **格祥特资官网**：https://tz.gxai.vip

---

## 核心设计原则（律所场景护栏）

1. **原件只读不改**：始终将原始卷宗/合同置于 `01_原件/`（只读），AI 交付产物统一写入独立目录 `02_交付/`。
2. **事实与主张严格分离**：区分「原件记载」「单方主张」与「待核事项」，不把催款函/单方陈述直接写成既成事实。
3. **证据定位可回查**：每项关键条款、金额与日期均要求标注来源编号（如 `M01`、`S01`）及条款或段落位置。
4. **缺件老实标「待核」**：缺少书面验收单、发票、签署日期或完整流水时明确标注「待核 / 未提供」，禁止脑补编造。
5. **停止于律师复核**：所有底稿、表格与内容草案均保留人工核验与决策位，最终定稿与对外发送由经办律师负责。

---

## 包含技能（Skills）

| Skill 目录 | 适用场景 | 核心产出 | 版本 |
| :--- | :--- | :--- | :---: |
| [`gxls-case-review`](gxls-case-review/SKILL.md) | 民商事催款争议与多份卷宗梳理（含图文/PDF/邮件/合同） | `案件底稿.docx`、`证据时间线.xlsx` | 2.6 |
| [`contract-fields`](contract-fields/SKILL.md) | 跨合同按统一表头提取核心字段与计价口径（防止多样本串值） | 合同字段提取表（`.xlsx` / 表格） | 2.6 |
| [`lawyer-content-desk`](lawyer-content-desk/SKILL.md) | 将获准公开的常见咨询整理为原创普法图文、口播稿与微课提纲 | 合规内容草案（含人工审稿栏） | 2.6 |

---

## 快速安装与使用

### 方式一：在 WorkBuddy / Codex / Claude Code 中导入

1. 克隆或下载本仓库：
   ```bash
   git clone https://github.com/Huatao-1/gxls.git
   ```
2. 按所用工具导入对应技能目录（包含 `SKILL.md` 的文件夹）：
   - **Codex**：将 `gxls-case-review`、`contract-fields`、`lawyer-content-desk` 复制到 `~/.codex/skills/`
   - **Claude Code**：复制到 `~/.claude/skills/`
   - **腾讯 WorkBuddy**：在「专家·技能·连接器 → 技能」中导入本地技能文件夹

### 方式二：用随库模拟样本立即试跑

仓库 [`examples/`](examples/) 与 [`prompts/`](prompts/) 提供了完全脱敏的课堂虚构模拟材料，克隆后即可对照运行：

- **`examples/T03_case_review`**：用 `gxls-case-review` 处理 `M01–M04`（含合同 `.docx`、邮件 `.txt`、付款截图 `.png`、催款函 `.pdf`），可搭配 `prompts/03_同案对照实验.txt` 体验「裸问 vs 手动贴规则 vs 加载 GXLS Skill」三轮对照。
- **`examples/T04_contract_fields`**：用 `contract-fields` 分别在独立会话中处理 `S01_开发合同.docx`、`S02_劳动合同.docx`、`S03_未签草稿.docx`，验证多合同不串值、总价/月薪/单次计价口径与「签署日期未提供」边界。
- **`examples/T06_content_desk`**：用 `lawyer-content-desk` 基于 `劳动咨询选题.txt` 生成合规普法图文、口播与微课提纲，并在草案末保留律师审稿栏。

> 注：本仓库全部示例材料均为教学虚构数据，不含任何真实当事人或商业机密信息。

---

## 目录结构

```text
gxls/
├── gxls-case-review/        # 催款争议与卷宗梳理 Skill
│   └── SKILL.md
├── contract-fields/         # 合同字段提取 Skill
│   └── SKILL.md
├── lawyer-content-desk/     # 律师内容获客与普法文案 Skill
│   └── SKILL.md
├── examples/                # 脱敏教学模拟用例（T03 / T04 / T06）
├── prompts/                 # 配套对照实验与复测提示词
├── README.md
└── LICENSE
```

---

## 开源协议

本项目基于 [MIT License](LICENSE) 开源，欢迎律师同行、法律科技从业者试用、Fork 与提交改进建议。
