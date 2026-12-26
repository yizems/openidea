本仓库是 fork 的别人的仓库,
我的分支是 me。远程 `origin` 是官方上游仓库,远程 `my` 是我自己的仓库。
`main` 分支是 `origin/main` 的纯镜像(没有本地独有提交), 跟踪的是 `my/main`。
本任务只同步代码并保留 `me` 的修改: **不本地编译, 不创建/推送 tag, 不触发 GitHub Actions**; 需要编译打包和打 tag 时见 `sync-build.md`。
需要依次执行以下任务(任一步失败则停止并汇报, 不执行后续步骤)。

1. 同步 `main`(使用 worktree `openidea-worktrees/main`, 不要在这一步操作当前这个工作区)
   - 在该 worktree 中确认当前分支是 `main` 且工作区干净。
   - `git fetch origin`
   - `git merge --ff-only origin/main`(预期总是可以快进; 如果不能快进, 说明 `main` 不再是纯镜像, 停止并汇报, 不要强行合并或 reset)
   - `git push my main`(推送到我自己的仓库)
2. 前置检查
   - 回到当前这个工作区(`me` 分支所在工作区), 当前分支必须是 `me`, 工作区必须干净. 如果不干净,直接清空.
3. `git rebase main`(使用本地、刚同步过的 `main`)
4. 解决冲突
   - 原则: 保留 `me` 分支的定制内容, 同时合入 `main` 的新改动。
   - `Cargo.lock`、`pnpm-lock.yaml` 冲突时, 以 `main` 版本为基础重新生成, 不手工合并。
   - **GitHub Actions: 只保留 `Release` 的 workflow(`.github/workflows/release.yml`), 删除 `.github/workflows/` 下其他所有 workflow 文件**(rebase 会把 `main` 的 workflow 带进来, 在此一并删掉)。
   - 汇报冲突文件及取舍。
5. 推送 `me`
   - `git push --force-with-lease my me`(已授权强制推送)。
   - 只推 `me` 分支, 不创建、不推送任何 tag。
6. 汇报: `main` 同步情况、冲突文件及取舍、`me` 推送结果。

不需要: 本地编译、创建/推送 tag、压缩产物、触发 GitHub Actions、添加 upstream、备份分支、固化成脚本、修改版本号。
