# rawnex-agent-skills

我日常使用和持续整理的 Agent Skills 合集：包含架构图、UI/UX 设计、工程规范、工作流、中文写作和辅助生产力技能，以及部分用于参考的上游资料。

## 我的推荐技能

### 首选：UI/UX 设计

**`skills/design/ui-ux-pro-max-skill-main/`** 是我最推荐的技能。它覆盖 UI/UX 设计、设计系统、页面与组件规范、字体与配色、响应式布局以及多种前端技术栈，适合在开发过程中直接作为设计决策参考。

如果主要目标是完善页面视觉和交互体验，建议优先使用这个技能；`hallmark` 适合作为页面风格、重设计和视觉审查的补充。

### 其他常用技能

| 目录 | 用途 |
| --- | --- |
| `skills/design/ui-ux-pro-max-skill-main/` | **强烈推荐**：UI/UX、设计系统、视觉规范和前端实现参考 |
| `skills/design/hallmark/` | 页面重设计、视觉审查和浏览器 lint |
| `skills/architecture/archify/` | 架构图、工作流图、时序图、数据流和生命周期图 |
| `skills/develop/java-coding-standards/` | Java/Spring Boot 编码规范与代码评审 |
| `skills/engineering/claudex-loop/` | Claude Code 与 Codex 协作工作流 |
| `skills/engineering/mattpock-skills/` | Matt Pocock 工程实践技能集合 |
| `skills/methodology/qiushi-skill/` | 问题分析和方法论工具 |
| `skills/writing/little-world-storyteller/` | 0–1 岁宝宝中文睡前故事创作 |
| `catalogs/awesome-codex-skills/` | Codex 技能精选资料 |
| `catalogs/awesome-design-md/` | 设计系统和 DESIGN.md 参考资料 |

## 目录结构

```text
skills/
├── architecture/
├── design/
├── develop/
├── engineering/
├── methodology/
└── writing/
catalogs/
├── awesome-codex-skills/
└── awesome-design-md/
```

各项目保留自己的 `README`、`SKILL.md`、`references/`、脚本、示例和许可证说明。使用前请进入对应目录，按照项目自身文档执行；不要假设所有技能共享同一套运行环境。

## 使用建议

- **UI/UX 设计优先从 `skills/design/ui-ux-pro-max-skill-main/` 开始。**
- 架构和系统可视化使用 `skills/architecture/archify/`。
- Java/Spring Boot 项目使用 `skills/develop/java-coding-standards/`。
- 只提取单个技能时，将包含 `SKILL.md` 的目录复制到对应 Agent 的 skills 目录。
- 完整项目可能依赖 Node.js、Python、浏览器或其他工具，请先阅读该项目自己的 README。

## 来源与授权

- `skills/writing/little-world-storyteller/` 为本仓库维护者原创。
- 其余项目来自互联网收集或上游仓库，原作者、版权和许可证声明应继续保留。
- 根仓库不等于对所有嵌套内容授予统一许可证；请以各目录的 `LICENSE`、`README` 和来源说明为准。
- 涉及第三方资料、品牌、图片、字体和设计文档时，使用前请确认相应授权。
- `catalogs/` 主要用于资料索引和参考，不建议整体作为默认可安装技能集合。
