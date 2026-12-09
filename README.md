# Gingerbread Village · Guildmas Stop O

Guildmas（factory.com/guildmas）O 站「Gingerbread Village」的作品仓库。

**线上地址（发布后）**：https://ncdeng.github.io/gingerbread-village/

## 这是什么

一个单文件的姜饼村网页（`index.html`，纯 canvas，不依赖任何外部资源）：

- 7 栋姜饼屋，屋顶和屋檐有糖霜，屋间有圣诞树，顶上挂一串彩灯，会下雪；
- 点窗户可以开关灯，点房子可以切换这栋楼的所有窗户；
- 右上角有 “下雪开关 / 切换夜晚 / 重置”，左下角显示已点亮的窗户数；全部点亮时弹出 “Merry Guildmas 🎄”。

## How it was built

- 起点是一份准备阶段的草稿 `index.html`（canvas 姜饼村）。
- 这一版是在 **Factory 桌面 App** 里用 **Workstreams** 生成的：运行位置是 **Local（box-desktop）**，模型是免费的 BYOK 模型 **WorkBuddy DeepSeek V4.1 Flash**（经本机 magpie 网关）。
- orchestrator 拆出 **TASK-1 “Upgrade gingerbread village scene”**，交给实现 agent 加工：新增 4 栋手工放置、屋顶样式各不相同的姜饼屋，保留下雪和昼夜切换，并加上右下角署名 “Built with Factory Workstreams (Local)”。
- orchestrator 随后自己用 **Playwright**（headless Chromium）做了验证：检查房子和窗户数量、署名文字、点击窗户/房子、全部点亮提示、重置、下雪开关和昼夜切换，以及控制台报错；还发现并修掉了一个宽屏（≥1330px）下新房子遮挡窗户的布局问题。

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

![白天](screenshots/village-day.jpg)

![夜晚](screenshots/village-night.jpg)

## O 站提交

- 链接：线上地址 https://ncdeng.github.io/gingerbread-village/
- 说明（示例）：
  > Gingerbread village web page built with a Factory Workstream running locally on my own computer, starting from a canvas village with snow and a day/night toggle and adding decorations with parallel agents.
