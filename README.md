# 昨日夜空的先锋机 · Pioneer of Last Night Sky

竖屏像素弹幕射击游戏。单人开发，纯原生 Canvas 2D，无任何第三方库、无构建步骤。

![260 帧前情动画 → 主菜单 → 60 关弹幕 → 6 位 BOSS](docs/preview.png)

## 玩

**在线版**：<https://wuzaki12.github.io/last-night-sky/>（GitHub Pages，双击即玩）

**B 站版**：<https://www.bilibili.com/toy/BZYRzjUyWj9QuBNP/index.html>（手机竖屏，带云存档）

**本地版**：直接双击 `index.html` 即可，不需要服务器、不需要安装任何东西。

## 操作

| 操作 | 键盘 | 手机 |
| --- | --- | --- |
| 移动 | 方向键 / WASD | 拖动屏幕 |
| 开火 | 自动 | 自动 |
| 切换光 / 暗形态 | `Z` | 右下角按钮（暂停面板里） |
| 光束锁链 | `X` | 右下角按钮（点一下） |
| 暂停 | `P` / `Esc` | 左下角按钮 |
| 重开 | `R` | — |
| 静音 | `M` | — |
| 帧率显示 | `F` | — |

## 做了什么

- **光暗双形态**：子弹与敌机分属两种属性，同色才能造成伤害，异色会被弹开
- **光束锁链**：自动锁定最近的若干目标并连锁束缚；把 BOSS 两个武器舱同时绑住会让它瘫痪
- **机魂大悦**：三条分支（踏 / 展 / 结），每级改变一种攻击方式
- **6 位 BOSS**：武装舰、风暴、深渊之眼、三头犬等，各有独立机制与弹幕
- **前情动画**：415 帧逐帧渲染，结束时用「睁眼」过渡到主菜单
- **探照灯**：主炮每升 2 级画面更亮，满级全盘可见

## 技术笔记

- 世界层按 `360×780` 绘制 → 降采样到 `180×390` → 最近邻放大 2 倍，
  所有画面都落在 2px 网格上，这是「像素感统一」的来源
- 文字先按 2× 字号绘制再缩回 1× 做二值化，避免 12px 下细笔画被切碎
- 固定步长 `1/60` 秒更新，掉帧不会让关卡计时变慢
- BOSS 机体全部用 `fillRect` 代码绘制，没有额外贴图

## 关于资源

为了让仓库保持「一个文件跑起来」的形态，**图片 / 音效 / 音乐 / 字体 / 前情帧
全部以 base64 内联在 `js/game.js` 里**，仓库中没有 `assets/` 目录。
这样做只是为了让仓库干净、开箱即玩，不构成任何形式的加密。

素材来源与许可见 [CREDITS.txt](CREDITS.txt)：音效为 Freesound 的 CC0 素材，
像素字体为 SIL OFL 1.1 的缝合像素字体，其余为项目自制。

## 许可

代码与美术：保留所有权利（All rights reserved），欢迎阅读与学习，转载或商用请先联系。
第三方素材遵循各自许可，见 CREDITS.txt。

---

Pioneer of Last Night Sky — a vertical pixel bullet-hell shooter.
Vanilla Canvas 2D, zero dependencies, single-file playable.
All art/audio/fonts are embedded as base64 inside `js/game.js` to keep the repo
self-contained and tidy. Licenses: see CREDITS.txt.
