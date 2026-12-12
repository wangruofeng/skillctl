---
name: rf-commit-push
description: "用户要求提交代码、博文或其他仓库改动时使用。提交前先同步已有上游、审查目标变更、运行相关检查并创建本地 Git 提交。仅在明确要求推送时执行 push。"
version: 1.2.0
---

# Git 提交与按需推送

- “提交一下”、commit 或单独调用本技能，默认只创建本地提交。
- “提交并推送”执行提交与推送。仅要求推送时只检查和推送已提交的改动，不暂存或提交工作区文件。
- 普通提交不改版本号。仅在明确要求发版或升级版本时，按项目规则更新版本文件和相关锁文件，检查差异。不默认递增 minor，不顺带打标签或发布。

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

排除真实密钥和凭证，不在输出中展示内容。确认二进制资源是否属于目标，范围确有歧义时只询问不确定的部分。记录用户原有暂存状态，包括部分暂存的文件。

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

**远端目标分支确实不存在**时没有可 pull 的分支：先 fetch 确认这是首次发布，明确说明这一事实，再按已授权的目标分支提交并首次 push；不要伪称已经 pull，也不要擅自改拉其他分支。仅本地提交且没有远端时无需拉取。配置了多个远端且目标不明时先澄清。

## 分类审查

- 按实际差异检查代码、脚本和配置的逻辑、安全、性能及项目约定，运行相关测试或构建。检查新文件内容和文档引用。混合提交分别检查代码与博文。
- 仅修复本次引入、会阻断提交且修法明确的问题。修复后复查差异并重跑相关检查。非阻断建议单列，不扩大提交范围。
- 对使用以下工具的技术博客仓库，仅处理本次目标中的 `src/content/**/*.md`。在仓库根目录按标点、中文与英文数字间距、术语大小写的顺序检查，再核对媒体路径。其他仓库沿用自身规范。

```bash
python3 .claude/skills/rf-zh-punctuation/check.py "$file" --fix
node .claude/skills/rf-zh-alnum-spacing/zh-alnum-spacing.cjs "$file"
node .claude/skills/rf-term-capitalization/term-caps.cjs "$file"
python3 .claude/skills/rf-blog-dir-organize/scripts/organize.py "$file" --dry-run
```

逐文件设置 `file`。仅在整篇文章都属于本次提交且允许修正时运行写入命令，否则只读审查。确认本地媒体引用采用 `./imgs/`，资源存在。仅修正目标路径，避免顺带移动其他文章。检查完重新查看 diff。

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

用户已明确要求提交时，可直接使用基于实际 diff 生成的 message；无关改动保持原状。

## 3. 暂存（stage）

- 默认只**暂存相关文件**，按需 `git add <具体文件>`，避免无脑 `git add -A`
- 只有在确认所有改动确实都属于本次提交时，才用 `git add -A`
- 新增的文件记得显式 `git add`

提交前检查 `git diff --cached --check` 和目标差异。若有无关的已暂存内容，普通 commit 会将其一起提交。目标为整文件时可用 `git commit --only -m "<message>" -- <目标路径>`，该命令会包含目标路径的工作区内容。部分暂存时不要这样做，使用隔离的临时索引或先澄清范围，保留原暂存边界。

## 4. 提交（commit）

```bash
git commit -m "<message>"
# 多行 message 用多个 -m
git commit -m "<type>(<scope>): <subject>" -m "<body>"
```

- 创建新提交，不擅自 amend。钩子失败时按报错诊断修复，复查钩子修改的文件并重新提交，不使用 `--no-verify`。
- 用 `git log -1 --stat` 和 `git status --short --branch` 确认目标文件已提交、无关改动及其暂存状态未变。没有目标改动时不创建空提交。
- 未要求推送时到此结束，报告短哈希、摘要、检查结果和剩余改动。没有远端也能本地提交。

## 5. 仅按明确要求推送

检查当前分支、上游和远端，确认待推送提交都在授权范围内。有上游时可用 `git log --oneline @{u}..HEAD` 检查。无上游时先核对目标远端和分支。没有远端、处于 detached HEAD 或目标不明确时暂停推送，保留本地提交。

```bash
git push
# 无上游且已确认目标时改用
git push -u <remote> <branch>
```

- 遇到非快进拒绝，先 fetch 检查分叉。按项目约定和授权处理，保护本地改动，按同步流程重新拉取并校验，不强推。冲突解决后重新检查。
- 不擅自切换、创建或删除分支，不用破坏性命令清理工作区。
- 核验推送结果，分别报告本地提交与远端状态、目标分支及摘要。推送失败时保留本地提交并说明原因。
