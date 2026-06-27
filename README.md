# 🎮 经典坦克大战 (Battle City)

经典红白机坦克大战的 HTML5 复刻版，纯前端实现，零依赖。

![HTML5](https://img.shields.io/badge/Game-HTML5-orange)
![License](https://img.shields.io/badge/License-MIT-green)

## ✨ 游戏特性

- 🎯 **经典玩法** — 还原 FC 坦克大战核心玩法
- 🗺️ **3 个关卡** — 各具特色的地图设计
- 🤖 **敌方 AI** — 智能追踪和攻击
- 💥 **多种地形** — 砖墙、钢墙、水域、树林
- ⭐ **道具系统** — 升级、护盾、炸弹、加命
- 🔊 **音效** — Web Audio API retro 音效
- 📱 **纯前端** — 单文件 HTML，零依赖

## 🎮 操作说明

| 按键 | 功能 |
|------|------|
| ↑ ↓ ← → / WASD | 移动坦克 |
| 空格 | 射击 |
| P | 暂停/继续 |

## 🎁 道具说明

| 道具 | 效果 |
|------|------|
| ⭐ 星星 | 升级坦克（提高射速、双管、破钢） |
| 🛡️ 护盾 | 无敌护盾 |
| 💣 炸弹 | 消灭所有敌人 |
| ❤️ 生命 | 额外一条命 |

## 🗺️ 地形说明

| 地形 | 效果 |
|------|------|
| 🟫 砖墙 | 可被子弹摧毁 |
| ⬜ 钢墙 | 高级坦克可破 |
| 🟦 水域 | 坦克无法通过 |
| 🟩 树林 | 遮挡视线 |

## 🚀 本地运行

```bash
# 方法1: 直接打开
# 双击 index.html 即可

# 方法2: HTTP 服务器
npx serve .
# 或
python -m http.server 8080
```

## 📦 GitHub Pages 部署

1. 将此仓库推送到 GitHub
2. 进入仓库 **Settings** → **Pages**
3. Source 选择 **Deploy from a branch**
4. 选择 **main** 分支，目录选 **/ (root)**
5. 保存后通过 `https://<用户名>.github.io/<仓库名>/` 访问

## 🛠️ 技术栈

- HTML5 Canvas
- 原生 JavaScript (ES6+)
- Web Audio API
- CSS3

## 📄 License

MIT License
