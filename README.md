# AnotherM3U8Downloader FFmpeg 构建

为 [AnotherM3U8Downloader](https://gitee.com/zhuo-chengqi/another-m3-u8-downloader) 构建
Windows x64 静态链接的 FFmpeg（`ffmpeg.exe` / `ffprobe.exe`），产物供应用内
「FFmpeg 自动下载」使用（URL 与 sha256 永久稳定）。

本仓库同时承载两个 CI 平台的流水线配置，处于同一分支（`main`），各自只读取自己的目录，互不干扰：

| 平台 | 配置目录 | 流水线文件 | 触发方式 | 产物 |
|---|---|---|---|---|
| GitHub Actions | `.github/` | `.github/workflows/build.yml` | Actions 页面 **Run workflow**（手动） | GitHub Release + workflow artifact |
| Gitee Go | `.workflow/` | `.workflow/workflow.yml` | 流水线页面 **执行**（手动，无触发器） | Gitee Go 制品库 → 发布制品（release 制品库） |

目录用途详见 [`.github/README.md`](.github/README.md) 与 [`.workflow/README.md`](.workflow/README.md)。

## 使用方法

### GitHub Actions

1. 打开 GitHub 仓库 → **Actions** → **Build FFmpeg (win64 static)**
2. 点 **Run workflow**，按需填写：
   - **ffmpeg_version**：FFmpeg 版本号，默认 `9.1`（必须在 workflow 顶部 `SHA256_TABLE` 里有对应条目）
   - **release_tag**：Release 标签，留空自动用 `v<版本>`
   - **run_wine_smoke_test**：是否用 Wine 冒烟运行构建产物，默认开启
3. 等待约 20~40 分钟，产物自动发布到 Releases 页面（公开仓库 Actions 免费不限时）。

### Gitee Go

1. Gitee 仓库 → **流水线** → **FFmpeg win64 静态构建** → **执行**
2. 等待约 30~60 分钟（Gitee Go 为增值服务：单仓库一次性赠送 200 分钟 + 每月免费额度）
3. 产物先上传到通用制品库 `ffmpeg-win64-static`，随后「发布制品」阶段自动发布到 release
   制品库并打四位版本 tag（当前 `9.1.0.x` 系列）；可在 **流水线 → 发布记录** 下载
   zip 与 checksums.sha256

流水线未配置任何自动触发器（push/PR/定时都不会触发），只能从页面手动执行。

## 产物布局

```
ffmpeg-<版本>-win64-gpl-static.zip
└── ffmpeg-<版本>-win64-gpl-static/
    ├── ffmpeg.exe        # 静态链接，仅依赖 Windows 系统 DLL
    ├── ffprobe.exe
    ├── COPYING.GPLv3
    └── BUILD-INFO.txt    # configure 参数、源码地址（GitHub 版另含源码 sha256）
```

外加一个 `checksums.sha256`（zip 的校验值）。

## 应用内接入

在 AnotherM3U8Downloader 的 `build/ffmpeg-manifest.json` 中填写各下载源的 URL 与 sha256：

```json
{
  "platform": "windows",
  "architecture": "x64",
  "archive": "zip",
  "url": "https://github.com/<user>/<repo>/releases/download/v<版本>/ffmpeg-<版本>-win64-gpl-static.zip",
  "sha256": "<checksums.sha256 中的值>",
  "executablePath": "ffmpeg-9.1-win64-gpl-static/ffmpeg.exe",
  "ffprobePath": "ffmpeg-9.1-win64-gpl-static/ffprobe.exe"
}
```

- 应用自动下载以 GitHub Release 为主源，Gitee Release 作为国内镜像源。
- GitHub Release 标签为 `v<FFmpeg版本>`（当前为 `v9.1`）；Gitee 由「发布制品」插件按四位版本号
  自动打 tag（当前为 `9.1.0.x` 系列，如 `v9.1.0.x`），引用地址按实际 tag 填写。
- `executablePath` / `ffprobePath` 以 zip 内实际布局为准（本构建的 exe 位于
  `ffmpeg-<版本>-win64-gpl-static/` 子目录下）。
- **不要删除或改名仓库及已被 manifest 引用的 Release tag（如 `v9.1`、`v9.1.0.x`）**，
  否则应用内下载链接会失效。

## 构建配置

两平台 configure 参数完全一致：

- **工具链**：Ubuntu runner 上的 `mingw-w64` 交叉编译（`x86_64-w64-mingw32-gcc`）
- **configure 要点**：
  - `--enable-static --disable-shared` + `--extra-ldflags='-static'`：全静态链接，
    exe 只依赖 Windows 系统 DLL（kernel32 等），拷贝即用
  - `--enable-gpl --enable-version3`：GPL 构建
  - `--disable-ffplay --disable-doc --disable-debug`：裁剪播放器/文档/调试符号
  - `--disable-autodetect`：不引入任何第三方外部库（无 `--enable-lib*`），
    编解码器/封装器/滤镜为 FFmpeg 内置全量，满足应用的混流（`-c copy`）需求
- **源码获取差异**：
  - GitHub 版：下载 `https://ffmpeg.org/releases/ffmpeg-<版本>.tar.xz`，用顶部
    `SHA256_TABLE` 校验
  - Gitee 版：浅克隆 `https://gitee.com/mirrors/ffmpeg.git` 的 `n<版本>` tag，
    校验源码 `RELEASE` 文件等于版本号
- zip 内容除 `BUILD-INFO.txt` 中的源码说明外一致（zip 的 sha256 因打包时间戳不同而不同，
  以各自 `checksums.sha256` 为准）

## 升级 FFmpeg 版本

1. 下载 `https://ffmpeg.org/releases/ffmpeg-<版本>.tar.xz` 与同名 `.asc`
2. 导入 FFmpeg release 签名密钥并校验：
   ```
   gpg --keyserver hkps://keyserver.ubuntu.com --recv-keys B4322F04D67658D8
   gpg --verify ffmpeg-<版本>.tar.xz.asc ffmpeg-<版本>.tar.xz
   ```
3. `sha256sum ffmpeg-<版本>.tar.xz`，把结果加进 `.github/workflows/build.yml` 顶部 `SHA256_TABLE`
4. 更新 `.workflow/workflow.yml` 顶部的 `FFmpegVersion`
5. 提交推送后，分别在 GitHub Actions 与 Gitee Go 页面手动执行
