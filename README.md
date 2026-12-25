<div align="center">
  <img src="logo.png" width="376" height="128" alt="LumiBox">
</div>

<div align="center">

**LumiBox** · Winlator 简体中文版 · 在 Android 上用 Wine + Box64 运行 Windows 应用

界面汉化 · 中文字体 · 中文 locale · 中文输入法 · 文件访问 · 常用软件按需下载

[![i18n](https://img.shields.io/badge/i18n-zh--CN%20%E5%AE%8C%E6%95%B4%E6%B1%89%E5%8C%96-ff6f00?style=flat-square)](ZH_CN.md)
[![ime](https://img.shields.io/badge/IME-%E4%B8%AD%E6%96%87%E8%BE%93%E5%85%A5%E6%B3%95-4caf50?style=flat-square)](ZH_CN.md#中文输入法ime)
[![Build zh-CN APK](https://github.com/amelia4angela/winlator-app/actions/workflows/build-zh-cn.yml/badge.svg?branch=zh-cn)](https://github.com/amelia4angela/winlator-app/actions/workflows/build-zh-cn.yml)
[![upstream](https://img.shields.io/github/stars/brunodev85/winlator?style=flat-square&logo=github&label=%E4%B8%8A%E6%B8%B8%20stars&color=ffb300)](https://github.com/brunodev85/winlator)
[![license](https://img.shields.io/badge/license-LGPL--2.1-4caf50?style=flat-square)](LICENSE)

</div>

---

> 本仓库（现名 **LumiBox**，原名「Winlator 简体中文版」）是官方 [brunodev85/winlator](https://github.com/brunodev85/winlator) 的个人 Fork，
> 在官方功能之上**只做中文化与易用性补充**：界面翻译 + 中文环境（字体 / locale / 注册表）+ 中文输入法 +
> 容器文件访问（SAF）+ 常用软件按需下载（不预置、不点不下载）。
> 不改网络层，不动 Wine / Box64 / 显卡驱动的逻辑，英文环境下的行为与官方版一致。

## ✨ 中文化内容

| 项目 | 说明 |
|---|---|
| 界面字符串 | `values-zh-rCN/strings.xml`，**298 条全量翻译**（设置项口吻，短词优先） |
| 语言切换 | 设置 → 语言 里多了 **简体中文**，系统语言为中文时自动生效 |
| 保留原文 | 品牌 / 技术词保留英文：Winlator、Wine、Box64、DXVK、Vulkan、OpenGL、MIDI… |
| 格式安全 | 占位符、转义、key 名与英文原文逐条比对，0 处不一致 |
| 英文版 | 英文（`values/`）完全不改动，系统语言非中文时行为与原版一致 |
| 中文字体 | 内置 **Noto Sans CJK SC**（Regular + Bold，子集化后各约 6MB：拉丁 + 标点 + 汉字 + 假名），Wine 前缀与 X11 都能用 |
| 中文环境 | rootfs 注入 `zh_CN.utf8` locale、X11 `zh_CN.UTF-8`、fontconfig 中文别名（宋体/雅黑/黑体/楷体… → Noto） |
| 字体替换 | Wine 注册表补 `FontSubstitutes`（SimSun / 微软雅黑 / MS Shell Dlg … → Noto Sans CJK SC），不再出现方块「豆腐块」 |
| 中文输入法 | 移植 [quan-xiao/winlator-plus](https://github.com/quan-xiao/winlator-plus) 的 IME 桥接：隐藏 EditText 承接系统输入法文本 → 转 X11 按键，软/实体键盘都能打中文（搜狗/百度/QQ/微信/讯飞） |
| 文件访问 | 移植 [yuqingmiao2008/winlator-cn](https://github.com/yuqingmiao2008/winlator-cn) 的 DocumentsProvider：系统文件管理器 / SAF 可直接读写容器内 `/home/xuser`（含 `drive_c`），无需 root |
| 主题页 | 侧栏「主题」（与设置同级）：浅色/深色、对比度（柔和/标准/高）、强调色（蓝/紫/绿/橙/粉圆点）、应用壁纸 + **壁纸模糊度(0–24dp) / 压暗(0–80%) 两个滑块**（拖动实时生效，不用重启）；改主题项立即保存并重启回到本页 |
| 界面风格 | 参考 GameNative 的新外观：Material 1.14 + 新配色（深色 #0f1317/#171c23、强调色 #4c9aff）、容器列表改成 16dp 圆角卡片（强调色图标 + 加粗标题）、壁纸上一层 BlurView 毛玻璃 |
| 二次元壁纸 | 两处：① 容器设置 → 桌面背景（图片）→ 壁纸选择器的「二次元壁纸」按钮，随机取图当容器桌面壁纸；② 设置 → 应用壁纸 → 「二次元壁纸 / 清除」，给 App 界面（容器列表、设置等）铺底图。图源同 Orbit 项目（loliapi acg/pe、t.alcy.cc mp 等国内直出端点，多源兜底、最长边 2000 自动缩放）|
| 容器代理 | 设置 → 常规 → 「容器内使用代理」+ 地址（默认 `127.0.0.1:7890`）：启动容器时注入 `http_proxy/https_proxy/all_proxy` 环境变量，并把 WinINet `ProxyEnable/ProxyServer/ProxyOverride` 写进容器注册表（浏览器等走系统代理的程序也生效）|
| 游戏兼容性 | 侧栏「游戏兼容性」：搜索 1817 个游戏的实测结果（数据来自 [GameNative](https://github.com/GameNative/gamenative-compat) 社区遥测，Adreno+Turnip）——可玩 / 参半 / 首次启动有坑 / 多半不行 / 不行，附 Steam 图标、一星率、渲染率、常见问题；首次联网后本地缓存 |
| 软件商店 | 侧栏「软件商店」：**19 个软件、8 个分类**（浏览器：**Pale Moon**（轻量 Firefox 系）+ **NetSurf**（8MB 超轻）；另有 Steam / Epic / Ubisoft / Battle.net、微信、WPS、PotPlayer、Python、ToDesk / TeamViewer、7-Zip、Everything、Notepad++、搜狗输入法、CPU-Z、HWiNFO64、Rufus）。带官网图标、分类小标题、简介、安装按钮与下载进度；**「已安装」页可管理/卸载**（找 unins000.exe / Uninstall.exe 等卸载程序）；**「导入」可从手机选 exe/msi/zip 安装**（zip 含数据时自动解压，GBK 文件名兼容，多个安装程序给选择列表）；**目录放远端**，加软件只改仓库 JSON；下载完校验 PE/MSI 文件头；CI 每天体检链接。APK 不预置安装包 |

界面汉化改了 3 个文件；中文环境由构建期 `chinese/` 脚本注入 rootfs（不碰 Java 逻辑）；
输入法是仅有的 Java 改动（2 个新类 + 3 处钩子）。逐项细节见 [ZH_CN.md](ZH_CN.md)。

## 📦 下载安装

| 途径 | 位置 |
|---|---|
| **GitHub Releases（推荐）** | [![Release](https://img.shields.io/github/v/release/amelia4angela/winlator?style=flat-square&color=ff6f00)](https://github.com/amelia4angela/winlator/releases/latest) → 下载最新 `LumiBox_<版本>.apk`（约 185MB，自签名，可直接安装） |
| **GitHub Actions 构建产物** | [![Build](https://img.shields.io/badge/actions-winlator--app-2088ff?style=flat-square&logo=github)](https://github.com/amelia4angela/winlator-app/actions/workflows/build-zh-cn.yml) → 最新一次 run → **Artifacts → `winlator-zh-cn-debug`**（内含 `app-debug.apk`） |
| 原版 APK | [上游 Releases](https://github.com/brunodev85/winlator/releases)（无汉化） |

安装后打开应用，等首次的容器与系统文件安装完成即可。要确认汉化生效：**系统语言设为简体中文**，或进 设置 → 语言 选 **简体中文**（选完会提示重启应用）。
旧容器不会自动获得字体/locale：需在容器设置里「重新安装系统文件」或新建容器。

> ⚠️ APK 由本项目自建密钥签名（证书 `CN=Winlator zh-CN`，与官方密钥不同，也不是 Android 默认 debug key）。
> 因此**不能覆盖安装官方版**，如需安装请先卸载官方版；详见 [ZH_CN.md](ZH_CN.md#签名)。

## 🛠 构建

```bash
git clone --recurse-submodules -b zh-cn https://github.com/amelia4angela/winlator.git
cd winlator/app
./gradlew assembleDebug
# 产物：app/build/outputs/apk/debug/app-debug.apk
```

也可以直接用 CI：向 `amelia4angela/winlator-app` 的 `zh-cn` 分支推送即触发
`Build zh-CN APK`（自动装 locales/zstd → 注入中文字体与 locale → gradle 打包），
产物与 aapt2 校验报告都在该 run 的 Artifacts 里。

本地构建想带上中文环境：先 `bash chinese/fetch-fonts.sh && bash chinese/patch-rootfs.sh app/src/main/assets`
（会在工作区就地改写 assets，构建后 `git checkout -- app/src/main/assets` 还原）。

## 🔄 跟随上游更新

上游发了新版本时，按 [ZH_CN.md](ZH_CN.md) 里的两步做（先 rebase 子模块 `app`，再 rebase 本仓库，
最后把子模块指针一起推上来）。平时冲突只会落在 `strings.xml`、`.gitmodules`、`supportedLocales`。

## 💡 使用小贴士

- 不稳定时先改 容器设置 → 高级 → **Box64 预设**（稳一点试 `Stability`）
- 用到 .NET Framework 的应用：开始菜单 → 系统工具 → Installers 里装 **Wine Mono**
- 老游戏打不开：容器设置 → 环境变量 加 `MESA_EXTENSION_MAX_YEAR=2003`
- 每个游戏建议用主界面的**快捷方式**跑，可以单独设参数
- 低分辨率游戏显示不对：快捷方式设置里开 **强制全屏**
- Unity 引擎游戏不稳：Box64 预设换 `Stability`，或在快捷方式里加启动参数 `-force-gfx-direct`
- 声音爆音/卡顿：调大 ALSA / PulseAudio 的**平均延迟**（老游戏如 Unreal Gold 调到 90ms 即可）

## 🙏 致谢

- GLIBC Patches — [Termux Pacman](https://github.com/termux-pacman/glibc-packages)
- [Wine](https://www.winehq.org/)
- Box86/Box64 — [ptitseb](https://github.com/ptitSeb)
- Mesa (Turnip / Zink / VirGL) — [mesa3d.org](https://www.mesa3d.org)
- [DXVK](https://github.com/doitsujin/dxvk) · [VKD3D](https://gitlab.winehq.org/wine/vkd3d) · [CNC DDraw](https://github.com/FunkyFr3sh/cnc-ddraw)
- 中文输入法桥接：[quan-xiao/winlator-plus](https://github.com/quan-xiao/winlator-plus)（GPL-3.0）
- 字体/locale/注册表补丁思路：[yuqingmiao2008/winlator-cn](https://github.com/yuqingmiao2008/winlator-cn)
- 字体 [Noto Sans CJK SC](https://github.com/notofonts/noto-cjk)（SIL Open Font License 1.1）
- 原始项目 [brunodev85/winlator](https://github.com/brunodev85/winlator) 及其全部贡献者
