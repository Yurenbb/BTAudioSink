# Git 维护与发版操作手册

面向本仓库当前维护者的日常速查手册。仓库根目录下所有命令都用 PowerShell 执行。

## 1. 仓库与分支约定

- `origin`：你的仓库 `https://github.com/Yurenbb/BTAudioSink.git`（代码和 Release 发布在这里）。
- `upstream`：原仓库 `https://github.com/lonelifox/BTAudioSink.git`（只用来同步原作者更新，平时推送不用它）。
- `main`：主分支，保持可发布状态。
- 功能分支：如 `feat/xxx`、`fix/xxx`，日常改代码都在分支上改。

**记住 CI 触发规则（决定推了之后会发生什么）：**

| 你推送了什么 | 会发生什么 |
|---|---|
| 推普通分支（如 `feat/xxx`） | **不会触发 CI**，只是备份代码 |
| 推 `main` | 触发 CI 跑编译和体检，产物在 Actions 页面下载，**不会发布 Release** |
| 推 `v` 开头的标签（如 `v1.3.2`） | 触发完整 CI：打安装包 + 绿色 zip，自动创建 GitHub Release 并上传附件 |

## 2. 日常改代码与提交

```powershell
# 1. 从最新 main 切一个功能分支
git switch main
git pull origin main
git switch -c feat/my-change

# 2. 改完代码后做本地检查（需要本机有 .NET 9 SDK）
dotnet build BTAudioSink.csproj -c Release
python tools/check_loc.py .
python tools/check_preview_sync.py .

# 3. 提交并推送到自己的仓库
git add -A
git commit -m "一句话说明这次改了什么"
git push -u origin feat/my-change
```

提示：
- `zip`、`publish-standalone/`、`bin/` 等产物已经被 `.gitignore` 忽略，`git add -A` 不会把它们提交进去。
- 如果改动了界面 XAML，顺手跑一句更新 README 截图并一起提交：
  `dotnet run --project _ui_preview -c Release -- --readme --out Assets`
- 在 GitHub 上提 Pull Request 合进 `main` 也能触发 CI 体检（同样不会发 Release）。

## 3. 合并进 main（不发版）

合并后推 `main` 只跑编译检查，适合日常攒功能：

```powershell
git switch main
git merge feat/my-change
git push origin main
```

## 4. 发一个新版本（最重要）

假设要发 `v1.3.3`，发版前必须确认以下 **4 处版本号一致**（不一致会导致安装包文件名和 Release 对不上）：

1. `BTAudioSink.csproj` 里的 `<Version>`、`<AssemblyVersion>`、`<FileVersion>`（如 `1.3.3` / `1.3.3.0`）。
2. `installer/BTAudioSink.iss` 里的 `#define AppVersion "1.3.3"`。
3. 新建发布说明文件：`RELEASE_NOTES_v1.3.3.md`（文件名必须和标签名完全一致，CI 按这个名字找文件，缺了会直接发布失败）。
4. `RELEASE_NOTES_v1.3.3.md` 内容里写的安装包文件名（`BTAudioSink-Setup-1.3.3-x64.exe`）。

确认合并进 `main` 后，执行发版：

```powershell
# 1. 版本号改动和发布说明提交到 main 并推送
git switch main
git add -A
git commit -m "Release 1.3.3"
git push origin main

# 2. 打注解标签并推送（推上去后 CI 自动编译、发布 Release 和安装包）
git tag -a v1.3.3 -m "Release v1.3.3"
git push origin v1.3.3
```

去 `https://github.com/Yurenbb/BTAudioSink/actions` 等 3～5 分钟，成功后 Releases 页面会出现：
- `BTAudioSink-Setup-x.x.x-x64.exe`（安装版）
- `BTAudioSink-win-x64-standalone.zip`（绿色版）
- `SHA256SUMS.txt`（校验哈希）

## 5. 同步原作者（upstream）的更新

```powershell
git fetch upstream
git switch main
git merge upstream/main
# 有冲突就解决冲突后 git add -A && git commit，然后推回自己的 main
git push origin main
```

## 6. 常见问题处理

**推了标签但 Actions 里没动静 / 当时 Actions 没启用？**
远端删掉这个标签再重推即可（本地标签保留，代码不受影响）：

```powershell
git push origin --delete v1.3.3
git push origin v1.3.3
```

