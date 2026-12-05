# AnotherM3U8Downloader FFmpeg 构建

为 [AnotherM3U8Downloader](https://gitee.com/zhuo-chengqi/another-m3-u8-downloader) 构建
Windows x64 静态链接的 FFmpeg，产物发布到本仓库的 GitHub Release，
供应用内「FFmpeg 自动下载」使用（URL 与 sha256 永久稳定）。

## 使用方法

1. 在 GitHub 上打开本仓库 → **Actions** → **Build FFmpeg (win64 static)**
2. 点 **Run workflow**，按需填写：
   - **ffmpeg_version**：FFmpeg 版本号，默认 `9.1`（必须在 workflow 顶部 `SHA256_TABLE` 里有对应条目）
   - **release_tag**：Release 标签，留空自动用 `v<版本>`
   - **run_wine_smoke_test**：是否用 Wine 冒烟运行构建产物，默认开启
3. 等待约 20~40 分钟，产物自动发布到 Releases 页面。

单次构建约 20~40 分钟（公开仓库 Actions 免费不限时）。

## 产物布局

```
ffmpeg-<版本>-win64-gpl-static.zip
└── ffmpeg-<版本>-win64-gpl-static/
    ├── ffmpeg.exe        # 静态链接，仅依赖 Windows 系统 DLL
    ├── ffprobe.exe
    ├── COPYING.GPLv3
    └── BUILD-INFO.txt    # configure 参数、源码地址、源码 sha256
```

外加一个 `checksums.sha256`（zip 的校验值）。

## 应用内接入

在 AnotherM3U8Downloader 的 `build/ffmpeg-manifest.json` 中填写：

```json
{
  "platform": "windows",
  "architecture": "x64",
  "archive": "zip",
  "url": "https://github.com/<user>/<repo>/releases/download/v<版本>/ffmpeg-<版本>-win64-gpl-static.zip",
  "sha256": "<checksums.sha256 中的值>",
  "executablePath": "ffmpeg.exe",
  "ffprobePath": "ffprobe.exe"
}
```

注意：`executablePath` / `ffprobePath` 相对 zip 根目录（本构建的 exe 位于子目录名下，
实际路径以 zip 内布局为准——应用下载后按 manifest 提取这两个文件）。

## 构建配置

- **工具链**：Ubuntu runner 上的 `mingw-w64` 交叉编译（`x86_64-w64-mingw32-gcc`）
- **configure 要点**：
  - `--enable-static --disable-shared` + `--extra-ldflags='-static'`：全静态链接，
    exe 只依赖 Windows 系统 DLL（kernel32 等），拷贝即用
  - `--enable-gpl --enable-version3`：GPL 构建
  - `--disable-ffplay --disable-doc --disable-debug`：裁剪播放器/文档/调试符号
  - `--disable-autodetect`：不引入任何第三方外部库（无 `--enable-lib*`），
    编解码器/封装器/滤镜为 FFmpeg 内置全量，满足应用的混流（`-c copy`）需求
- **校验链**：源码 tarball 的 sha256 固定在 workflow 顶部 `SHA256_TABLE`，
  由官方 `.asc` GPG 签名验证后手工填入；构建产物 zip 的 sha256 随 Release 发布

## 升级 FFmpeg 版本

1. 下载 `https://ffmpeg.org/releases/ffmpeg-<版本>.tar.xz` 与同名 `.asc`
2. 导入 FFmpeg release 签名密钥并校验：
   ```
   gpg --keyserver hkps://keyserver.ubuntu.com --recv-keys B4322F04D67658D8
   gpg --verify ffmpeg-<版本>.tar.xz.asc ffmpeg-<版本>.tar.xz
   ```
3. `sha256sum ffmpeg-<版本>.tar.xz`，把结果加进
   `.github/workflows/build.yml` 顶部 `SHA256_TABLE`
4. Run workflow，`ffmpeg_version` 填新版本号
