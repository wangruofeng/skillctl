---
name: rf-commit-push
description: "提交前先 pull 最新代码，审查并合并改动后创建 git commit，再推送。仅当用户明确同时要求 commit 和 push 时使用。"
version: 1.1.0
---

# Git 提交并推送

分析当前仓库改动，生成规范的 commit message，依次执行 **保护本地改动 → pull 最新代码 → 恢复并合并改动 → 校验 → 暂存 → 提交 → 推送**。全程先看再动，不盲目 `git add -A`。

## 前置检查（动手前先看清楚）

1. **确认在 git 仓库内**：当前目录是否属于某个 git 仓库？不是则停止并告知用户。
2. **查看改动全貌**：
   ```bash
   git status          # 哪些文件变了（已暂存 / 未暂存 / 未跟踪）
   git diff            # 未暂存的具体改动
   git diff --staged   # 已暂存的具体改动
   ```
3. **识别敏感文件**：在改动里扫描并**主动提示用户确认**，不要直接提交：
   - 密钥 / 凭证：`.env`、`*.pem`、`*.key`、`id_rsa`、`credentials`、`secrets`
   - 私有配置：`.claude/settings.local.json`、`.npmrc`、`.netrc`
   - 大文件或二进制：图片、视频、数据集、`*.log`、`node_modules`、`dist/`、构建产物
   - 检查 `.gitignore` 是否已覆盖这些

> 如果发现敏感文件，**停下来询问用户**：是否要提交？是否应该加入 `.gitignore`？得到明确答复再继续。

## 1. 提交前先同步远端（必做）

**在创建本次任何 commit 之前，先成功执行 pull。** 不能先提交、尝试 push，被拒后才补 pull；只执行 fetch 或查看 origin/main 不能替代 pull。也不要为了清理工作区而先创建临时 WIP commit。

1. 确认当前分支、远端和 upstream；已有 upstream 时拉取该 upstream，不默认把其他分支的 main 合进来。若有未完成的 merge／rebase，先检查并完成或妥善处理当前操作，不叠加新的 pull。
2. 工作区有未提交改动时，先检查目标范围，保存所有可能被 pull 影响的已暂存、未暂存和未跟踪文件。可用命名 stash，记录其准确引用；必要时另存冲突文件副本。不要忽略无关改动，也不要把凭据或被忽略的重要文件误纳入备份或提交。
   ```bash
   git stash push -u -m "pre-pull backup for commit-push"
   # 记录本次创建的 stash 引用；后续只操作这份备份
   git rev-parse stash@{0}
   ```
3. **执行 pull**。默认使用 rebase 同步尚未发布的本地提交：
   ```bash
   git pull --rebase
   # 已确认远端与同名分支存在、但没有 upstream 时：
   git pull --rebase <remote> <branch>
   ```
   项目明确要求 merge 策略时遵循项目约定，仍须在本次提交之前完成同步。遇到网络或认证失败时先解决，不能跳过 pull 继续 commit／push。若 rebase 会重写需保留的已发布历史，改用合适的 merge 策略，不强推。
4. 有备份时，使用记录的准确 stash 引用恢复，例如 `git stash apply --index <stash引用>`；恢复暂存状态失败时检查索引和冲突后妥善恢复。处理 pull 及本地恢复产生的冲突，按内容合并，不能整文件选 ours／theirs 而丢失另一方有效变更。未跟踪文件重名时从备份恢复并逐项核对。备份在恢复确认前保持可用。
5. 重新检查 `git status`、`git diff`、`git diff --staged`，确认远端更新、本地目标改动和无关工作均保留，且无未解决冲突；对**合并后的最终状态**运行适当校验，再拟定提交信息。确认任务完成后仅清理本次生成且已安全恢复的备份，勿操作用户其他 stash。

**远端目标分支确实不存在**时没有可 pull 的分支：先 fetch 确认这是首次发布，明确说明这一事实，再按已授权的目标分支提交并首次 push；不要伪称已经 pull，也不要擅自改拉其他分支。无远端或分支目标不明时先说明并澄清。

## 2. 生成 commit message

基于 `git diff`（不仅是文件名）归纳**做了什么、为什么**，遵循 **Conventional Commits**：

```
<type>(<scope>): <subject>

<body 可选，说明动机/背景>
```

- **type**：`feat`(新功能) / `fix`(修 bug) / `refactor`(重构) / `perf`(性能) / `docs`(文档) / `test`(测试) / `chore`(杂项) / `style`(格式) / `ci`(CI) / `build`(构建)
- **subject**：祈使句、中文优先、≤50 字、句末不加句号
- **scope**：可选，标识影响范围（模块/组件名）
- 改动较多但同主题，用一句概括 subject + body 分点说明；改动跨越多个不相关主题，**建议用户拆成多次提交**而不是混在一起

用户已明确要求 commit 和 push 时，可直接使用基于实际 diff 生成的 message；如果提交范围不清或包含无关改动，先停下确认目标文件。

## 3. 暂存（stage）

- 默认只**暂存相关文件**，按需 `git add <具体文件>`，避免无脑 `git add -A`
- 只有在确认所有改动确实都属于本次提交时，才用 `git add -A`
- 新增的文件记得显式 `git add`

## 4. 提交（commit）

```bash
git commit -m "<message>"
# 多行 message 用多个 -m
git commit -m "<type>(<scope>): <subject>" -m "<body>"
```

- 执行 commit 前确认本轮 pull 已成功完成、本地恢复与冲突处理已完成、最终校验通过；不满足则不提交。
- 提交后用 `git log -1 --stat` 确认本次提交内容符合预期
- 提交失败（如 pre-commit hook 拦截、lint 报错）：**不要** `--no-verify` 强推，先看报错、修复后重新提交，除非用户明确要求跳过

## 5. 推送（push）

```bash
git push                          # 有上游分支时
git push -u origin <branch>       # 当前分支无上游时，设置并推送
```

- 提交前已 pull，但其后远端仍可能有并行提交。若 push 因 non-fast-forward 被拒，再次 pull、处理冲突并校验后重试正常 push；这是并发更新的补救，不是替代提交前 pull 的默认流程。不要强推，也不要跳过检查盲目循环重试。
- 推送完成后报告：**推送到的分支、远端仓库、本次提交摘要**。

## 边界（不做什么）

- ❌ 不擅自创建 / 切换 / 删除分支（除非用户要求）
- ❌ 不擅自 `git push --force`（危险操作，必须用户明确同意）
- ❌ 不擅自执行 `git reset --hard` / `git clean` 等破坏性命令
- ❌ 不绕过 hook 强行提交
- ✅ 若改动为空、没有远端、或处于 detached HEAD，停止并告知用户

## 一句话流程

`看 diff → 扫敏感文件 → 保护本地改动 → pull 最新代码 → 恢复并解决冲突 → 最终校验 → 拟 message → 按需 add → commit → push → 报告结果`

> 用户明确要求 commit 和 push 即授权先正常拉取并合并远端更新，再暂存、提交并推送目标改动；遇到目标范围不清、敏感文件、force push 或其他高风险操作时停止并询问。
