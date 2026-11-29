---
name: sync-upstream
description: 从官方上游 sansan0/TrendRadar 拉取并合并更新到本地 fork。用户说同步上游、拉取上游更新、合并官方仓库、更新到最新上游版本时使用。基于 merge 保留本地定制与提交历史，冲突按「配置 / 模板 / 代码」分类处理；不 rebase、不 reset --hard、不 force push、不自动 push。
---

# 同步上游更新（sansan0/TrendRadar）

## 仓库背景（已确认，不要改动这些约定）

- `origin`：本地 fork `https://github.com/1411430556/TrendRadar1`，本地分支 `master` 跟踪 `origin/master`
- `upstream`：官方 `https://github.com/sansan0/TrendRadar`，**默认分支是 `master`（不是 main）**
- 历史同步全部使用 `git merge upstream/master` 产生合并提交，本地通常已领先上游上百个提交，**永远不会是 fast-forward**
- 环境：Windows PowerShell 5.1，不支持 `&&`；命令必须分条执行，或写成 `cmd1; if ($?) { cmd2 }`
- 可用环境：`python`（3.13，已装 PyYAML）、`git` 2.56；**未安装 uv 和 pytest**，校验命令不要默认带 `uv run` / `pytest`

## 执行顺序

### 1. 确认远端配置
```
git remote -v
```
若缺少 upstream：
```
git remote add upstream https://github.com/sansan0/TrendRadar.git
```

### 2. 检查工作区（必须先做）
```
git status -sb
```
- 干净（只有 `## master...origin/master`）→ 进入第 3 步
- 有 `M` / `??` → 进入「本地有未提交改动」分支，**不要直接 merge**

### 3. 只拉取远端引用（不动本地文件）
```
git fetch upstream --prune
git rev-list --left-right --count HEAD...upstream/master
```
输出两个数字 `A B`：A 为本地独有提交数（通常 100+），B 为上游待合并提交数。
- B = 0 → 已与上游同步，直接结束并告知用户
- B > 0 → 继续

### 4. 预览上游改动
```
git log --oneline HEAD..upstream/master
git diff --stat HEAD...upstream/master
```
重点看这些文件是否被改动，决定后续冲突策略：
`config/config.yaml`、`config/*.en.*`、`config/frequency_words.txt`、`trendradar/**`、`version`、`version_configs`、`pyproject.toml`、`uv.lock`

### 5. 冲突预检（不修改工作区）
```
git merge-tree --write-tree --name-only HEAD upstream/master
```
输出只有一行树哈希 → 无冲突。若额外出现 `CONFLICT` 行或文件名、退出码为 1 → 存在冲突，先按第 7 步分类判断，再执行合并。

### 6. 合并
```
git merge upstream/master --no-ff -m "合并上游 sansan0/TrendRadar 更新"
```
- 合并信息必须用中文，遵循 `.trae/rules/git-commit-message.md`；实际改动较大时在正文补充合并了哪些模块
- 禁止 `git merge --ff-only`（本地始终领先，必然失败）；禁止 rebase（会改写大量本地提交）
- 无冲突 → 跳到第 8 步
- 有冲突 → 进入第 7 步，**不要 commit**

### 7. 冲突处理策略

先 `git status -sb` 列出冲突文件，再逐个 `git diff -- <file>` 看两边意图。**禁止对整体使用 `git checkout --theirs .` / `--ours .`**。

按类型处理：

| 类型 | 文件 | 策略 |
| --- | --- | --- |
| 个人定制数据 | `config/config.yaml`、`config/frequency_words.txt`、`config/search_queries.txt`、`config/ai_interests.txt`、`config/timeline.yaml`、`config/ai_*_prompt.txt` | **保留本地内容**，同时吸收上游新增字段/条目 |
| 本地私有定制 | `config/custom/**` | 一律保留本地 |
| 英文模板 | `config/*.en.*` | 以上游为准 |
| 版本清单 | `version`、`version_configs`、`version_mcp` | 以上游为准 |
| 依赖与锁 | `pyproject.toml`、`uv.lock` | 以上游为准（除非本地新增了依赖，需合并保留） |
| 代码与文档 | `trendradar/**`、`mcp_server/**`、`editor/**`、`tests/**`、`README*.md`、`docker/**`、`.github/**` | 以上游为准；本地确有修复时才手工合并 |

解决后逐个标记，禁止 `git add -A`：
```
git add <具体文件路径>
```

**合并后版本号一致性检查（必做）**
- `config/*` 头部注释 `# Version: x.y.z` 应与 `version_configs` 中同名文件版本对齐；确实保留了旧配置结构时可暂不提升，但必须在汇报中说明
- 程序版本三处必须一致：`version`、`pyproject.toml` 的 `version`、`trendradar/__init__.py` 的 `__version__`
- 不一致说明漏合并或漏改，需排查后再提交

### 8. 校验（合并后、提交前）

```
python -c "import yaml; [yaml.safe_load(open(p, encoding='utf-8')) for p in ('config/config.yaml', 'config/config.en.yaml', 'config/timeline.yaml')]; print('yaml ok')"
python -m compileall -q trendradar mcp_server
```
- 两条都通过才算合并可用
- 若后续确认环境已装 pytest，再补 `python -m pytest -q`

合并失败或校验不通过且无法快速修复时，可回退到合并前：
```
git merge --abort
```

### 9. 收尾

```
git stash list
git status -sb
```
- 若第 2 步用过 stash，先 `git stash pop`；发生冲突按正常冲突流程处理，**不要丢弃 stash 记录**
- 汇报内容：合并了哪些上游提交、动了哪些文件、冲突如何处理、版本号变化（旧 → 新）、校验结果、当前与上游/远端的同步状态
- **不自动 push**。用户明确要求时才 `git push origin master`，且先确认

## 本地有未提交改动时的处理

先用状态和差异定位改动范围：
```
git status -sb
git diff
git diff -- <file>
```
然后列出方案，**等用户选择后再执行**，禁止擅自 commit 或丢弃：

1. **stash（默认推荐，可逆）** — `git stash push -u -m "同步上游前暂存"`
2. **导出补丁** — `git diff > backup.patch`，合并后 `git apply backup.patch`
3. **commit** — 仅当用户明确要把改动固化为正式提交
4. **丢弃** — `git checkout -- .`、`git clean -fd`，必须用户明确确认不可逆后才执行

## 禁止事项

- `git rebase`、`git reset --hard`、`git push --force`
- 自动 commit 用户的未完成改动
- 用 `--ours` / `--theirs` 整体覆盖文件
- 在用户未要求时执行 push
- 合并上游后仍保留旧版本号却不告知用户
