# 落日湾：极速环线 / Sunset Bay: Speed Loop

原创都市赛车小游戏，单文件 HTML5 作品，浏览器直接打开就能玩。

试玩：https://quiditatis-pixel.github.io/racing-game/

## Telegram

已接入 Telegram Web App：在 Telegram 内打开时自动全屏、配色跟随游戏主题，下载按钮隐藏（Telegram 内不支持下载）；在普通浏览器里打开则完全不变。

- 入口：https://quiditatis-pixel.github.io/racing-game/
- 机器人需在 BotFather 里建好后，把菜单按钮（Menu Button）指向上面这个链接。
- 机器人头像：`sunset-bay-bot-avatar.jpg`（1024×1024，日落滨海赛道跑车，建机器人后在 BotFather 里 /setuserpic 上传）。

## 玩法

- 第三人称追尾视角，滨海公路赛道，六车同场跑 3 圈
- 漂移集气：转向时按住漂移键进入滑行，集气满了按喷射加速
- 道具：撞取紫色道具箱，随机获得护盾（挡一次攻击）或脉冲（减速前方对手）
- 完赛显示名次和总用时，可以重赛

## 操作

| 键盘 | 触屏 |
| --- | --- |
| ← → 转向，↓ 刹车（自动油门） | 左侧转向按钮，右侧刹车 |
| 空格 漂移 | 漂移按钮 |
| N 氮气喷射 | 氮气按钮 |
| X 使用道具 | 道具按钮 |
| P 暂停 | 暂停按钮 |

## 画面效果（已修好待发布）

- 云朵改为多瓣立体形状、更白更明显；太阳光晕加大并加了亮边；高速速度线改到暗角之后绘制、更粗更亮，另加一组由中心向外扩散的速度线；轮毂提亮。改动已在本地验证（语法 + 模拟渲染），等确认后推送到 GitHub Pages 再实测。

## 技术

- 单个 `index.html`，Canvas 2D 渲染；为支持 Telegram Web App 引入了 telegram-web-app.js（telegram.org），加载失败时游戏仍可正常运行
- 直接双击 `index.html` 或用任意静态服务器打开即可（例如 `python -m http.server 8000`）
- 素材全部为程序生成的几何图形与配色，无第三方资源

## 来源

玩法与规则来自《落日湾：极速环线》开发交接稿 v1.0；本文件为可运行的 2D Canvas 版本。
