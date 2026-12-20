# `.github` — GitHub Actions 专用目录

本目录只给 **GitHub Actions** 使用，Gitee Go 不会读取这里。

- `workflows/build.yml`：工作流 **Build FFmpeg (win64 static)**，仅支持手动触发（`workflow_dispatch`）。
- 运行方式：GitHub 仓库 → **Actions** → **Build FFmpeg (win64 static)** → **Run workflow**，
  可按需填写 `ffmpeg_version`、`release_tag`、`run_wine_smoke_test`。
- 产物发布到本仓库的 **GitHub Release**（默认 tag `v<版本>`），包含
  `ffmpeg-<版本>-win64-gpl-static.zip` 与 `checksums.sha256`；同时上传一份 workflow artifact。
- 源码来自 `ffmpeg.org` 官方 tarball，并在工作流顶部的 `SHA256_TABLE` 中固定校验值。
- 注意：`workflow_dispatch` 要求工作流文件位于仓库默认分支（`main`），
  且 GitHub Actions 只读取 `.github/workflows/*.yml`，不要把本目录的配置挪走。
- Gitee Go 的流水线配置在同仓库的 `.workflow/` 目录（见 `.workflow/README.md`）。
- 升级 FFmpeg 版本：把新版本号的源码 sha256 加入 `SHA256_TABLE`，然后手动运行工作流。