**标签推出去后发现代码漏了一个小改动，还没发版？**
先提交新代码并推到 `main`，然后删掉本地和远端旧标签重新打：

```powershell
git push origin --delete v1.3.3
git tag -d v1.3.3
# 确认修改已提交后：
git tag -a v1.3.3 -m "Release v1.3.3"
git push origin v1.3.3
# 如 GitHub 上还残留旧 Release 草稿，去网页 Releases 手动删一下即可
```

**CI 编译成功但最后 `Create release` 报权限错误？**
到仓库网页 `Settings → Actions → General → Workflow permissions`，选 `Read and write permissions` 保存，再去 Actions 页面点失败任务的 `Re-run failed jobs`（不用重推标签）。

## 7. 向原作者（upstream）提交 PR

### 先分清自己的三类分支

- **公开可见但互不干扰**：`origin`（你的 fork）是公开仓库，推上去的分支、Release 原作者都能查到，但他收不到通知、也改不了你的仓库；只有你发 PR 或 `@` 他，他才会收到提醒。
- **`feat/xxx`（自己的功能/发版分支）**：允许包含个人发版内容（升版本号 `1.3.2`、个人 `RELEASE_NOTES_*.md`、本手册 `docs/GIT_WORKFLOW.md`），例如当前的 `feat/playback-output`（`cbd4b0f`）。**不要直接把这种分支发给上游**。
- **`pr/xxx`（专门给上游提 PR 的干净分支）**：从 `upstream/main` 切出来，只放功能代码、文案同步和 README 截图，**不带**版本号改动、个人发布说明和本手册。
- **`main`（自己 fork 的主干）**：保持干净，方便合并上游更新；上游合并你的 PR 后把 `main` 同步回来即可。

### 一次性操作流程（以 `59d2e89` 挑到 `pr/playback-output` 为例）

在 `feat/playback-output` 提交好个人文件后再做下面的操作（每次切分支前先确认 `git status` 是干净的）：

```powershell
# 1. 从上游最新 main 切出干净的 PR 分支
git fetch upstream
git switch -c pr/xxx upstream/main

# 2. 挑出功能提交的改动，先不提交（多个 commit 就多写几次哈希）
git cherry-pick --no-commit <功能commit哈希>

# 3. 还原个人发版文件，去掉个人发布说明和手册（如果这次 cherry-pick 带进来了才执行对应行）
git restore --source=HEAD --staged --worktree BTAudioSink.csproj installer/BTAudioSink.iss
git restore --staged RELEASE_NOTES_xxx.md
Remove-Item RELEASE_NOTES_xxx.md -ErrorAction SilentlyContinue
git rm -r --cached docs/GIT_WORKFLOW.md 2>$null
Remove-Item docs/GIT_WORKFLOW.md -ErrorAction SilentlyContinue

# 4. 检查 git status 里只剩功能相关文件后，立刻提交并推送（提交前不要切走分支）
git status --short
git commit -m "Add ...（英文一句话说明功能）"
git push -u origin pr/xxx
```

> 提示：Git 会自动把当前分支的文件恢复完整——以后切回 `feat/playback-output`（执行 `git switch feat/playback-output`），个人版本号、`RELEASE_NOTES_v1.3.2.md` 和本手册都会原样回来，不受 `pr/xxx` 分支影响。

### 网页创建 PR 与后续跟进

1. 浏览器打开（`分支名` 换成 `pr/xxx`）：
   `https://github.com/lonelifox/BTAudioSink/compare/main...Yurenbb:BTAudioSink:分支名?expand=1`
2. 核对四个框：`base repository` 选 `lonelifox/BTAudioSink`（`main`），`head repository` 选 `Yurenbb/BTAudioSink`（`pr/xxx`）。
3. 标题用英文简短说明，正文写清「新增/改了什么、修复了什么、有无新依赖、跑了哪些测试」（`Loc.cs` 双语和 `_ui_preview` 必须同步通过检查），拖入新界面截图更直观，最后点 `Create pull request`。
4. **作者要求修改**：切到该 `pr/xxx` 分支继续改代码，`git commit` 后 `git push`，PR 页面会自动更新，不用重开。
5. **作者合并后同步回自己仓库**：
   ```powershell
   git fetch upstream
   git switch main
   git merge upstream/main
   git push origin main
   ```
   之后基于上游合并后的代码发自己 fork 的新 Release 时，再从最新 `main` 新建自己的 `feat/xxx` 分支加版本号和发布说明即可。
