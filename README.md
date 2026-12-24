<div align="center">
  <img src="logo.png" width="376" height="128" alt="Winlator">
</div>

<div align="center">

**Winlator 简体中文版** · 在 Android 上用 Wine + Box64 运行 Windows 应用

[![i18n](https://img.shields.io/badge/i18n-zh--CN%20%E5%AE%8C%E6%95%B4%E6%B1%89%E5%8C%96-ff6f00?style=flat-square)](ZH_CN.md)
[![Build zh-CN APK](https://github.com/amelia4angela/winlator-app/actions/workflows/build-zh-cn.yml/badge.svg?branch=zh-cn)](https://github.com/amelia4angela/winlator-app/actions/workflows/build-zh-cn.yml)
[![upstream](https://img.shields.io/github/stars/brunodev85/winlator?style=flat-square&logo=github&label=%E4%B8%8A%E6%B8%B8%20stars&color=ffb300)](https://github.com/brunodev85/winlator)
[![license](https://img.shields.io/badge/license-LGPL--2.1-4caf50?style=flat-square)](LICENSE)

</div>

---

> 本仓库是官方 [brunodev85/winlator](https://github.com/brunodev85/winlator) 的个人 Fork，
> **只额外加入了完整简体中文（zh-rCN）本地化**，功能与上游保持一致，不做二次修改。

## ✨ 汉化内容

| 项目 | 说明 |
|---|---|
| 界面字符串 | `values-zh-rCN/strings.xml`，**298 条全量翻译**（设置项口吻，短词优先） |
| 语言切换 | 设置 → 语言 里多了 **简体中文**，系统语言为中文时自动生效 |
| 保留原文 | 品牌 / 技术词保留英文：Winlator、Wine、Box64、DXVK、Vulkan、OpenGL、MIDI… |
| 格式安全 | 占位符、转义、key 名与英文原文逐条比对，0 处不一致 |
| 英文版 | 英文（`values/`）完全不改动，系统语言非中文时行为与原版一致 |
| 中文字体 | 内置 **Noto Sans CJK SC**（Regular + Bold，子集化后各约 6MB），Wine 前缀与 X11 都能用 |
| 中文环境 | rootfs 注入 `zh_CN.utf8` locale、X11 `zh_CN.UTF-8`、fontconfig 中文别名（宋体/雅黑/黑体/楷体… → Noto） |
| 字体替换 | Wine 注册表补 `FontSubstitutes`（SimSun / 微软雅黑 / MS Shell Dlg … → Noto Sans CJK SC），不再出现方块「豆腐块」 |
| 中文输入法 | 移植 [quan-xiao/winlator-plus](https://github.com/quan-xiao/winlator-plus) 的 IME 桥接：隐藏 EditText 承接系统输入法文本 → 转 X11 按键，软/实体键盘都能打中文（搜狗/百度/QQ/微信/讯飞） |

界面汉化改了 3 个文件、中文环境由构建期 `chinese/` 脚本注入 rootfs（不改 Java 逻辑），细节见 [ZH_CN.md](ZH_CN.md)。

## 📦 下载安装

| 途径 | 位置 |
|---|---|
| **GitHub Releases（推荐）** | [![Release](https://img.shields.io/github/v/release/amelia4angela/winlator?style=flat-square&color=ff6f00)](https://github.com/amelia4angela/winlator/releases/latest) → 下载 `Winlator_11.3_zh-CN.apk`（约 180MB，自签名，可直接安装） |
| **GitHub Actions 构建产物** | [![Build](https://img.shields.io/badge/actions-winlator--app-2088ff?style=flat-square&logo=github)](https://github.com/amelia4angela/winlator-app/actions/workflows/build-zh-cn.yml) → 最新一次 run → **Artifacts → `winlator-zh-cn-debug`**（内含 `app-debug.apk`） |
| 原版 APK | [上游 Releases](https://github.com/brunodev85/winlator/releases)（无汉化） |

安装后打开应用，等首次的容器与系统文件安装完成即可。要确认汉化生效：**系统语言设为简体中文**，或进 设置 → 语言 选 **简体中文**（选完会提示重启应用）。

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
`Build zh-CN APK`，产物与 aapt2 校验报告都在该 run 的 Artifacts 里。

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
- 原始项目 [brunodev85/winlator](https://github.com/brunodev85/winlator) 及其全部贡献者
