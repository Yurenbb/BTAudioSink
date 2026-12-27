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
