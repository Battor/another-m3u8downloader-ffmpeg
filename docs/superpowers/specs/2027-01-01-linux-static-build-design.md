# 一次触发同时构建 Windows x64 与 Linux x64 静态 FFmpeg 设计

- 日期：2027-01-01
- 仓库：`another-m3u8downloader-ffmpeg`
- 状态：已与用户确认

## 目标

在现有 FFmpeg 构建仓库中，**手动触发一次**（GitHub Actions Run workflow / Gitee Go 流水线执行），同时产出并发布两平台静态产物：

- Windows x64：`ffmpeg-<版本>-win64-gpl-static.zip`（保持现有构建方式与发布资产不变）
- Linux x64：`ffmpeg-<版本>-linux64-gpl-static.zip`（纯静态 glibc，`linux-x64` 单架构）

## 非目标

- 不新增 `linux-arm64` / `osx` 构建。
- 不修改主程序 `another-m3-u8-downloader` 的 `build/ffmpeg-manifest.json` 与 `FFmpegManifestTests`（后续单独进行）。
- 不改动现有 Windows 产物的文件名、目录布局与 Release 标签（`v<版本>`）。
- 不改 Gitee 当前四位版本 `9.1.0.0`（保留 `autoIncrement: true`）。

## 约束与已确认事实

- Linux 静态构建实测：FFmpeg 9.1 + glibc `-static` 链接成功，`ldd` 输出 `not a dynamic executable` 且**退出码为 1**（自检必须按输出文本判断，不能依赖退出码 0）。
- FFmpeg 9.1 configure 在较旧 nasm 环境会失败（`nasm not found or too old`），Linux 构建必须加 `--disable-x86asm`。
- 主程序 `ProcessRunner` 使用 `UseShellExecute = false`，Linux 原生可执行文件可直接作为外部工具调用；`ExternalToolService` 通过 `ffmpeg -version` 探测，ffprobe 取 ffmpeg 同目录下的 `ffprobe`（无 `.exe`）。
- Gitee Go：stage 之间串行且各自独立容器；同 stage 的 step 默认并行（`dependsOn` 才串行）；`publish@general_artifacts` 与 `publish@release_artifacts` 的 `dependArtifact` 只接单个制品；发布插件版本号是仓库级四位版本并按约定打 tag。

## 方案

### GitHub Actions（`.github/workflows/build.yml`，单 workflow 四 job）

1. `prepare`：解析 `ffmpeg_version` / `SHA256_TABLE` / `release_tag`，输出 `version`、`sha256`、`tag`（默认 `v<版本>`）、`tag_linux`（`${tag}-linux`）、`win_dir`、`linux_dir`、`win_zip`、`linux_zip`。
2. `build-windows`（`needs: prepare`）：保留现有 mingw 交叉编译、静态链接自检、打包、Wine 冒烟；产物放 `dist/win/`，上传 workflow artifact。
3. `build-linux`（`needs: prepare`）：`ubuntu-latest`，安装 `build-essential nasm zip`，下载并用同一 `SHA256_TABLE` 校验官方 tarball；原生 configure：
   - `--arch=x86_64 --target-os=linux --pkg-config-flags=--static --enable-gpl --enable-version3 --enable-static --disable-shared --enable-pthreads --disable-ffplay --disable-doc --disable-debug --disable-autodetect --disable-x86asm --extra-ldflags='-static'`
   - `make -j$(nproc)`、`strip`、静态自检（输出文本含 `not a dynamic executable`）、`./ffmpeg -version` 与 `-formats` 冒烟；
   - 打包 `ffmpeg-<版本>-linux64-gpl-static/`（`ffmpeg`、`ffprobe`、`COPYING.GPLv3`、`BUILD-INFO.txt`）、zip、`checksums.sha256`、release notes，放 `dist/linux/`，上传 workflow artifact。
4. `publish`（`needs: [prepare, build-windows, build-linux]`）：下载两个 artifact；Windows 发布到 `tag`，Linux 发布到 `tag_linux`；每个 release 只携带本平台的 zip、`checksums.sha256` 与 release notes。任一构建失败则不发布任何平台。

### Gitee Go（`.workflow/workflow.yml`，单流水线，保持单制品）

- `build` stage 现有 `build_ffmpeg` step 的 `commands` 内**串行**追加 Linux 构建（同工作区）：
  1. apt 安装 mingw 工具链 + `nasm pkg-config build-essential zip`；
  2. 现有 Windows 构建、DLL 自检、打包到 `output/`；
  3. `cd ffmpeg-src && make distclean`，原生 Linux configure（参数同 GitHub 侧，含 `--disable-x86asm`）、`make`、`strip`、`ldd` 文本自检、冒烟、打包 Linux zip 到 `output/`；
  4. 在 `output/` 生成包含两行（win、linux）的 `checksums.sha256`。
- 上传制品 `artifactName` 由 `ffmpeg-win64-static` 改为 `ffmpeg-static`（一个制品包包含两份 zip）；`release` stage 的 `dependArtifact` 同步改为 `ffmpeg-static`，版本号 `9.1.0.0` 与 `autoIncrement: true` 不变。
- 流水线/阶段/任务显示名去掉「win64」限定。

### 文档

更新 `README.md`、`.github/README.md`、`.workflow/README.md`：一次触发产出两平台、产物布局与命名、tag 规则、Gitee 制品名 `ffmpeg-static`、Linux `--disable-x86asm` 与静态自检说明。

## 取舍记录

- **Gitee 为何不拆两个制品**（用户曾询问）：拆分会触发发布插件单 `dependArtifact` 限制与仓库级版本/tag 竞态（并行发布 step 抢同一 tag、两条发布记录各只含一个平台），且与「一次构建记录、一个制品包含两份 zip」的目标不符。故选择单 step 串行，代价是 Gitee 构建耗时约翻倍。
- **Linux 用 `linux64` 命名**：与既有 `win64` 命名风格对齐。
- **Linux Release 用 `<tag>-linux`**：避免与 Windows 已有 `v<版本>` 标签/资产混用。
