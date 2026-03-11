# 贡献指南

欢迎参与 H5 Animal Chess 项目！本指南将帮助您了解如何为项目做出贡献。

## 🚀 开始之前

### 行为准则
请遵守我们的 [行为准则](CODE_OF_CONDUCT.md)，确保社区友好、包容。

### 开发流程
1. **讨论功能**：在开始编码前，先在 Issues 或 Discussions 中讨论
2. **创建分支**：从 `develop` 分支创建功能分支
3. **提交代码**：遵循提交信息规范
4. **创建PR**：向 `develop` 分支发起 Pull Request
5. **代码审查**：等待至少一名维护者审查
6. **合并代码**：通过审查后合并到 `develop` 分支

## 🛠️ 开发环境设置

### 1. 克隆仓库
```bash
git clone https://github.com/[username]/h5-animal-chess.git
cd h5-animal-chess
```

### 2. 安装依赖
```bash
npm install
```

### 3. 启动开发服务器
```bash
npm run dev
```

### 4. 运行测试
```bash
# 运行所有测试
npm test

# 运行特定测试
npm test -- --run <test-name>

# 运行测试并生成覆盖率报告
npm run test:coverage
```

## 📝 代码规范

### 代码风格
- 使用 **ESLint** 和 **Prettier** 保持代码一致性
- 提交前运行 `npm run lint` 检查代码
- 使用 `npm run format` 自动格式化代码

### 提交信息规范
我们使用 [Conventional Commits](https://www.conventionalcommits.org/) 规范：

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

**类型 (type)**:
- `feat`: 新功能
- `fix`: bug修复
- `docs`: 文档更新
- `style`: 代码格式调整（不影响功能）
- `refactor`: 代码重构（既不是新功能也不是bug修复）
- `test`: 测试相关
- `chore`: 构建过程或辅助工具的变动

**示例**:
```
feat(game): 添加棋子移动动画
fix(ui): 修复移动端布局问题
docs(readme): 更新快速开始指南
```

## 🧪 测试

### 测试结构
```
tests/
├── unit/          # 单元测试
├── integration/   # 集成测试
└── e2e/          # 端到端测试
```

### 编写测试
- 单元测试：测试独立函数和组件
- 集成测试：测试模块间交互
- E2E测试：测试完整用户流程

### 测试覆盖率
- 目标：80%+ 代码覆盖率
- 运行 `npm run test:coverage` 查看覆盖率报告

## 🔄 分支策略

### 主要分支
- `main`: 生产就绪代码，受保护分支
- `develop`: 开发分支，功能集成

### 功能分支
- 命名：`feature/<feature-name>`
- 从 `develop` 分支创建
- 合并到 `develop` 分支

### 修复分支
- 命名：`bugfix/<bug-description>`
- 从 `develop` 分支创建
- 合并到 `develop` 分支

### 发布分支
- 命名：`release/v<version>`
- 从 `develop` 分支创建
- 合并到 `main` 和 `develop` 分支

## 📋 Pull Request 流程

### 创建PR
1. 确保代码通过所有测试
2. 更新相关文档
3. 填写PR模板中的所有部分
4. 添加适当的标签

### PR审查
- 至少需要一名维护者批准
- 所有CI检查必须通过
- 解决所有审查意见

### 合并PR
- 使用 squash merge 或 rebase merge
- 删除功能分支
- 更新相关Issue状态

## 🐛 报告问题

### Bug报告
1. 使用 Bug Report 模板
2. 提供复现步骤
3. 包含环境信息
4. 添加截图或录屏（如适用）

### 功能请求
1. 使用 Feature Request 模板
2. 描述功能需求
3. 说明使用场景
4. 提供参考实现（如适用）

## 📚 文档

### 文档类型
- **API文档**: 代码注释生成的文档
- **用户指南**: 游戏使用说明
- **开发文档**: 技术架构和实现细节
- **部署指南**: 部署和运维说明

### 更新文档
- 代码变更时同步更新相关文档
- 使用清晰的Markdown格式
- 添加示例代码和截图

## 🏆 成为维护者

对项目有持续贡献并希望成为维护者？
1. 提交至少5个有意义的PR
2. 参与Issue讨论和PR审查
3. 联系现有维护者表达意愿

## ❓ 获取帮助

- 查看 [FAQ](docs/FAQ.md)
- 在 [Discussions](https://github.com/[username]/h5-animal-chess/discussions) 提问
- 加入我们的社区聊天

---

感谢您的贡献！🎉