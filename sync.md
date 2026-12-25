本仓库是 fork 的别人的仓库,
我的分支是 me。远程 `origin` 是官方上游仓库,远程 `my` 是我自己的仓库。
`main` 分支是 `origin/main` 的纯镜像(没有本地独有提交), 跟踪的是 `my/main`。
需要依次执行以下任务(任一步失败则停止并汇报,不执行后续步骤)。
**推送 tag 会触发 GitHub Actions(`Release` workflow)在线构建并发布 macOS arm64 版本, 因此先建 tag 并推送, 再在本地编译/压缩; 两者可并行。**
**平台判断: 步骤 7(编译)、8(压缩)按平台选择命令: Windows 使用原生 `x86_64-pc-windows-msvc` 构建并压缩 exe; 其他平台沿用 macOS arm64 构建与 `ditto` 压缩。其余步骤各平台一致。**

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
5. 创建 tag
   - `package.json` 中的 `version`(如 0.1.32)是官方版本号。**不要修改代码中任何版本号**(package.json / tauri.conf.json / Cargo.toml 保持三段式)。
   - tag 命名为 `v官方版本.序号`, 例如 `v0.1.32.1`。
   - 同时查询本地和远程我自己的仓库(`git tag --list` + `git ls-remote --tags my`)已有的 `v官方版本.*` tag:
     没有则用 `.1`; 有则取最大序号 +1, 保证不重复(当前已有 v0.1.32.1、v0.1.32.2, 下一个为 v0.1.32.3)。
   - 官方版本号升级后(如 0.1.33), 序号从 `.1` 重新开始。
   - tag 打在 rebase 后的 `me` 最终提交上。
6. 推送(都推送到我自己的仓库 `my`, 不要推送到 `origin`)
   - `git push --force-with-lease my me`(已授权强制推送)。
   - `git push my <新tag>`: 推送 tag 即触发 GitHub Actions `Release` workflow 在线构建并发布 Release, 不用等本地编译完成。
7. 本地编译(在本地进行, 与 GitHub Actions 并行; 如果报错则修复)
   - 仅做最小修复(只改让构建通过所必需的代码), 修复内容单独提交到 `me`。
   - 修复提交后重新推送: `git push my me`, 并 `git push --force my <新tag>` 让 Actions 基于修复后的提交重新构建。
   - 依赖有变化时先 `pnpm install --frozen-lockfile`。
   - 构建成功后确认对应平台的产物存在(见下方各平台命令)。
   - 多次修复仍失败时停止并汇报, 不做大范围改动。

   - macOS / 其他非 Windows 平台:

     ```
     CARGO_PROFILE_RELEASE_LTO=thin \
     CARGO_PROFILE_RELEASE_CODEGEN_UNITS=4 \
     CARGO_PROFILE_RELEASE_INCREMENTAL=false \
     pnpm tauri build --target aarch64-apple-darwin
     ```

     产物: `target/aarch64-apple-darwin/release/bundle/macos/OpenIDEA.app`

   - Windows (原生 x64):
     ```
     $env:CARGO_PROFILE_RELEASE_LTO = "thin"
     $env:CARGO_PROFILE_RELEASE_CODEGEN_UNITS = "8"
     $env:CARGO_PROFILE_RELEASE_INCREMENTAL = "false"
     $env:RUSTFLAGS = "-C debuginfo=0"
     pnpm tauri build --target x86_64-pc-windows-msvc --no-bundle
     ```
     `RUSTFLAGS` 用于规避本机 MSVC 链接器的 LNK1207(PDB 格式不兼容); `--no-bundle` 跳过 msi/nsis 打包(本机未安装 WiX/NSIS), 只产出可运行的 exe。若本机装有 WiX/NSIS, 可去掉 `--no-bundle` 一并产出安装包。
     产物: `target/x86_64-pc-windows-msvc/release/openidea.exe`(以及同目录下存在的 `WebView2Loader.dll`)

8. 压缩文件, 如果目标文件已存在, 则先删除(`rm -f OpenIDEA.zip`), 并确认 zip 非空。按平台选择命令:

   - macOS / 其他非 Windows 平台:

     ```
     ditto -c -k --sequesterRsrc --keepParent \
       target/aarch64-apple-darwin/release/bundle/macos/OpenIDEA.app \
       OpenIDEA.zip
     ```

   - Windows (压缩步骤 7 产出的 exe):
     ```powershell
     $dir = "target/x86_64-pc-windows-msvc/release"
     $files = @("$dir/openidea.exe")
     if (Test-Path "$dir/WebView2Loader.dll") { $files += "$dir/WebView2Loader.dll" }
     Compress-Archive -Path $files -DestinationPath OpenIDEA.zip -Force
     if ((Get-Item OpenIDEA.zip).Length -eq 0) { exit 1 }
     ```

9. 汇报: `main` 同步情况、冲突文件及取舍、新 tag、GitHub Actions 触发情况(`Release` workflow 是否已启动/是否因修复重新触发)、本地编译修复内容、各平台编译与压缩结果。

不需要: 添加 upstream、备份分支、固化成脚本、修改版本号。
