# `.workflow` — Gitee Go 专用目录

本目录只给 **Gitee Go 流水线** 使用，GitHub Actions 不会读取这里。

- `workflow.yml`：流水线 **FFmpeg win64 静态构建**（Gitee Go 自有 YAML schema，
  不是 GitHub Actions 语法）。
- 运行方式：Gitee 仓库 → **流水线** → **FFmpeg win64 静态构建** → **执行**。
  流水线未配置任何触发器，只能手动执行，不会自动消耗构建时长。
- 产物先上传到 **Gitee Go 通用制品库**（制品名 `ffmpeg-win64-static`），再由「发布制品」阶段
  （`publish@release_artifacts`）发布到 release 制品库并自动打四位版本 tag（当前配置
  `9.1.0.x` 系列，升级 FFmpeg 版本时同步修改 `version` 前两段）；在「流水线 → 发布记录」可下载
  zip 与 `checksums.sha256`。
- 源码来自 Gitee 官方镜像 `https://gitee.com/mirrors/ffmpeg.git` 的 `n<版本>` tag
  （国内下载快），并通过 `RELEASE` 文件校验版本。
- 注意：Gitee Go 一个仓库只识别 `.workflow` 下的一条流水线，请不要在本目录放
  第二份流水线 yml；当前唯一配置就是 `workflow.yml`。
- GitHub Actions 的工作流配置在同仓库的 `.github/` 目录（见 `.github/README.md`）。
- 升级 FFmpeg 版本：修改 `workflow.yml` 顶部 `variables.FFmpegVersion`，保存后手动执行。
