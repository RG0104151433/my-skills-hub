# My Skills Hub

> 一个个人 Agent Skills 收藏仓库：自己编写的技能，加上从网上收集、整理和二次编辑的技能，统一按 `SKILL.md` 规范归档。

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Skills](https://img.shields.io/badge/skills-68-brightgreen.svg)
![Format](https://img.shields.io/badge/format-SKILL.md-8a2be2.svg)

---

## 这是什么

这里存放我在日常使用 AI 编程助手 / Agent 过程中沉淀下来的技能（Skills）。
技能是一份带 frontmatter 的 Markdown 指令文档，告诉 Agent **在什么场景下、按什么流程、产出什么结果**。
仓库里的内容大致分两类：

| 类型 | 说明 |
| --- | --- |
| **自研** | 从问题出发自己设计、编写和维护的技能（`algo-implicit-heuristics`），带完整文档、示例与校验脚本 |
| **收集整理** | 来自开源社区的技能：其一为已按 OpenCode `SKILL.md` 规范二次整理的前端/视频技能包（41 个），其二为从 GitHub 原样归档进 `技能/_下载/` 的第三方技能仓库（7 个仓库，含 26 个 `SKILL.md`） |

所有技能都遵循 [Agent Skills](https://agentskills.io/) 的通用约定：目录名与 `name` 字段一致，入口为 `SKILL.md`，可以放进任意支持该规范的 Agent 的 skills 目录中使用。

---

## 仓库结构

```text
my-skills-hub/
├── .gitignore
├── LICENSE
├── README.md                              # 本文件
│
├── algo-implicit-heuristics/              # 【自研】算法认知的隐性启发
│   ├── skills/
│   │   └── algo-implicit-heuristics/
│   │       ├── SKILL.md                   #   技能入口（教学层 + 诊断层 + 执行层）
│   │       └── scripts/check_lesson.py    #   讲稿可机器校验部分
│   ├── docs/                              #   设计、路线图、分析文档
│   ├── examples/                          #   两个完整讲解示例
│   ├── lessons/                           #   真实题目讲义与验证脚本
│   ├── tests/                             #   校验脚本的测试与 fixtures
│   ├── .github/workflows/ci.yml           #   CI
│   ├── CHANGELOG.md / CONTRIBUTING.md / HANDOFF.md
│   ├── LICENSE                            #   该子项目独立 MIT 协议
│   ├── 算法教学技能优化点记录.md
│   └── README.md
│
├── opencode若干前端绘图技能（原始）/        # 【收集整理】前端 / 动画 / 视频生成技能包（41 个）
│   ├── README-技能安装说明.md              #   安装与权限配置说明
│   ├── opencode.json                      #   OpenCode 技能权限配置
│   ├── scripts/check_skills.py            #   技能格式批量校验
│   └── .opencode/skills/                  #   41 个技能
│       ├── gsap-*/                        #   GSAP 动画（8）
│       │   ├── gsap-core
│       │   ├── gsap-timeline
│       │   ├── gsap-scrolltrigger
│       │   ├── gsap-plugins
│       │   ├── gsap-react
│       │   ├── gsap-frameworks
│       │   ├── gsap-performance
│       │   └── gsap-utils
│       ├── remotion-*/                    #   Remotion 视频（13）
│       │   ├── remotion-create / remotion-docs / remotion-studio
│       │   ├── remotion-best-practices / remotion-render / remotion-upgrade
│       │   ├── remotion-captions / remotion-maps / remotion-markup
│       │   ├── remotion-multimedia / remotion-interactivity / remotion-saas
│       │   └── remotion-to-hyperframes
│       ├── hyperframes*/                  #   HyperFrames 视频引擎（9）
│       │   ├── hyperframes / hyperframes-core / hyperframes-cli
│       │   ├── hyperframes-animation / hyperframes-audio / hyperframes-creative
│       │   └── hyperframes-keyframes / hyperframes-registry / hyperframes-studio
│       └── 其他创作类技能（11）
│           ├── embedded-captions          #   嵌入式字幕 / 动态排版
│           ├── faceless-explainer         #   无出镜解说视频
│           ├── figma                      #   Figma 内容导入
│           ├── general-video              #   通用视频流水线
│           ├── media-use                  #   素材（BGM/SFX/图片/配音）解析
│           ├── motion-graphics            #   动态图形
│           ├── music-to-video             #   音乐可视化
│           ├── pr-to-video                #   PR 转视频
│           ├── product-launch-video       #   产品发布视频
│           ├── slideshow                  #   幻灯片式视频
│           └── talking-head-recut         #   口播视频重剪
│
└── 技能/_下载/                            # 【原样归档】从社区拉取的第三方技能仓库（7 个仓库，26 个 SKILL.md）
    ├── anki-card-skill/                   #   Anki 制卡技能（anki-expert）
    ├── anthropics-skills/                 #   Anthropic 官方示例与文档处理技能集（20 个 SKILL.md）
    ├── book-to-skill/                     #   将书籍/长文转换为可复用技能
    ├── learn-from-materials/              #   基于参考资料生成学习指南与技能
    ├── learning-planner-skill/            #   先诊断再规划的学习路线技能
    ├── mermaid-skill/                     #   Mermaid 图表生成技能（.claude/skills/mermaid/）
    └── socratic-workshop/                 #   苏格拉底式对话学习导师技能
```

> 目录名 `opencode若干前端绘图技能（原始）` 保留了最初整理时的命名，表示这是一份「原始收集版」技能包；`技能/_下载/` 保留了社区原仓完整目录（含各自的测试、文档与许可证）。

---

## 技能一览

### 自研：algo-implicit-heuristics

**算法认知的隐性启发** —— 一个平台无关的算法题讲解技能。
它不直接给题解，而是通过并行案例、参数微调和命名渗透，让「这题该想什么」的判断自己长出来；同时用行为信号诊断学习者卡在「前置概念缺失」还是「校准误差」。

- 适用：力扣 / LeetCode 讲题、算法面试准备、把题解改写成概念课
- 不适用：只要代码、报错调试、复杂度推导、API 查询
- 配套：`check_lesson.py` 可校验讲稿结构，CI 已接入

快速开始：

```text
用隐性启发讲讲这道题：<题目描述>
```

详细设计见 [`algo-implicit-heuristics/README.md`](algo-implicit-heuristics/README.md)。

### 收集整理：OpenCode 前端绘图 / 视频技能包

| 来源 | 技能 | 用途 |
| --- | --- | --- |
| [greensock/gsap-skills](https://github.com/greensock/gsap-skills) | `gsap-*` × 8 | GSAP 核心 API、时间线、ScrollTrigger、插件、React 集成与性能 |
| [remotion-dev/skills](https://github.com/remotion-dev/skills) | `remotion-*` × 13 | 用 React 创建、渲染、字幕、地图、交互式视频 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | `hyperframes*` 及创作类技能 | HTML 合成、关键帧、音频、素材、动态图形与成片流水线 |

这些技能按 OpenCode 的 `SKILL.md` 规范整理过：frontmatter 只保留 `name` / `description` / `license` / `compatibility` / `metadata` 等字段，`name` 与目录名一致。

### 原样归档：社区下载技能（`技能/_下载/`）

| 目录 | 上游仓库 | 技能数 | 用途 |
| --- | --- | ---: | --- |
| `anki-card-skill/` | [gong1414/anki-card-skill](https://github.com/gong1414/anki-card-skill) | 1 | 生成支持 CJK 与层级标签的 Anki `.tsv`/`.apkg` 记忆卡 |
| `anthropics-skills/` | [anthropics/skills](https://github.com/anthropics/skills) | 20 | Anthropic 官方技能库（含 `docx`/`pdf`/`pptx`/`xlsx`、文档协作、前端/画布设计、`skill-creator` 等，含 `template/`） |
| `book-to-skill/` | [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 1 | 将书籍或长篇资料拆解转化为结构化 Agent Skill |
| `learn-from-materials/` | [dmoshehun-prog/learn-from-materials](https://github.com/dmoshehun-prog/learn-from-materials) | 1 | 基于输入学习材料生成系统化学习包与展示模板 |
| `learning-planner-skill/` | [kayaduster607-jpg/learning-planner-skill](https://github.com/kayaduster607-jpg/learning-planner-skill) | 1 | 先通过 10–15 题诊断起点，再生成个性化学习路线 |
| `mermaid-skill/` | [WH-2099/mermaid-skill](https://github.com/WH-2099/mermaid-skill) | 1 | 生成各类 Mermaid 图表（位于 `.claude/skills/mermaid/`） |
| `socratic-workshop/` | Socratic Workshop | 1 | 苏格拉底式对话导师，通过向 AI 讲解概念来检验掌握程度 |

> 使用 `技能/_下载/` 中的技能时，直接取对应含 `SKILL.md` 的技能目录（例如 `技能/_下载/anki-card-skill/anki-expert/`、`技能/_下载/anthropics-skills/skills/<name>/`、`技能/_下载/mermaid-skill/.claude/skills/mermaid/` 或根目录即含 `SKILL.md` 的仓库目录）即可。

---

## 如何使用

### 方式一：项目级（推荐试用）

把整个仓库或某个技能目录放进项目，或直接在 `opencode若干前端绘图技能（原始）/` 目录内启动 OpenCode，它会从当前目录向上扫描 `.opencode/skills/*/SKILL.md`。

### 方式二：全局安装

把需要的技能复制到 Agent 的全局 skills 目录（不同工具路径略有差异）：

```bash
# OpenCode
mkdir -p ~/.config/opencode/skills
cp -r ".opencode/skills/"* ~/.config/opencode/skills/

# Claude Code / 兼容 Agent Skills 的工具
mkdir -p ~/.claude/skills
cp -r ".opencode/skills/"* ~/.claude/skills/

# 通用 Agent 目录
mkdir -p ~/.agents/skills
cp -r ".opencode/skills/"* ~/.agents/skills/
```

自研技能同理：

```bash
cp -r algo-implicit-heuristics/skills/algo-implicit-heuristics ~/.agents/skills/
```

### 方式三：直接引用

没有 skills 机制的工具，可以把 `SKILL.md` 的内容并入系统提示词，效果基本一致。

### 权限控制

`opencode若干前端绘图技能（原始）/opencode.json` 已给出按技能前缀放行的示例：

```json
{
  "permission": {
    "skill": {
      "gsap-*": "allow",
      "remotion-*": "allow",
      "hyperframes*": "allow"
    }
  }
}
```

把 `allow` 改成 `ask` 可在加载前询问，`deny` 可完全禁用。

更多安装细节见 [`README-技能安装说明.md`](opencode若干前端绘图技能（原始）/README-技能安装说明.md)。

---

## 维护约定

新增技能时，建议保持以下结构：

```text
<skill-name>/
├── SKILL.md          # 必需：frontmatter + 指令正文
├── references/       # 可选：按需加载的参考资料
├── scripts/          # 可选：可执行辅助脚本
└── assets/           # 可选：模板、字体、示例素材
```

- 目录名使用小写短横线（`^[a-z0-9]+(-[a-z0-9]+)*$`），并与 frontmatter 的 `name` 保持一致
- `description` 写清「什么时候用」和「什么时候不用」，这是 Agent 路由的主要依据
- 收集来的技能请保留原作者信息与许可证，二次修改请在 `NOTICE.md` 或技能 README 中说明
- 提交前可运行格式检查：

```bash
# check_skills.py 依赖 PyYAML
python -m pip install pyyaml
python "opencode若干前端绘图技能（原始）/scripts/check_skills.py"
python algo-implicit-heuristics/skills/algo-implicit-heuristics/scripts/check_lesson.py --help
```

---

## 许可证与致谢

本仓库中 **自研部分** 采用 [MIT License](LICENSE)。

**收集整理部分** 的版权归原作者所有，仓库内保留其原始许可证与署名信息：

- GSAP Skills — © GreenSock，MIT
- Remotion Skills — © Remotion，见各技能声明
- HyperFrames 及创作类技能 — © HeyGen，见各技能声明
- `talking-head-recut` — 改编自 [notedit/vtake-skills](https://github.com/notedit/vtake-skills)，MIT，署名见该技能内 [`NOTICE.md`](opencode若干前端绘图技能（原始）/.opencode/skills/talking-head-recut/NOTICE.md)
- `技能/_下载/` 各仓库 — 分别遵守各自原仓许可证（如 MIT、Apache-2.0；其中 `anthropics-skills/skills/{docx,pdf,pptx,xlsx}` 等包含 Anthropic 专有使用条款），详见各子目录内的 `LICENSE` / `LICENSE.md` / `LICENSE.txt`
- `algo-implicit-heuristics` — 本仓库自研，见其独立 [LICENSE](algo-implicit-heuristics/LICENSE)

如果某份内容的使用侵犯了你的权益，欢迎提 Issue，我会尽快处理。

---

## 说明

- 本仓库主要用于个人学习与工作流沉淀，技能质量与适用性请自行评估。
- 部分技能依赖外部 CLI、API Key 或商业服务（如 HeyGen、Remotion 渲染环境），使用前请阅读对应 `SKILL.md` 的安装说明。
- 欢迎 Star、Fork，或通过 Issue / PR 交流。

---

## 相关仓库

同一时期的其他项目分别在各自仓库维护：

| 仓库 | 内容 |
| --- | --- |
| [oasis-front-end-game](https://github.com/RG0104151433/oasis-front-end-game) | 前端网页游戏《绿洲 · OASIS LEGACY》：1.0 原型（HTML/CSS/原生 JS + Canvas）与 2.0 重做版的剧本、数据契约及设计定义包。本仓库的 `opencode若干前端绘图技能（原始）/` 就是为它收集的前端绘图/动画/视频技能包，需要时按上文「如何使用」安装。 |
| [python-football-project](https://github.com/RG0104151433/python-football-project) | 国际足球分析课程项目：国家队动态 Elo 评级与时间回测。 |
| [intro-to-BD-final-project-12](https://github.com/RG0104151433/intro-to-BD-final-project-12) | 大数据导论第 12 组综合项目：NYC 黄色出租车 2024 Q2 数据清洗、聚类、预测、本地 RAG 核验与离线看板。 |
| [grade-2-at-ruixin](https://github.com/RG0104151433/grade-2-at-ruixin) | 大二上学习记录：课程复习、算法题、Python 学习、数据结构与 AI 课程自学包。 |
