# hair

面向 Claude Code 的 Agent Skills 集合，同时兼容 Codex、Cursor、OpenCode 等支持 [Agent Skills 规范](https://agentskills.io) 的编码 agent。

## 包含的 Skills

| Skill | 用途 |
| --- | --- |
| `architecture-sense` | 在已有代码上添加功能或修复缺陷前做架构审视：识别职责错位、高耦合、重复逻辑与缺失的扩展点，决定原地修改、先重构再修改还是结构性重构 |
| `cpp-developer` | 编写、重构、审查、调试 C++ 代码；设计类层次与模块架构；处理 Qt 特有生命周期与信号槽问题 |
| `rust-developer` | 编写、重构、审查、调试 Rust 代码；设计模块架构与 trait 层次 |

## 安装

基于 [skills CLI](https://github.com/vercel-labs/skills)，需要 Node.js 22.20 及以上。

```bash
npx skills add paopaol/hair
```

命令会列出仓库中的 skills，并交互式询问安装哪些 skill、安装到哪个 agent（例如 `claude-code`）。

### 常用命令

```bash
# 安装全部 skill 到 Claude Code 的用户级目录（~/.claude/skills），所有项目可用
npx skills add paopaol/hair --skill '*' -a claude-code -g

# 只安装到当前项目（.claude/skills）
npx skills add paopaol/hair --skill '*' -a claude-code

# 只安装其中一个 skill
npx skills add paopaol/hair --skill cpp-developer -a claude-code

# 只查看仓库里有哪些 skill，不安装
npx skills add paopaol/hair --list
```

### 更新与移除

```bash
npx skills update
npx skills remove cpp-developer
```

## 本地开发

不必先推送到 GitHub，可以直接把仓库里的 `skills/` 目录当作来源：

```bash
npx skills add ./skills --list
npx skills add ./skills --skill cpp-developer -a claude-code
```

注意：项目级安装会在仓库根目录生成 `.claude/skills/` 和 `skills-lock.json`，发布前按需清理或加入 `.gitignore`。

新增 skill 时，创建 `skills/<name>/SKILL.md`，并在 frontmatter 中填写 `name` 和 `description`。`description` 决定 agent 何时自动加载该 skill，应写清楚触发场景。

复杂 skill 采用纯路由器结构：SKILL.md 只保留路由表，所有规则和细节放进 `references/`（核心约束与工作流程在 `core.md`），由 agent 按需读取。

## 发布

仓库推送到 GitHub 后，上面的 `npx skills add paopaol/hair` 即可使用：

```bash
git remote add origin git@github.com:paopaol/hair.git
git push -u origin main
```

仓库需对安装者可见；私有仓库需要安装者配置好 GitHub 认证。