# Windows x64 + Linux x64 静态 FFmpeg 构建实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 一次手动触发在 GitHub Actions 与 Gitee Go 上同时构建并发布 Windows x64 与 Linux x64 静态链接 GPL FFmpeg。

**Architecture:** GitHub Actions 拆成 `prepare` → `build-windows` / `build-linux`（并行）→ 统一 `publish` 四 job；Gitee Go 在现有单 pipeline 的 `build` step 内串行追加 Linux 构建，两平台 zip 汇入同一个 `ffmpeg-static` 制品包。

**Tech Stack:** GitHub Actions YAML、Gitee Go YAML、FFmpeg 9.1 configure/make、mingw-w64 交叉编译、Linux 原生 gcc `-static` 纯静态 glibc。

**Spec:** `docs/superpowers/specs/2027-01-01-linux-static-build-design.md`

## Global Constraints

- Linux 只做 `linux-x64`，命名 `linux64`（与 `win64` 对齐）。
- Linux configure 必须包含 `--disable-x86asm` 与 `--extra-ldflags='-static'`，其余参数与 Windows 同源：`--pkg-config-flags=--static --enable-gpl --enable-version3 --enable-static --disable-shared --enable-pthreads --disable-ffplay --disable-doc --disable-debug --disable-autodetect`。
- 静态自检按 `ldd` 输出文本含 `not a dynamic executable` 判定，**不能**依赖 `ldd` 退出码（静态二进制下退出码为 1）。
- GitHub Windows Release 标签保持 `v<版本>`（或 `release_tag` 输入），Linux 使用 `<tag>-linux`；每个 Release 仅含本平台 zip、本平台 `checksums.sha256`、release notes。
- Gitee 制品名改为 `ffmpeg-static`（一个制品包含两份 zip）；`release` 阶段 `dependArtifact: ffmpeg-static`，版本 `9.1.0.0` 与 `autoIncrement: true` 不变。
- 不修改主程序仓库 `another-m3-u8-downloader`。
- 不配置任何自动触发器（push/PR/定时），保持手动触发。

## Review Focus

- `ldd` 对静态二进制返回非零：自检脚本必须在 `set -e`/`pipefail` 下用 `LDD_OUT=$(ldd ./ffmpeg 2>&1 || true)` 捕获并匹配文本，否则 Linux 构建会误失败。→ Task 1/2 的 YAML 断言检查 `|| true` 与文本匹配。
- glibc `-static` 链接会向 stderr 打印 `getaddrinfo` 警告：构建步骤不得把 stderr 警告当错误（不得 `2>&1 | grep -i error` 之类）。→ 断言 configure/build 步骤无额外 stderr 过滤逻辑。
- `prepare` 输出的引用：拆分 job 后若残留 `steps.meta.outputs.*`，会解析为空导致版本/路径为空。→ Task 1 断言 build/publish job 不再含 `steps.meta`。
- Gitee 同一 step 的命令共享 cwd/变量：`make distclean` 必须在 `ffmpeg-src` 目录内执行，且 Windows 产物已移到 `output/`，避免误删。→ Task 2 断言命令顺序与 `cd`。
- artifact 下载/解压层级：`upload-artifact` 用 `dist/win/*` 平铺上传，`download-artifact` 落到 `dist/win`，保证 `publish` 中 `*.zip` glob 能匹配。→ Task 1 断言 upload/download 的 name 与 path 对应。

---

### Task 1: GitHub Actions 一次构建两平台 + 统一发布

**Files:**
- Modify: `.github/workflows/build.yml`
- Modify: `.github/README.md`

**Interfaces:**
- Consumes: 现有 `SHA256_TABLE` 键 `9.1` 与 tarball sha256 `1a4d394ae63d190a526cd052eb4415c156b5c5e2df37efab41a7de0b8fde2433`。
- Produces: workflow `Build FFmpeg (win64 + linux64 static)`；jobs `prepare`（outputs: `version`、`sha256`、`tag`、`tag_linux`、`win_dir`、`linux_dir`）、`build-windows`、`build-linux`、`publish`（`needs: [prepare, build-windows, build-linux]`）；workflow artifact 名 `ffmpeg-<version>-win64-gpl-static` 与 `ffmpeg-<version>-linux64-gpl-static`。

- [ ] **Step 1: 写验证脚本（先失败）**

