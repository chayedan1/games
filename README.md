# 小游戏合集

纯前端 HTML5 小游戏合集，打开浏览器即可游玩，无需安装任何依赖。

**在线体验：https://games-lake-eight.vercel.app**

## 游戏列表

| 游戏 | 说明 |
|------|------|
| [贪吃蛇](snake.html) | 经典贪吃蛇，速度递增 + 障碍物 + 粒子特效，支持键盘和触屏 |
| [丧尸幸存者](survivor.html) | 俯视角生存射击，WASD 移动鼠标瞄准，抵抗一波波丧尸进攻 |
| [地牢探险](dungeon.html) | Roguelike 地牢探险，随机地图、4 种敌人、宝箱、升级、Boss |
| [广东麻将](mahjong.html) | 单机广东麻将，3 个 AI 对手，碰杠胡齐全，七对子 / 十三幺判定 |
| [Plinko](plinko.html) | 弹珠下落物理模拟，小球穿过钉板落入不同奖池 |
| [VoxelCraft](voxelcraft.html) | 3D 网页沙盒，基于 Three.js，放置和破坏方块 |

## 运行方式

直接用浏览器打开 `index.html` 即可进入游戏主页，点击对应卡片进入游戏。

或启动任意 HTTP 服务：

```bash
# Python
python -m http.server 8000

# Node.js
npx serve .
```

然后访问 `http://localhost:8000`。

## 部署

已部署在 Vercel，push 到 main 分支自动上线。

## 技术栈

- 纯 HTML / CSS / JavaScript
- Canvas 2D（大部分游戏）
- Three.js（VoxelCraft 3D 渲染）

## 兼容性

- 桌面端：Chrome、Firefox、Edge 等现代浏览器
- 移动端：支持触屏操作（贪吃蛇、丧尸幸存者等）
