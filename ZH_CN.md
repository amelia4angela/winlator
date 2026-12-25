# LumiBox（Winlator 简体中文版，个人维护）

本仓库是 [brunodev85/winlator](https://github.com/brunodev85/winlator) 的 Fork，现名 **LumiBox**，只做中文化相关的事：
界面汉化（zh-rCN）、中文环境（Noto 字体 + zh_CN locale + 注册表字体替换）、中文输入法（IME 桥接）、
容器文件访问（DocumentsProvider）、软件商店按需下载（Steam / Epic / Pale Moon 等）。

## 结构

Winlator 的 Android 源码在子模块 **`app`** 里（上游 `brunodev85/winlator-app`）。
中文改动都在子模块的这个分支上：

- 子模块：`amelia4angela/winlator-app`，分支 `zh-cn`
- 本仓库：分支 `zh-cn`，`.gitmodules` 里把 `app` 指向了自己的 Fork，子模块指针指向 `zh-cn` 的提交

子模块 `zh-cn` 相对上游基线的改动（界面 + 环境 + 输入法 + 文件 + 软件下载，共 18 个文件 + `chinese/`）：

| 文件 | 改动 |
|---|---|
| `app/src/main/res/values-zh-rCN/strings.xml` | 新增，298 条译文（全部可翻译 key） |
| `app/src/main/res/values/arrays.xml` | `language_entries` 末尾加 `简体中文`（语言下拉第 4 项） |
| `app/src/main/java/com/winlator/core/LocaleHelper.java` | `supportedLocales` 加 `zh_CN`；`setSystemLocale` 保留地区码（否则 `zh-rCN` 命中不了） |
| `app/build.gradle` | 新增可选 `signingConfigs.zh`：环境变量 `ZH_KEYSTORE_FILE` 存在时才启用（见「签名」） |
| `.github/workflows/build-zh-cn.yml` | 推 `zh-cn` 自动打包 + aapt2 校验；构建前注入中文字体/locale |
| `app/src/main/java/com/winlator/ProxyEditView.java` | 新增，隐藏 EditText 承接输入法文本（IME 桥接） |
| `app/src/main/java/com/winlator/ProxyConnectionWrapper.java` | 新增，处理搜狗等输入法的预测/联想退格 |
| `app/src/main/java/com/winlator/XServerDisplayActivity.java` | 创建隐藏输入框；「键盘」菜单改调输入法；`onPause` 收起 |
| `app/src/main/java/com/winlator/xserver/Keyboard.java` | `ACTION_MULTIPLE` 支持多字符（一次上屏多个字）；非 ASCII 用 Unicode keysym |
| `app/src/main/java/com/winlator/core/RootfsDocumentsProvider.java` | 新增，把 rootfs/home 暴露给系统文件管理器 / SAF |
| `app/src/main/java/com/winlator/core/AnimeWallpaper.java` | 新增，随机二次元壁纸下载（多图源兜底） |
| `app/src/main/java/com/winlator/core/AppWallpaper.java` | 新增，App 界面壁纸（存 `filesDir/app_wallpaper.png`） |
| `app/src/main/java/com/winlator/ThemeFragment.java` | 新增，侧栏「主题」页（浅色/深色、对比度、强调色、应用壁纸，改完立即重启生效） |
| `app/src/main/res/layout/theme_fragment.xml` | 新增，主题页布局（圆角卡片） |
| `app/src/main/AndroidManifest.xml` | 注册 `RootfsDocumentsProvider`（authority `${applicationId}.rootfs.documents`） |
| `app/src/main/java/com/winlator/contentdialog/SoftwareDownloadDialog.java` | 新增，常用软件按需下载并启动安装 |
| `app/src/main/java/com/winlator/contentdialog/GameCompatDialog.java` | 新增，游戏兼容性查询（GameNative 遥测数据） |
| `app/src/main/res/layout/game_compat_dialog.xml`、`game_compat_item.xml` | 新增，兼容性查询对话框与条目布局 |
| `app/src/main/assets/software_download.json` | 新增，常用软件清单（下载地址 / 文件名 / 静默参数等，也是远端目录源） |
| `.github/workflows/check-catalog.yml` | 每天 + 清单变更时体检全部下载链接，失效则工作流失败 |
| `app/src/main/res/layout/software_download_dialog.xml` | 新增，软件清单对话框布局 |
| `app/src/main/res/menu/xserver_menu.xml` | 侧栏加「下载常用软件」入口 |
| `app/src/main/res/values/strings.xml` | 新增字符串（DocumentsProvider 标题、软件下载提示等） |
| `chinese/` | **rootfs 中文化脚本**（字体/locale/注册表补丁），构建期注入，详见 `chinese/README.md` |
| `gradle.properties` | 加 `org.gradle.jvmargs=-Xmx4g`（资产变大后默认堆会在 compressDebugAssets OOM） |

## 下载

- **GitHub Releases**：<https://github.com/amelia4angela/winlator/releases/latest>（`Winlator_<版本>_zh-CN.apk`）
- Actions 产物：主仓库 `Release zh-CN APK` / 子模块 `Build zh-CN APK` 的 Artifacts

## 签名

发布 APK 使用**本 Fork 自建的密钥**，不是官方密钥、也不是 Android 默认 debug key：

| 项 | 值 |
|---|---|
| 证书主体 | `CN=Winlator zh-CN, O=Winlator zh-CN Fork, C=CN` |
| SHA-256 | `BB:CE:E7:FE:1E:40:21:DE:E0:F6:4E:1D:3A:D4:57:FF:67:E1:6C:CF:87:7D:12:39:B2:7E:D8:57:61:45:D0:1F` |
| 密钥库 | PKCS12，别名 `winlatorzhcn`，有效期 30 年 |

GitHub Secrets（两个仓库各配一份，名字相同）：

```
ZH_KEYSTORE_B64          PKCS12 keystore 的 base64
ZH_KEYSTORE_PASSWORD     密钥库密码
ZH_KEY_PASSWORD          私钥密码（同密钥库密码）
ZH_KEY_ALIAS             winlatorzhcn
```

本机备份：`~/.local/share/winlator-zh-signing/{winlator-zh-cn.p12, password.txt}`（权限 600，**别丢**——
丢了就没法用同一个签名覆盖安装，只能换新 key 重发）。

本地构建要签名时：

```bash
export ZH_KEYSTORE_FILE=~/.local/share/winlator-zh-signing/winlator-zh-cn.p12
export ZH_KEYSTORE_PASSWORD=...  ZH_KEY_ALIAS=winlatorzhcn  ZH_KEY_PASSWORD=...
```

不设这些环境变量时用 debug key 签名（构建照常成功）。

⚠️ 因为签名与上游/官方不同，**不能覆盖安装官方版**（会提示签名不一致，需先卸载官方版）。

`box64_env_var_help__*`、`DX Wrapper`、`DirectX` 等 31 条 `translatable="false"` 的条目按上游约定**未翻译**。

## 中文环境（rootfs 层）

除了界面翻译，构建期还会跑 `chinese/patch-rootfs.sh`，给 assets 里的三个 `.tzst` 打补丁：

- **rootfs.tzst**：加 `NotoSansCJKsc-{Regular,Bold}.otf`（子集化，约 6MB 一份）+ fontconfig 中文别名
  `69-noto-cjk.conf` + `usr/lib/locale/zh_CN.utf8` + `usr/share/X11/locale/zh_CN.UTF-8`
- **container_pattern.tzst**：`.wine/system.reg` 注入字体注册与 `FontSubstitutes`（SimSun/微软雅黑/SimHei/
  KaiTi/FangSong/MS Shell Dlg → Noto Sans CJK SC），字体放进 `.wine/drive_c/windows/Fonts`
- **rootfs_patches.tzst**：字体放进 `home/xuser/.wine/drive_c/windows/Fonts`

上游 rootfs 只有 en_US / pt_BR / ru_RU 三个 locale、没有任何 CJK 字体，所以中文会显示成方块；
这部分补上就正常了。**旧容器不生效**，需要「设置 → 重新安装系统文件」或新建容器。

## 中文输入法（IME）

安卓输入法只把文字交给「有焦点的 EditText」，而 Winlator 的画面是 X11 窗口，所以之前只能打英文。
移植了 [quan-xiao/winlator-plus](https://github.com/quan-xiao/winlator-plus) 的做法（GPL-3.0，同一许可）：

- `ProxyEditView.java`：屏幕外 1dp 隐藏 EditText，监听文本变化；组合中的拼音不发送，候选上屏后
  用 `KeyEvent(ACTION_MULTIPLE, 文本)` 交给 `XServerDisplayActivity.dispatchKeyEvent`；
  退格（隐藏框删字）按数量转发 Backspace，组合态内的删除不外发
- `ProxyConnectionWrapper.java`：处理搜狗等输入法「联想/预测」模式的退格与提交
- `Keyboard.java`：`ACTION_MULTIPLE` 支持**多字符**（上游只处理单字符；一次上屏两个字会被丢掉）；
  码点 ≥ 0x100 的字符按 X11 **Unicode keysym**（`0x01000000 | 码点`）注册，否则 Wine 的 `ToUnicodeEx` 认不出（中文打不进去）
- `XServerDisplayActivity`：创建隐藏 EditText；菜单「键盘」改为调 `hiddenEditText.showInputMethod(true)`；`onPause` 收起键盘

> 注意：需要真机验证（模拟器/云测都没有中文输入法环境）；另外按下 Enter 走 `sendEnterKey()`，
> 候选栏上的「完成」会收起键盘。

## 文件访问（DocumentsProvider）

移植自 [yuqingmiao2008/winlator-cn](https://github.com/yuqingmiao2008/winlator-cn)：
`RootfsDocumentsProvider` 把 `files/rootfs/home`（即 `/home/xuser`，含 `.wine/drive_c`）注册成文档树，
授权 `android.permission.MANAGE_DOCUMENTS`，外部文件管理器 / SAF 选择器可直接浏览、读写、新建、
重命名、移动、删除（路径做了 canonical 校验，`..` 无法越界）。无需 root。

> 在系统文件管理器里：侧栏 → 「Winlator 容器 Home」；或任意应用的「打开文件」里选这个来源。

## 软件商店（按需下载）

侧栏 →「软件商店」：应用商店式列表（图标方块 / 名称 / 分类 / 简介 / 安装按钮 / 下载进度条），
数据来自 `assets/software_download.json`（30 个、8 个分类，全部官方直链逐条验过，界面按分类分组显示）：
- 浏览器：Pale Moon（轻量 Firefox 系）、NetSurf（8MB 超轻）
- 游戏平台：Steam、Epic Games Launcher、Ubisoft Connect、Battle.net
- 社交通讯：微信、QQ NT、企业微信、钉钉、腾讯会议
- 办公：WPS Office
- 影音下载：网易云音乐（走 `jsonPath` 解析官方接口）、腾讯视频、哔哩哔哩、PotPlayer、迅雷、百度网盘
- 开发工具：Visual Studio Code、Python 3.13
- 远程控制：ToDesk、TeamViewer
- 系统工具：7-Zip、Everything、Notepad++、搜狗输入法、CPU-Z、HWiNFO64、Rufus

点「安装」→ Android 侧网络下载（带百分比进度）到当前容器的 `C:\users\xuser\Downloads` →
`WinHandler.exec` 在当前 Wine 会话里启动安装程序（`.msi` 走 `msiexec /i`）。
`installPath` 指向的程序存在时按钮显示「重新安装」。
**APK 不预置任何安装包，不点就不下载、不启动。**

加软件只需编辑 JSON：`name` / `category` / `desc` / `initial` / `color` / `url` / `fileName` / `args` / `installPath`，需要解析 JSON 接口的再加 `jsonPath`，不用改 Java。

**目录放远端**：打开商店时先用本地缓存/内置清单立刻显示，再后台拉远端清单（jsDelivr 优先，其次
raw.githubusercontent，失败就用缓存/内置），有变化才刷新并写缓存 → 新加软件只改仓库 JSON 即可，
用户不用更新 APK。下载完会校验文件头（PE `MZ` / MSI `D0CF11E0` / ZIP `PK`），HTML 错误页不会被当成安装包。
`.github/workflows/check-catalog.yml` 每天 04:30 体检全部链接，失效会让工作流变红提醒。

## 游戏兼容性查询

侧栏 →「游戏兼容性」：搜索框 + 列表，数据来自 [GameNative/gamenative-compat](https://github.com/GameNative/gamenative-compat)
的 `data/worklist.json`（每日从真实评分与遥测重建，1817 个游戏，口径 Adreno + Turnip，README 允许复用）：

- 判定：可玩（WORKS）/ 参半（MIXED）/ 首次启动有坑（FIRST_RUN_FRICTION）/ 多半不行（LIKELY_BROKEN）/
  不行（BROKEN）/ 修复待验（FIX_PENDING）
- 每条显示：评分量、一星占比、**至少渲染出过画面**的用户占比、最常被报告的问题（打不开 / 黑屏 / 画面异常 / 手柄 / DirectX）
- 首次打开联网拉一次（2MB），压缩成紧凑格式缓存到 `cacheDir/game_compat.json`；之后离线可用，每次打开后台刷新
- 空搜索时按评分量列前 40 个；输入名字过滤（最多 60 条）

> 注意：这是别人的数据（GameNative 1.4.2 + Adreno + Turnip），Winlator 的实际表现可能接近但不完全一致。

## 主题页

侧栏新增与设置同级的「主题」页：浅色/深色、对比度（柔和/标准/高）、强调色（5 个色点）、应用壁纸（二次元/清除）、
壁纸模糊度（0–24dp，默认 10）与压暗（0–80%，默认 35%）两个滑块（拖动即时调用 BlurView 的 setBlurRadius/setOverlayColor，不重启）。
任一改动立即写 SharedPreferences 并重启回到主题页（不再依赖设置页底部的确认按钮）。

## 界面风格（参考 GameNative）

- 依赖：Material 1.4.0 → **1.14.0**、AppCompat **1.7.1**、AGP 8.4.2 → **8.7.3**（androidx.core 1.16 要求 ≥8.6）
- 配色（`values/styles.xml`）：深色 `#0f1317` 底 / `#171c23` 卡片 / 强调 `#4c9aff`；浅色 `#f3f6fb` / 白卡 / `#2563eb`
- 容器列表项 → 16dp 圆角卡片（`drawable/rounded_card.xml`）：强调色图标 + 14sp 加粗标题
- 应用壁纸显示方式改为 `BlurTarget` + 全屏 `BlurView`（Dimezis/BlurView 4.0.0，20dp 模糊 + 深色蒙版）
  叠在内容之下，内容卡片保持不透明；未设壁纸时两个视图都隐藏

## 容器代理

安卓上的 Clash 等工具如果只是本地端口（没开 VPN 模式），Winlator 容器里的 Windows 程序不知道这个代理。
设置 → 「容器内使用代理」打勾 + 填地址（默认 `127.0.0.1:7890`），启动容器时会：

- 注入环境变量：`http_proxy / https_proxy / HTTP_PROXY / HTTPS_PROXY`（`http://host:port`）、`all_proxy / ALL_PROXY`（`socks5://host:port`）、`no_proxy=localhost,127.0.0.1`
- 写容器 `user.reg` 的 WinINet 键：`ProxyEnable=1`、`ProxyServer=http=host:port;https=host:port`、`ProxyOverride=localhost;127.*;<local>`
  （需要走系统代理的浏览器/程序才会用；不支持的仍要手动设）
- 关掉开关时写 `ProxyEnable=0`，环境变量不注入

## 二次元壁纸

**两处入口：**

1. 容器壁纸：容器设置 → 桌面背景 → 选「图片」→ 点壁纸选择器，底部有 **二次元壁纸** 按钮
2. App 壁纸：设置 → **应用壁纸** → 「二次元壁纸」/「清除」；图存 `filesDir/app_wallpaper.png`，
   `MainActivity` 的 `onCreate`/`onResume` 里铺到 `FLFragmentContainer`（列表、设置页等都透出底图）

下载逻辑相同：

容器设置 → 桌面背景 → 选「图片」，点壁纸选择器，底部多了一个 **二次元壁纸** 按钮：

- 一键从国内直出图源随机取图（顺序：`loliapi.com/acg/pe/` → `t.alcy.cc/mp/` → `loliapi.com/acg/` → `t.alcy.cc/pc/`，同 Orbit 项目那批端点）
- 校验 Content-Type 与能否解码，单张上限 30MB；最长边超过 2000 会自动缩放（容器壁纸本来按屏幕尺寸重绘）
- 保存为「用户壁纸」（`user-wallpaper`）并自动选中；失败有 toast，可再点一次
- 原来的「浏览…」选本地图片、以及自带的 3 张壁纸照旧可用

## 构建

推送到子模块的 `zh-cn` 分支会触发 GitHub Actions 工作流
`Build zh-CN APK`（`.github/workflows/build-zh-cn.yml`），产物在
Actions run 的 **Artifacts → `winlator-zh-cn-debug`** 里（`app-debug.apk`）。

本地构建：

```bash
git clone --recurse-submodules -b zh-cn https://github.com/amelia4angela/winlator.git
cd winlator/app && ./gradlew assembleDebug
# 产物 app/build/outputs/apk/debug/app-debug.apk
```

## 跟随上游更新（rebase 流程）

```bash
# 1) 上游有新版（例如 tag v11.4.0）时，先同步子模块
cd winlator/app
git fetch https://github.com/brunodev85/winlator-app.git main:upstream-main
git rebase upstream-main zh-cn          # 只会在 strings.xml / arrays.xml 冲突

# 2) 再同步外层仓库，把子模块指针更新到新的 zh-cn 提交
cd ..
git fetch https://github.com/brunodev85/winlator.git main:upstream-main
git rebase upstream-main zh-cn          # 只会在 .gitmodules 的 app url 冲突，保留我们的 url
git push fork zh-cn
```

冲突处理提示：

- 上游新增/修改字符串 → 冲突只在 `values/strings.xml` 与 `values-zh-rCN/strings.xml`
  同时改动时出现；补上新 key 的中文即可（英文原文以 `values/strings.xml` 为准）
- `.gitmodules` 里 `url = https://github.com/brunodev85/winlator-app.git`
  应始终改回 `https://github.com/amelia4angela/winlator-app.git`
- `LocaleHelper.java` 的 `supportedLocales` 若被上游重写，把 `"zh_CN"` 再加回去
