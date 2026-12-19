# 科研阶段与技能调度

每一阶段先选择**一条**主流程，遵守总控的技能预算（轻量任务 0 个、中等任务 ≤ 1 个、完整任务每阶段 1 条主流程）。仅在证据或质量检查缺口明确时叠加独立复核技能。

## 已安装且可用的核心技能路由

| 任务阶段 / 场景 | 首选技能（本地目录 / 插件名） | 上游来源与版本 | 选用条件与主要产物 |
| :--- | :--- | :--- | :--- |
| 端到端全流程（调研→成稿→审稿→返修） | `academic-research-suite` | ARS-Codex (`Imbad0202/academic-research-skills-codex`, v3.24.6) | 整合了 `deep-research`、`academic-paper`、`academic-paper-reviewer`、`academic-pipeline`、`sr-screener`、`experiment-agent`。跨阶段交付时记录研究问题、证据、草稿、审阅意见与修订。 |
| 选题、立意与创意发散 | `idea-evaluator`、`brainstorming-research-ideas`、`creative-thinking-for-research` | HKUSTDial / Orchestra | 评估问题价值、新颖性、可验证性与工作量，或在早期发散研究构想。 |
| 研究动机与文献主线 | `paper-spine-research` | PaperSpine | 针对目标期刊/会议或任务类型学习高质量范文，逐篇提取“已有做法、限制、证据、提问方式”，确立研究动机与缺口。 |
| 深度调研与事实溯源 | `deep-research-199`（八阶段溯源）或 `academic-research-suite` 内置 `deep-research` | `199-biotechnologies/claude-deep-research-skill` / ARS | 拆分主张与证据，追到一手来源，核对作者、题名、日期与 DOI，做可信度评分与反例排查。 |
| 实验设计、统计与批判性评估 | `experimental-design`、`statistical-analysis`、`statistical-power`、`scientific-critical-thinking` | `K-Dense-AI/scientific-agent-skills` (2026-12) | 通用研究设计、随机化/对照、样本量与功效计算、统计推断、偏倚与论证批判性评估。 |
| 专业公开数据库与引文管理 | `database-lookup`、`citation-management` | `K-Dense-AI/scientific-agent-skills` (2026-12) | 仅在与题目直接相关时查询公开科学数据库（含 PubChem/ChEMBL 等）；用于 BibTeX/引文整理与查重。 |
| 社会科学实证与因果推断 | `auto-empirical-research-skills` | `brycewang-stanford/Auto-Empirical-Research-Skills` (2026-12) | 智能路由器（含索引与 Python 旗舰流程），覆盖 DiD、RDD、IV、稳健性检验、复现与去 AIGC；按索引仅加载命中的单个子技能。 |
| 计算机 / ML / 系统论文写作 | `research-paper-writing`、`ml-paper-writing`、`systems-paper-writing` | Research Paper Writing / Orchestra | 按章节（Abstract/Intro/Related Work/Method/Experiments/Conclusion）组织段落逻辑、贡献陈述与审稿人视角表达。 |
| AI/ML 自主研究与评测 | `autoresearch`、`lm-evaluation-harness` | `Orchestra-Research/AI-Research-SKILLs` | 双循环迭代研究（快速实验内循环 + 综合决策外循环）及标准 LLM 基准评测。 |
| 定量图表与期刊级写作/审稿 | `academic-plotting`；插件 `nature-skills` 下的 `nature-figure`、`nature-statistics`、`nature-writing`、`nature-polishing`、`nature-reviewer`、`nature-ref-verifier`、`nature-citation`、`nature-response` | Orchestra / `nature-skills` 插件 | 基于真实数据出图与统计检验；用于润色、模拟审稿、引文核验与审稿回复。 |
| 概念图与机制图构思 | `academic-figure-prompt` | Academic Figure Generator (v1.0.0) | 根据论文结构生成框架图/流程图/机制图的绘图提示词。生成图**仅作示意，不作为实验证据**。 |
| 排版与文档导出验收 | Codex 内置 `documents` / `pdf`；Antigravity 使用 `gdocs`、`gdrive` 或本地 Pandoc/LaTeX/Word 脚本 | 运行时内置 | 按目标期刊/用户认可的版式渲染，核查字体、层级、分页、表格与图片清晰度。 |

## 按需扩展（未全量安装的超大仓库）

为避免数百个细分领域技能污染上下文，以下仓库仅安装了上述核心/路由技能。遇到具体细分需求时再按需拉取单个子技能：

- **K-Dense 科学技能库**（177 个，含生信、化学、材料等）：`npx skills add K-Dense-AI/scientific-agent-skills --skill <name>`
- **Orchestra AI 工程库**（含 vLLM、TRL、Megatron、SGLang 等 22 类）：从 `Orchestra-Research/AI-Research-SKILLs` 对应子目录单独复制
- **AERS 实证扩展集**（78 个子集合）：先运行 `auto-empirical-research-skills/scripts/find-skill.py "<主题>"` 检索，再按需从 `brycewang-stanford/Auto-Empirical-Research-Skills` 拉取对应子目录

## 同名与版本说明

- `academic-research-suite`（v3.24.6）已完整替代旧版 v2.5 的 4 个独立技能（`academic-pipeline`、`academic-paper`、`academic-paper-reviewer`、`deep-research`）；旧目录在 Codex 中保持禁用以防重复触发。
- `deep-research-199` 与 `academic-research-suite` 内置 `deep-research` 名称已隔离：需要轻量八阶段证据溯源时优先选 `deep-research-199`，需要与 ARS 全流程衔接时选 `academic-research-suite`。
- 若在 Antigravity 或其他环境中某些子技能尚未单独注册，直接按需读取本地 `SKILL.md` 及 `references/` 并用当前工具执行（本地子技能根目录：`~/.codex/skills/<name>/SKILL.md`；`nature-skills` 插件目录：`~/.codex/plugins/cache/nature-skills/nature-skills/0.1.0/skills/<name>/SKILL.md`）。
