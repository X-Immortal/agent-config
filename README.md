# Agent 配置与资源

集中管理跨项目、跨宿主（Antigravity、Codex 等）可复用的工程规范、对话准则与 Agent Skills。

## 分层架构与内容导航

仓库按**常驻极薄、细节按需渐进加载**的四层结构组织：

1. **入口基线**：[AGENTS.md](AGENTS.md) — 通用 Git 约定、协作视角、授权边界与下层规范的触发条件；各宿主入口（如 `GEMINI.md`、`~/.codex/AGENTS.md`）按自身模型特性与运行环境裁剪选用，不强求完全一致。
2. **行为准绳**：
   - [GenSE/guidelines/engineering-discipline.md](GenSE/guidelines/engineering-discipline.md) — 开发与重构时的步幅、设计/防御克制、质量内建与文档纯粹性底线；
   - [writing/guidelines/conversation-writing.md](writing/guidelines/conversation-writing.md) — 工程对话的抽象层级、动作对象与事实边界规范。
3. **Skill 摘要与路由**：各 `SKILL.md` 保持精简，提供核心原则摘要与阶段/技术栈路由表（`naming-discipline` 与 `clean-pdf` 为独立专项写作 Skill）。
4. **按需参考细则**：位于各 Skill 的 `references/` 目录，拆分为**通用工程/流程细则**与**可组合的技术栈模块**，仅在涉及对应阶段或技术栈时读取。

| 目录 / 文件 | 内容与用途 |
| --- | --- |
| [AGENTS.md](AGENTS.md) | 通用开发约定与协作基线 |
| [GenSE/guidelines](GenSE/guidelines/) | 工程执行与行为准则 |
| [GenSE/skills](GenSE/skills/) | 全流程工作流（`gense-workflow`）及前后端、配置运维规范（`backend-engineering`、`frontend-engineering`、`devops-and-config`） |
| [writing/guidelines](writing/guidelines/) | 日常工程对话表达规范 |
| [writing/skills](writing/skills/) | 持久化文字规范（`naming-discipline`）与简洁风 PDF 规范（`clean-pdf`） |
| [third-party](third-party/README.md) | 第三方前端/设计 Skills、上游来源、固定提交、许可证与本地适配说明 |

## 部署与接入方式

### 1. 接入全局规则

从 [AGENTS.md](AGENTS.md) 挑选需要的条目放入对应宿主的全局规则文件（例如 Antigravity 的 `~/.gemini/config/GEMINI.md`、Codex 的 `~/.codex/AGENTS.md`），再补充各自宿主的运行环境约定（如 WSL/PowerShell 选择、文档处理的 Python 偏好）与针对模型偏差的纠偏约束。

需要启用准则文件时，在全局规则中注明按需读取路径：

```text
处理功能开发、架构调整或代码重构前，读取：
<仓库绝对路径>/GenSE/guidelines/engineering-discipline.md

处理工程任务的对话交流前，读取：
<仓库绝对路径>/writing/guidelines/conversation-writing.md
```

### 2. 挂载 Skills

- **Antigravity（通过 `skills.json` 登记父目录）**

  在 `~/.gemini/config/skills.json` 中直接登记仓库内的三个 Skill 父目录（Windows 下路径使用 `D:/...` 正斜杠），改仓库即实时生效，无需逐个建链接，也能避开 Windows 下目录扫描不穿透 `<JUNCTION>` 的问题：

  ```json
  {
    "entries": [
      { "path": "<仓库绝对路径>/GenSE/skills" },
      { "path": "<仓库绝对路径>/writing/skills" },
      { "path": "<仓库绝对路径>/third-party/web-frontend" }
    ]
  }
  ```

- **Codex 及其他从 `skills/` 扫描的 Agent（建立目录链接）**

  将 `GenSE/skills/*`、`writing/skills/*` 与 `third-party/web-frontend/*` 下的 Skill 目录链接到目标 Agent 的 `skills/` 目录（如 `~/.codex/skills/`）；不支持链接的工具直接复制完整目录：

  - **Linux / macOS / WSL（符号链接）**：

    ```bash
    repo_root='/absolute/path/to/agent-config'
    skill_root="$HOME/.codex/skills"
    mkdir -p "$skill_root"

    for dir in \
      "$repo_root"/GenSE/skills/* \
      "$repo_root"/writing/skills/* \
      "$repo_root"/third-party/web-frontend/*; do
      [ -d "$dir" ] || continue
      ln -sfn "$dir" "$skill_root/$(basename "$dir")"
    done
    ```

  - **Windows 原生目录（PowerShell 目录联接）**：对上述三个父目录下的各 Skill 子目录执行 `New-Item -ItemType Junction -Path "$skillRoot\<skill>" -Target "$dir"`。

## 路径、依赖与版本维护

- **路径基准**：文档中的相对链接以所在文档为基准；Skill 内的资源路径及 `<skill-base-dir>` 以对应 `SKILL.md` 所在目录为基准，执行结果输出到当前目标项目。
- **运行依赖**：文档生成、格式转换与 PDF 逐页检查优先通过 Python（如 `uv run --with ...`）完成；`ui-ux-pro-max` 依赖 Python 3；`impeccable` 首次执行时由启动器下载并校验平台引擎。
- **版本维护**：直连当前工作区时，未提交改动和分支切换会直接影响已挂载的 Skill；需要稳定版本时，可将挂载路径指向固定提交的独立 `git worktree` 或 checkout。移动仓库位置后同步更新全局规则与 `skills.json` / 软链接。

第三方资源的固定提交、适配方式与许可证见 [第三方 Skills 说明](third-party/README.md)。
