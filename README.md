# 🎮 坦克大战 (Tank Battle)

一个纯 HTML/CSS/JavaScript 实现的经典坦克大战网页游戏，无需任何依赖，直接在浏览器中打开即可游玩。

## 🕹️ 操作方式

| 按键 | 功能 |
|------|------|
| `W` / `↑` | 向上移动 |
| `S` / `↓` | 向下移动 |
| `A` / `←` | 向左移动 |
| `D` / `→` | 向右移动 |
| `Space` / `J` | 开火 |
| `P` | 暂停 / 继续 |
| `R` | 游戏结束后重新开始 |

📱 移动端支持触摸操控。

## ✨ 游戏特性

- 🏆 **多等级关卡** — 难度递增，地图随机生成
- 🧱 **多种地形** — 砖墙（可摧毁）、钢铁（不可摧毁）、水域、树丛
- 🎯 **AI 敌人** — 追踪玩家并自主射击
- 💎 **道具系统** — 5 种随机道具（加速、护盾、冻结、炸弹、加命）
- 💥 **粒子特效** — 爆炸粒子、屏幕震动
- 🎨 **像素风格** — 经典复古画风
- 📊 **计分系统** — 击杀数、生命值、等级显示

## 🚀 快速开始

1. 克隆仓库
```bash
git clone https://github.com/jia-yunda/tank-battle.git
```

2. 直接在浏览器中打开 `index.html` 即可开始游戏！

或者在本地启动一个简单的 HTTP 服务器：
```bash
# Python 3
python -m http.server 8000

# 然后访问 http://localhost:8000
```

## 🛠️ 技术栈

- 纯 HTML5 Canvas 渲染
- 原生 JavaScript (ES6+)
- 无任何第三方依赖

## 📸 截图

![游戏截图](screenshot.png)

---

🤖 Generated with [Claude Code](https://claude.com/claude-code)
