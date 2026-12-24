# Winlator 简体中文版（个人维护）

本仓库是 [brunodev85/winlator](https://github.com/brunodev85/winlator) 的 Fork，只做了一件事：加简体中文（zh-rCN）本地化。

## 结构

Winlator 的 Android 源码在子模块 **`app`** 里（上游 `brunodev85/winlator-app`）。
中文改动都在子模块的这个分支上：

- 子模块：`amelia4angela/winlator-app`，分支 `zh-cn`
- 本仓库：分支 `zh-cn`，`.gitmodules` 里把 `app` 指向了自己的 Fork，子模块指针指向 `zh-cn` 的提交

子模块 `zh-cn` 相对上游 `main` 的改动只有 3 个文件：

| 文件 | 改动 |
|---|---|
| `app/src/main/res/values-zh-rCN/strings.xml` | 新增，298 条译文（全部可翻译 key） |
| `app/src/main/res/values/arrays.xml` | `language_entries` 末尾加 `简体中文`（语言下拉第 4 项） |
| `app/src/main/java/com/winlator/core/LocaleHelper.java` | `supportedLocales` 加 `zh_CN`；`setSystemLocale` 保留地区码（否则 `zh-rCN` 命中不了） |

`box64_env_var_help__*`、`DX Wrapper`、`DirectX` 等 31 条 `translatable="false"` 的条目按上游约定**未翻译**。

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
