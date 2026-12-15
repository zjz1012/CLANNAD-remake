<p align="center">
  <img src="assets/branding/app-icon.png" width="96" height="96" alt="CLANNAD 重制版应用图标">
</p>

<h1 align="center"><img src="assets/branding/clannad-wordmark.png" width="188" alt="CLANNAD" align="middle"> 重制版 · 双屏掌机版</h1>

<p align="center"><strong>上屏看画面，下屏读对白。</strong><br>面向带上下两块屏的 Android 掌机维护的分支</p>

<p align="center">
  <img src="docs/preview/dualscreen.png" width="560" alt="上屏是场景画面，下屏是中文对白面板，同一句对白的同一时刻">
</p>

<p align="center"><sub>上屏 1920×1080，下屏 1280×960，同一句对白的同一时刻</sub></p>

<p align="center">
  <a href="#这版做了什么">这版做了什么</a>　·　<a href="#支持的设备">支持的设备</a>　·　<a href="#安装">安装</a>　·　<a href="#首次启动">首次启动</a>　·　<a href="#从源码构建">从源码构建</a>　·　<a href="#和上游的关系">和上游的关系</a>
</p>

《CLANNAD》是一部从校园延伸到家庭的视觉小说。[MuRongxin/CLANNAD-remake][upstream] 用 Rust 重写了剧情引擎和界面。
这个仓库是它的一个分支，只做一件事：**把对白从画面里拆出来，放到掌机的下屏**。

上方屏幕只留场景，下方屏幕是一张可以点、可以翻、可以滚的纸。

检测到第二块显示屏时，进标题前会先问一次「在副屏阅读对白？」，确认后启用双屏；选择单屏或没有第二块屏时，完全走上游的单屏路径。

## 这版做了什么

### 上屏

启用副屏后不再绘制对白框，画面回到完整的 16:9。原来被对白框压住的下三分之一回来了。

### 下屏

| 位置 | 内容 |
| --- | --- |
| 正文 | 简体中文主文本，下方紧跟日文原文。主文本切成日文时，下方不再重复一遍 |
| 上一句 | 纸底一行保留刚读过的前一句，字号更小，右侧带推进箭头 |
| 选项 | 分支选项出现在下屏，不遮挡画面 |
| 底栏 | 历史 · 自动 · 快进 · 存读档 · 菜单 |

下屏不只是显示器，可以直接操作：

- **点正文**推进下一句；**长句可以上下拖动**，不用等它滚完
- **点选项**选中，再点一次确认。掌机上一次误触就换掉分支的代价太大，所以要点两下
- **历史**留在下屏打开，上屏继续演，你在下面慢慢翻
- 点角色名右侧的**重听**，会把那句配音再放一遍
- 顶栏最右的圆点切换纸面配色：**色相染纸**（跟着当前场景的色调走）· **固定雾蓝** · **夜间**
- 上屏打开面板时，下屏底栏收起，只留一个「返回阅读」

### 纸色

默认跟随当前场景的色相。黄昏是暖的，雨夜是冷的，白天的教室偏青——同一块纸会跟着画面一起变，
不会在暖色调场景里突然白得刺眼。想固定住就点配色圆点切到「固定雾蓝」。

## 支持的设备

| 设备 | 状态 |
| --- | --- |
| Retroid Pocket Duo Lite Plus（Android 16） | 实测通过 |
| RG DDS（Android 16） | 实测通过 |
| 其他带第二块显示屏的 Android 掌机 | 理论上可用，未逐一实测 |

启用条件是系统真的存在第二块显示屏。**检测不到就完全走单屏路径**，行为和上游一致，
不会因为装了这个版本而变差。

## 安装

