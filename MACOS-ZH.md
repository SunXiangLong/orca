# Orca 中文定制版

个人仓库 `SunXiangLong/orca` 的 `main` 同步官方 `stablyai/orca`，`macos-zh` 保存定制改动。本地包使用官方主线源码，版本号带 `local`、时间戳和 Git 提交号。主线与稳定版发布分支各自演进。

## 主题和数据

- 在设置中选简体中文。沿用 Orca 内置翻译和已保存的语言选择。
- 已安装「鲸鱼娘 · 深蓝玻璃」的 Mac 会沿用原设置。新设备可在插件中选择从本地目录安装 `examples/plugins/local.whale-background`，再在外观设置中选择深色模式与该主题，将背景不透明度调至 24%。
- 背景贯穿欢迎页、侧栏、标题栏和单窗聊天区。窗口可见时循环播放，打开弹窗时显示静态图。系统减弱动态效果会停用视频，启用 Orca 减少视觉效果或把背景不透明度调到 100% 会隐藏壁纸。
- 构建固定不注入 PostHog 写入密钥和官方上报标识。远程模型、插件、用户主动发起的诊断和更新请求仍可联网。
- 飞书桥接独立安装在用户数据目录。账号、会话、桥接配置与安装包都不提交到仓库。安装时仅替换应用本体，保留原应用备份，避免官方自动更新覆盖定制版。

## 从个人仓库更新

第一次克隆时选择 `macos-zh` 分支，添加官方远端 `git remote add upstream https://github.com/stablyai/orca.git`。在干净的定制分支执行以下步骤。若有分叉或冲突，先处理并复核，不要强制覆盖。

```sh
git switch macos-zh &&
test -z "$(git status --porcelain)" &&
git fetch origin &&
git merge --ff-only origin/macos-zh &&
git fetch upstream main &&
git push origin refs/remotes/upstream/main:refs/heads/main &&
git merge --no-edit upstream/main
```

## 本机打包

使用项目指定的 Node 和 pnpm、Xcode 命令行工具及支持 Rust 2024 的工具链（本次使用 Rust 1.99.1）。本地构建只打包当前架构，采用临时签名，未做 Apple 公证。先用官方发布标签计算开发版基础版本，避免使用主线长期未变的 package.json 版本号。未提供标签时构建脚本保留上游默认行为。

```sh
export ORCA_BACKGROUND_LAUNCH=1
tags="$(git ls-remote --tags --refs upstream 'v[0-9]*')" &&
versions="$(printf '%s\n' "$tags" | awk -F/ '{print $NF}' | grep -E '^v[0-9]+\.[0-9]+\.[0-9]+$')" &&
test -n "$versions" &&
pnpm install --frozen-lockfile &&
pnpm -C mobile install --frozen-lockfile &&
ORCA_CODE_QUALITY_BASE=upstream/main timeout 900 pnpm check:changed &&
ORCA_PUBLISHED_VERSIONS="$versions" CSC_IDENTITY_AUTO_DISCOVERY=false pnpm build:mac
```

检查 `dist` 中的 DMG 与应用签名，使用独立数据目录验证目标版本、主题、中文与启动。确认无误后推送 `git push origin macos-zh`，用 `git rev-list --left-right --count HEAD...origin/macos-zh` 核对两端均为零。