在 `/tmp/opencode/check_gh.py` 写一个只读断言脚本（不入库），加载 `.github/workflows/build.yml` 并断言：
- `on.workflow_dispatch.inputs` 键为 `ffmpeg_version`、`release_tag`、`run_wine_smoke_test`；
- `jobs` 键为 `prepare`、`build-windows`、`build-linux`、`publish`；`publish.needs == ["prepare", "build-windows", "build-linux"]`；两个 build job 的 `needs == "prepare"`；
- `prepare.outputs` 含 `version`、`sha256`、`tag`、`tag_linux`、`win_dir`、`linux_dir`；prepare 的 run 脚本含 `tag_linux=${TAG}-linux`、`win_dir=ffmpeg-$VERSION-win64-gpl-static`、`linux_dir=ffmpeg-$VERSION-linux64-gpl-static`；
- `build-linux` 全部 step 的 `run`/`with` 文本（`json.dumps` 后）包含 `--disable-x86asm`、`--extra-ldflags='-static'`、`--target-os=linux`、`--enable-static`、`--disable-autodetect`、`not a dynamic executable`、`|| true`、`zip -r`、`sha256sum`、`actions/upload-artifact@v4`，且 artifact name 为 `ffmpeg-${{ needs.prepare.outputs.version }}-linux64-gpl-static`；
- `build-windows` 与 `build-linux` 所有 step 的 env/run 中不包含 `steps.meta`；
- `publish` 含两个 `actions/download-artifact@v4`（name 与 build job 上传的 name 一致，path 分别为 `dist/win`、`dist/linux`），run 内含 `gh release create` 两次（`$TAG` 与 `$TAG_LINUX`）与 `--notes-file release-notes.md`；
- `build-linux` 的 verify step 含 `LDD_OUT=$(ldd ./ffmpeg 2>&1 || true)`。

- [ ] **Step 2: 运行验证脚本确认失败**

Run: `cd /home/battor/another-m3u8downloader-ffmpeg && python3 /tmp/opencode/check_gh.py`
Expected: FAIL（当前无 `prepare`/`build-linux`/`publish` job）。

- [ ] **Step 3: 重写 `.github/workflows/build.yml`**

保留现有 `SHA256_TABLE`、`permissions: contents: write`、Windows 交叉编译/自检/打包逻辑；按以下结构调整：
- `prepare` job：沿用原 Resolve 步骤，`GITHUB_OUTPUT` 追加 `tag_linux=${TAG}-linux`、`win_dir=ffmpeg-$VERSION-win64-gpl-static`、`linux_dir=ffmpeg-$VERSION-linux64-gpl-static`；声明 6 个 `outputs` 引用 `steps.meta.outputs.*`。
- `build-windows`（`needs: prepare`，`timeout-minutes: 90`）：所有 `VERSION`/`SHA256` 改用 `needs.prepare.outputs.*`；打包输出到 `dist/win/`；artifact 上传 `path: dist/win/*`、name `ffmpeg-${{ needs.prepare.outputs.version }}-win64-gpl-static`；Wine 冒烟路径改为 `dist/win/$DIR/ffmpeg.exe`（`DIR: ${{ needs.prepare.outputs.win_dir }}`）；release notes 写到 `dist/win/release-notes.md`（标题行 `FFmpeg $VERSION · Windows x64 · 静态链接 · GPL v3`）。
- `build-linux`（`needs: prepare`，`timeout-minutes: 90`）：`ubuntu-latest`；
  1. `Install build toolchain`：`sudo apt-get update && sudo apt-get install -y --no-install-recommends build-essential nasm pkg-config zip`；
  2. `Download and verify source`：同 Windows 的 tarball 下载与 `sha256sum -c -`；
  3. `Configure`：解压后执行
     ```bash
     ./configure \
       --arch=x86_64 --target-os=linux \
       --pkg-config-flags=--static \
       --enable-gpl --enable-version3 \
       --enable-static --disable-shared \
       --enable-pthreads \
       --disable-ffplay \
       --disable-doc --disable-debug --disable-autodetect \
       --disable-x86asm \
       --extra-ldflags='-static'
     ```
  4. `Build`：`make -j"$(nproc)" && strip ffmpeg ffprobe && ls -lh ffmpeg ffprobe`；
  5. `Verify static linkage and smoke test`：
     ```bash
     set -euo pipefail
     cd "ffmpeg-$VERSION"
     LDD_OUT=$(ldd ./ffmpeg 2>&1 || true)
     echo "$LDD_OUT"
     case "$LDD_OUT" in
       *"not a dynamic executable"*) ;;
       *) echo "::error::检测到动态库依赖，静态链接失败"; exit 1 ;;
     esac
     ./ffmpeg -version | head -5
     ./ffmpeg -hide_banner -formats | grep -E "(mov,mp4|matroska|mpegts)" | head -5
     ```
  6. `Package`：`dist/linux/$DIR/` 放 `ffmpeg`、`ffprobe`、`COPYING.GPLv3`、`BUILD-INFO.txt`（含 `--disable-x86asm` 与源码 sha256）；`(cd dist/linux && zip -r "$DIR.zip" "$DIR")`、`sha256sum "$DIR.zip" > checksums.sha256`、写 `dist/linux/release-notes.md`（标题行 `FFmpeg $VERSION · Linux x64 · 静态链接 · GPL v3`）；
  7. `Upload workflow artifact`：`actions/upload-artifact@v4`，name `ffmpeg-${{ needs.prepare.outputs.version }}-linux64-gpl-static`，`path: dist/linux/*`。
