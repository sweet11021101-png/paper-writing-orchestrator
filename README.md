# paper-writing-orchestrator

> 通用学术论文、科研报告、技术报告与文献综述的 AI Agent 总控技能（兼容 **Codex**、**Antigravity** 与 **Claude Code**）。

本技能作为科研写作的单一顶层入口，负责先界定写作阶段、任务分级、技能预算与授权边界，再按需调度专业科研子技能，并在交付前执行数值、图表与引文核对，避免小任务触发重型流程或上下文膨胀。

## 核心特性

- **任务分级与技能预算**：
  - 轻量任务（单段润色、局部修辞、格式微调）：`0` 个额外技能，直接执行。
  - 中等任务（单节撰写、补做分析、重绘图表、引文核查）：最多 `1` 个最贴合的子技能。
  - 完整任务（从选题到成稿、全篇重构、系统审稿返修）：每阶段仅选 `1` 条主流程，仅在复核缺口明确时叠加独立检查。
- **显式授权边界**：明确区分可直接执行的只读/局部动作与必须先确认的高风险动作（耗时实验、装依赖、大改结构、对外提交）。
- **五阶段工作流**：建立基线 → 规划证据（严格区分已验证观察 / 推断解释 / 待检验假设）→ 按需调度 → 研究与写作 → 复核与交付。
- **通用研究证据与复核规范**：覆盖量化与实验陈述、定性/理论论证、四列引文核查表，不绑定任何单一学科或课程模板。
- **跨工具优雅降级**：在 Codex、Antigravity 或 Claude Code 中均可运行；若路由表中的某个子技能未安装或未启用，自动降级为读取本地参考资料或使用现有工具完成，不阻断流程。

## 效果展示（实测案例，已脱敏）

以下截图取自使用本总控技能完成的《Dijkstra 算法的优先队列性能研究》完整论文（已对页眉校名等个人/机构信息打码），展示从章节结构、文献证据对照、反常现象理论建模到配对统计推断与科研绘图的端到端交付效果：

<table>
  <tr>
    <td width="50%" align="center">
      <img src="./assets/showcase/01-structure-toc.png" alt="完整篇章目录结构" /><br />
      <sub><b>1. 完整学术架构</b>：中英摘要、研究问题、受控实验、统计复核、公开路网验证与复现附录</sub>
    </td>
    <td width="50%" align="center">
      <img src="./assets/showcase/02-motivation-evidence.png" alt="研究动机与文献证据对照表" /><br />
      <sub><b>2. 动机导向文献定位</b>：以表 2.1 将已有文献证据逐条映射到可检验实验问题</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="./assets/showcase/03-model-verification.png" alt="反常结果建模与理论载荷核对" /><br />
      <sub><b>3. 反常现象追踪与公式核对</b>：推导扩容载荷公式 (6.1)，与 30 组实测分配误差 &le; 0.78 KiB</sub>
    </td>
    <td width="50%" align="center">
      <img src="./assets/showcase/04-stats-and-plot.png" alt="12 种子配对统计推断与森林图" /><br />
      <sub><b>4. 严谨统计推断与定量图表</b>：12 种子双侧精确符号检验、96.14% 区间、Holm 校正与森林图</sub>
    </td>
  </tr>
</table>

## 目录结构

```text
paper-writing-orchestrator/
├── SKILL.md                       # 总控技能主入口（YAML frontmatter + 工作流与核对标准）
├── agents/
│   └── openai.yaml                # Codex UI 展示元信息与默认提示词
├── references/
│   ├── skill-routing.md           # 按科研阶段划分的专业技能路由表与按需扩展指南
│   └── evidence-review.md         # 量化、定性/理论及引文核对通用规范
├── assets/
│   └── showcase/                  # 脱敏论文交付效果截图
├── LICENSE
└── README.md
```

## 安装方式

### 1. 使用 `skills` CLI（通用）

```bash
npx skills add sweet11021101-png/paper-writing-orchestrator
```

### 2. Codex

```bash
git clone https://github.com/sweet11021101-png/paper-writing-orchestrator.git ~/.codex/skills/paper-writing-orchestrator
```

### 3. Antigravity

```bash
git clone https://github.com/sweet11021101-png/paper-writing-orchestrator.git ~/.gemini/config/skills/paper-writing-orchestrator
```

### 4. Claude Code

```bash
git clone https://github.com/sweet11021101-png/paper-writing-orchestrator.git ~/.claude/skills/paper-writing-orchestrator
```

> **提示**：如果你同时使用 Codex 与 Antigravity，只需克隆到其中一处，另一处建立目录联接（Windows `mklink /J`）或软链接（macOS/Linux `ln -s`）即可保持双端同步。

## 配套推荐子技能（可选按需安装）

本仓库仅包含总控入口与通用规范，不打包第三方子技能代码。路由表 [references/skill-routing.md](./references/skill-routing.md) 支持与以下开源科研技能按需协同：

- **端到端学术写作与审稿**：[Imbad0202/academic-research-skills-codex](https://github.com/Imbad0202/academic-research-skills-codex)（`academic-research-suite`）
- **八阶段深度调研溯源**：[199-biotechnologies/claude-deep-research-skill](https://github.com/199-biotechnologies/claude-deep-research-skill)
- **实验设计、统计与科学数据库**：[K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills)
- **社会科学实证与因果推断路由**：[brycewang-stanford/Auto-Empirical-Research-Skills](https://github.com/brycewang-stanford/Auto-Empirical-Research-Skills)
- **AI/ML 自主研究与论文写作**：[Orchestra-Research/AI-Research-SKILLs](https://github.com/Orchestra-Research/AI-Research-SKILLs)

## License

[MIT](./LICENSE)
