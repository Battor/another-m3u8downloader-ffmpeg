# `.github` — GitHub Actions 专用目录

本目录只给 **GitHub Actions** 使用，Gitee Go 不会读取这里。

- `workflows/build.yml`：工作流 **Build FFmpeg (win64 + linux64 static)**，仅支持手动触发（`workflow_dispatch`）。
- 运行方式：GitHub 仓库 → **Actions** → **Build FFmpeg (win64 + linux64 static)** → **Run workflow**，
  可按需填写 `ffmpeg_version`、`release_tag`、`run_wine_smoke_test`。
- 一次运行同时构建两个平台（并行 job）：Windows x64 用 mingw-w64 交叉编译，Linux x64 用本机 gcc
  纯静态 glibc 链接（`--disable-x86asm`）；任一个构建失败都不会发布任何平台。
- 统一的 `publish` job 在两个构建都成功后发布：
  - Windows → Release 标签 `v<版本>`（`release_tag` 可覆盖），资产为
    `ffmpeg-<版本>-win64-gpl-static.zip` 与 `checksums.sha256`；
  - Linux → Release 标签 `<标签>-linux`（默认 `v<版本>-linux`），资产为
    `ffmpeg-<版本>-linux64-gpl-static.zip` 与本平台 `checksums.sha256`；
  - 同时上传对应名称的 workflow artifact。
- 源码优先来自 `ffmpeg.org` 官方 tarball（curl 带重试），并在工作流顶部的 `SHA256_TABLE`
  中固定校验值；若 ffmpeg.org 连接失败，自动回退到 `git clone` 上游
  `https://github.com/FFmpeg/FFmpeg.git` 的 `n<版本>` tag 并校验 `RELEASE` 文件。
- 注意：`workflow_dispatch` 要求工作流文件位于仓库默认分支（`main`），
  且 GitHub Actions 只读取 `.github/workflows/*.yml`，不要把本目录的配置挪走。
- Gitee Go 的流水线配置在同仓库的 `.workflow/` 目录（见 `.workflow/README.md`）。
- 升级 FFmpeg 版本：把新版本号的源码 sha256 加入 `SHA256_TABLE`，然后手动运行工作流（一次产出两平台）。
