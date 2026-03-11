# H5 Animal Chess

基于HTML5的斗兽棋游戏，支持本地双人对战

## 🎮 游戏介绍

H5 Animal Chess 是一款基于HTML5技术开发的斗兽棋游戏，支持本地双人对战。游戏完全在浏览器中运行，无需安装任何插件。

### 游戏特点
- 🎯 **纯前端实现**：基于HTML5 Canvas/WebGL渲染
- 👥 **本地双人对战**：支持同一设备上的双人对战
- 📱 **响应式设计**：适配桌面和移动设备
- 🎨 **精美UI**：现代化的游戏界面和动画效果
- ⚡ **快速响应**：流畅的游戏体验

## 🚀 快速开始

### 开发环境
```bash
# 克隆项目
git clone https://github.com/[username]/h5-animal-chess.git

# 进入项目目录
cd h5-animal-chess

# 安装依赖
npm install

# 启动开发服务器
npm run dev
```

### 生产构建
```bash
# 构建项目
npm run build

# 预览构建结果
npm run preview
```

## 📁 项目结构

```
h5-animal-chess/
├── src/
│   ├── assets/      # 静态资源（图片、音效等）
│   ├── components/  # 可复用组件
│   ├── game/        # 游戏核心逻辑
│   ├── utils/       # 工具函数
│   └── styles/      # 样式文件
├── public/          # 公共资源
├── tests/           # 测试文件
└── docs/            # 项目文档
```

## 🎯 游戏规则

### 棋子类型（共8种）
1. **象 (Elephant)** - 等级8
2. **狮 (Lion)** - 等级7
3. **虎 (Tiger)** - 等级6
4. **豹 (Leopard)** - 等级5
5. **狼 (Wolf)** - 等级4
6. **狗 (Dog)** - 等级3
7. **猫 (Cat)** - 等级2
8. **鼠 (Mouse)** - 等级1

### 特殊规则
- **鼠可下水**：鼠是唯一可以进入河道的棋子
- **鼠可吃象**：鼠可以吃掉象（等级最低吃等级最高）
- **狮虎跳河**：狮和虎可以跳过河道
- **陷阱效果**：进入陷阱的棋子失去攻击力

### 胜利条件
1. 进入对方兽穴
2. 吃掉所有对手棋子

## 🛠️ 技术栈

- **前端框架**: Vue 3 / React (待定)
- **游戏渲染**: HTML5 Canvas / Pixi.js
- **样式**: Tailwind CSS / SCSS
- **构建工具**: Vite
- **代码质量**: ESLint, Prettier, TypeScript
- **测试**: Vitest, Playwright

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情。

## 🤝 贡献指南

欢迎贡献！请阅读 [CONTRIBUTING.md](CONTRIBUTING.md) 了解如何参与项目开发。

## 🐛 问题反馈

发现bug或有功能建议？请 [创建Issue](https://github.com/[username]/h5-animal-chess/issues)。

## 📞 联系方式

- 项目仓库: [https://github.com/[username]/h5-animal-chess](https://github.com/[username]/h5-animal-chess)
- 问题反馈: [Issues](https://github.com/[username]/h5-animal-chess/issues)
- 讨论区: [Discussions](https://github.com/[username]/h5-animal-chess/discussions)

---

**开始游戏，享受乐趣！** 🎲