- `publish`（`needs: [prepare, build-windows, build-linux]`）：
  1. 两个 `actions/download-artifact@v4`：win name → `path: dist/win`，linux name → `path: dist/linux`；
  2. `Publish releases`：env `GH_TOKEN`、`VERSION`、`TAG`、`TAG_LINUX`；依次进入 `dist/win` 与 `dist/linux`，存在则 `gh release upload "$TAG" *.zip checksums.sha256 --clobber --repo "$GITHUB_REPOSITORY"`，否则 `gh release create ... --target "$GITHUB_SHA" --title "FFmpeg $VERSION win64 static (GPL)" / "FFmpeg $VERSION linux64 static (GPL)" --notes-file release-notes.md`。

- [ ] **Step 4: 更新 `.github/README.md`**

说明改为：workflow 名 `Build FFmpeg (win64 + linux64 static)`；一次 Run workflow 并行构建两平台、统一 `publish` job 全成功才发布（Windows tag `v<版本>`，Linux tag `v<版本>-linux`）；动作 artifact 与 Release 资产清单；升级 FFmpeg 版本流程不变。

- [ ] **Step 5: 运行验证**

Run: `cd /home/battor/another-m3u8downloader-ffmpeg && python3 /tmp/opencode/check_gh.py && git diff --check`
Expected: `OK` 与无输出（退出码 0）。

- [ ] **Step 6: 提交**

```bash
git add -- .github/workflows/build.yml .github/README.md
git commit -m "feat(github): build win64 and linux64 static ffmpeg in one workflow"
```

---

### Task 2: Gitee Go 单制品构建两平台 + 文档

**Files:**
- Modify: `.workflow/workflow.yml`
- Modify: `.workflow/README.md`
- Modify: `README.md`

**Interfaces:**
- Consumes: 现有 `variables.FFmpegVersion='9.1'`、`FFmpegGitMirror`、Gitee 镜像 tag `n${FFmpegVersion}` 校验逻辑、publish/release 阶段结构。
- Produces: `build` stage 单 step 串行产出 `output/ffmpeg-<版本>-win64-gpl-static.zip`、`output/ffmpeg-<版本>-linux64-gpl-static.zip`、`output/checksums.sha256`（两行，先 win64 后 linux64）；制品名 `ffmpeg-static`；release `dependArtifact: ffmpeg-static`、`version: '9.1.0.0'`、`autoIncrement: true`。

- [ ] **Step 1: 写验证脚本（先失败）**

在 `/tmp/opencode/check_gitee.py` 写只读断言脚本，加载 `.workflow/workflow.yml` 并断言：
- `stages` 名为 `build`、`publish`、`release`；`build` stage 仅 1 个 step；publish 的 `artifactName == "ffmpeg-static"`；release 的 `dependArtifact == "ffmpeg-static"`、`version == "9.1.0.0"`、`autoIncrement is True`；
- 该 build step 的 `commands` 拼接文本包含：`--target-os=mingw32`、`--target-os=linux`、`--disable-x86asm`、`--extra-ldflags='-static'`、`--enable-static`、`--disable-autodetect`、`make distclean`、`ldd ./ffmpeg 2>&1 || true`、`not a dynamic executable`、`./ffmpeg -version`、`-formats`、`linux64-gpl-static`、`win64-gpl-static`、`sha256sum`（`cd output` 后对两个 zip 计算）、`artifacts` 中 `name == "FFMPEG_BUILD"` 且 `path == ["./output"]`；
- `displayName` 不含 `win64`（顶层、stage、step）。

- [ ] **Step 2: 运行验证脚本确认失败**

