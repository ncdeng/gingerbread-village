# Gingerbread Village · Guildmas Stop O

Guildmas（factory.com/guildmas）O 站「Gingerbread Village」的作品仓库。

**线上地址（发布后）**：https://ncdeng.github.io/gingerbread-village/

## 这是什么

一个单文件的姜饼村网页（`index.html`，纯 canvas，不依赖任何外部资源）：

- 7 栋姜饼屋，屋顶和屋檐有糖霜，屋间有圣诞树，顶上挂一串彩灯，会下雪；
- 点窗户可以开关灯，点房子可以切换这栋楼的所有窗户；
- 右上角有 “下雪开关 / 切换夜晚 / 重置”，左下角显示已点亮的窗户数；全部点亮时弹出 “Merry Guildmas 🎄”。

## 起点说明

`index.html` 目前是**准备阶段的草稿，不是用 Factory Workstreams 做的**。按 O 站规则 “Build a gingerbread village with Workstreams”，后面会在 Factory 桌面 App 里开一个 **Local Workstream**，以这份草稿为起点，让多个 agent 并行加工（例如糖果装饰、烟囱烟、更多互动），再提交。

## 本地预览

```bash
python3 -m http.server 8765
# 打开 http://127.0.0.1:8765/
```

## 发布到 GitHub Pages

1. 把本仓库推到 `ncdeng/gingerbread-village`（public，默认分支 `main`）。
2. 仓库 Settings → Pages → Build and deployment：Source 选 **Deploy from a branch**，Branch 选 **main**，目录选 **/ (root)**。
3. 等一两分钟，打开 https://ncdeng.github.io/gingerbread-village/ 确认能看到姜饼村。

`index.html` 在仓库根目录；`.nojekyll` 让 Pages 原样发布文件，不经过 Jekyll 处理。

## 截图

- `screenshots/screenshot_day.png`：白天
- `screenshots/screenshot_lit.png`：点亮部分窗户
- `screenshots/screenshot_night.png`：夜晚

## O 站提交

- 链接：线上地址 https://ncdeng.github.io/gingerbread-village/
- 说明（示例）：
  > Gingerbread village web page built with a Factory Workstream running locally on my own computer, starting from a canvas village with snow and a day/night toggle and adding decorations with parallel agents.