**预编译包在 [Releases][releases] 页。** 要从源码自己构建见[从源码构建](#从源码构建)。

| 项 | 要求 |
| --- | --- |
| 系统 | Android 7.0 及以上 |
| 架构 | ARM64（`aarch64-linux-android`） |
| 屏幕 | 有第二块显示屏才会启用双屏，检测不到就按单屏跑 |

包体积 1.94 GiB，低于 GitHub 单文件 2 GiB 上限，直接下载 APK 安装即可，无需分卷。
校验用同页的 `SHA256SUMS.txt`。

> **和你手上的上游官方包签名不同，覆盖安装会失败。** 从官方包换过来的话，先卸载旧版再装。
> 卸载会清掉应用私有目录里的存档；原版资源不受影响（它在你自己选的目录里，重装后重选一次即可）。

## 首次启动

**需要你自己的《CLANNAD》原版游戏（完整目录，含 `dat/`、`mov/`、`bgm/`、`koe/`、`wav/` 等）。**
重制版不附带原版资源，文本、语音、音乐、音效、影片和「原版美术」全部从你指定的原版目录读取。

1. 在电脑上找到原版安装目录：Steam「库」→ 右键《CLANNAD》→「管理」→「浏览本地文件」
2. 把整个文件夹复制到手机上，例如内部存储的 `Documents/CLANNAD`
3. 启动，点「选择文件夹」，选中刚复制的目录，并在系统询问时点「允许」
4. 核验通过即进入游戏，下次启动会记住这个位置

核验的是原版目录里的文本、语音、音乐、音效、影片和「原版美术」，缺项时会提示具体缺了哪类。
提示缺少资源时，确认选中的是完整的原版文件夹，而不是其中的某个子目录。

默认直接读取原版目录，不占额外空间。想在进入游戏时把必要资源复制到应用目录，
可以在选目录前勾选「游戏资源加速」；不勾也能正常玩。

## 从源码构建

代码在 [`dualscreen-subscreen`][branch] 分支，当前基线是上游 v2.2.0。

Windows 与 Linux 均可构建，Android 侧需要 **JDK 17、Android SDK Platform 35、Build Tools 35.0.0、NDK r27+**，
以及 `cwebp` 和 Pillow。

```bash
git switch dualscreen-subscreen
rustup target add aarch64-linux-android
python packaging/android/build.py --debug-key
```

构建完成的 APK 路径会打印在最后。`adb install -r "路径"` 安装。

用自备密钥签名：

```bash
python packaging/android/build.py --release-key --signing-config 你的配置.json
```

脚本会校验证书的 `CN` 与 `Cargo.toml` 的 `authors` 一致。用自己身份签名时，
把 `authors` 改成自己的名字再构建，别填成上游作者。

## 和上游的关系

- 自 [MuRongxin/CLANNAD-remake][upstream] 的 `android_platform` 分支 fork，当前基线为上游 v2.2.0（提交 `62aded4`）
- 双屏适配已并入上游：[PR #14][pr]。本分支在 v2.2.0 之上只保留内置手柄十字键的 winit 本地补丁
- 上游的完整说明——各平台安装、阅读工具、时间线、4× 高清素材、存档位置——保留在 [README.upstream.md](README.upstream.md)。

## 已知限制

- 双屏适配目前只做了 Android。桌面版没有第二块屏，走原路径
- 内置手柄的十字键依赖一份 winit 的本地补丁（`Cargo.toml` 的 `[patch.crates-io]`）。上游尚未合入，
  详见 [winit #4911][winit-issue]
- 副屏沿用系统 `Presentation` 机制，个别厂商系统会拦截副屏挂载，此时自动回落到单屏

## 反馈

问题、机型适配、面板样式建议都可以提 [Issues][issues]。附上机型、系统版本和一张双屏截图，
比文字描述有用得多。

## 免责声明

本项目是玩家制作的《CLANNAD》非官方重制作品。原作的角色、剧本、美术、配音、音乐及标识的相关权利
归各自权利人所有。请支持正版《CLANNAD》。

转载、改编或再分发本仓库及发行包中的第三方素材时，请遵守各项素材的许可条款，
并在需要时向相应权利人取得授权。

[upstream]: https://github.com/MuRongxin/CLANNAD-remake
[releases]: https://github.com/zjz1012/CLANNAD-remake/releases
[branch]: https://github.com/zjz1012/CLANNAD-remake/tree/dualscreen-subscreen
[pr]: https://github.com/MuRongxin/CLANNAD-remake/pull/14
[winit-issue]: https://github.com/rust-windowing/winit/issues/4911
[issues]: https://github.com/zjz1012/CLANNAD-remake/issues