Run: `cd /home/battor/another-m3u8downloader-ffmpeg && python3 /tmp/opencode/check_gitee.py`
Expected: FAIL（当前制品名 `ffmpeg-win64-static`、无 Linux 构建）。

- [ ] **Step 3: 修改 `.workflow/workflow.yml`**

保持 `version: '1.0'`、`name: ffmpeg-win64-build`（内部标识不改）、`variables`、stage 顺序/`strategy`/`trigger`、`gccVersion: 9.4`、`artifacts` 声明与 release 插件参数（除 `dependArtifact`）不变；改动：
- 顶层注释与 `displayName` 改为两平台说明/`FFmpeg 静态构建`；`build` step `displayName` 改为 `编译并打包 FFmpeg（win64 + linux64）`；`publish` 注释与制品名更新。
- apt 安装命令加入 `build-essential zip`：`apt-get install -y --no-install-recommends gcc-mingw-w64-x86-64 g++-mingw-w64-x86-64 binutils-mingw-w64-x86-64 nasm pkg-config build-essential zip`；自检增加 `gcc --version | head -1`。
- Windows 构建/自检/打包保持现有命令；打包命令改为先 `mkdir -p "dist/${WIN_DIST}" output`、`WIN_DIST="ffmpeg-${FFmpegVersion}-win64-gpl-static"`，把 `dist/${WIN_DIST}.zip` 移到 `output/`（不再在该步生成 `checksums.sha256`）。
- 随后追加 Linux 构建命令（位于 Windows 打包之后、生成 checksums 之前）：
  - `cd ffmpeg-src`；`make distclean`；执行与 Task 1 相同的原生 Linux configure（含 `--disable-x86asm`）；`make -j$(nproc)`；`strip ffmpeg ffprobe`；
  - `LDD_OUT=$(ldd ./ffmpeg 2>&1 || true)` 文本匹配 `not a dynamic executable` 自检；`./ffmpeg -version | head -5`；`./ffmpeg -hide_banner -formats | grep -E "(mov,mp4|matroska|mpegts)" | head -5`；
  - `cd ..`；`LINUX_DIST="ffmpeg-${FFmpegVersion}-linux64-gpl-static"`；`mkdir -p "dist/${LINUX_DIST}"`；拷贝 `ffmpeg`、`ffprobe`、`COPYING.GPLv3` 与 `BUILD-INFO.txt`（说明 Source 为 Gitee 镜像 `n${FFmpegVersion}`、含 `--disable-x86asm`）；`(cd dist && zip -r "${LINUX_DIST}.zip" "${LINUX_DIST}")`；移到 `output/`；
  - `(cd output && sha256sum "${WIN_DIST}.zip" "${LINUX_DIST}.zip" > checksums.sha256)` 并 `cat`。
- `publish` 阶段 `artifactName: ffmpeg-static`；`release` 阶段 `dependArtifact: ffmpeg-static`，注释更新为 `ffmpeg-static` 含两平台 zip。

- [ ] **Step 4: 更新 `.workflow/README.md` 与 `README.md`**

- `.workflow/README.md`：一次执行串行构建两平台；产物一个制品包 `ffmpeg-static` 含两份 zip 与合成 `checksums.sha256`；release 四位版本/tag 规则不变；Linux 用 `--disable-x86asm` 纯静态 glibc。
- `README.md`：平台表与产物布局加入 Linux zip（`ffmpeg`、`ffprobe`、`COPYING.GPLv3`、`BUILD-INFO.txt`）；GitHub（并行约 20~40 分钟，tag `v<版本>` / `v<版本>-linux`）与 Gitee（串行约 60~120 分钟，制品 `ffmpeg-static`）使用说明；Linux 构建配置（`--disable-x86asm`、`-static`、`ldd`「not a dynamic executable」）；应用内接入补 Linux manifest 示例（`platform: linux`, `architecture: x64`, `executablePath: ffmpeg-9.1-linux64-gpl-static/ffmpeg`、`ffprobePath` 同理、`url` 指向 `v9.1-linux` Release）；升级版本步骤不变（两平台一次触发同时产出）。

- [ ] **Step 5: 运行验证**

Run: `cd /home/battor/another-m3u8downloader-ffmpeg && python3 /tmp/opencode/check_gitee.py && ! grep -rn 'ffmpeg-win64-static' .workflow README.md && git diff --check`
Expected: `OK` 且无输出（退出码 0）。

- [ ] **Step 6: 提交**

```bash
git add -- .workflow/workflow.yml .workflow/README.md README.md
git commit -m "feat(gitee): build win64 and linux64 static ffmpeg in one run"
```
