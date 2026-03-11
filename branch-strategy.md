# H5 Animal Chess 分支策略

## 分支类型

### 主要分支
1. **`main`** - 生产就绪分支
   - 受保护分支
   - 只能通过PR合并
   - 始终保持稳定可部署状态

2. **`develop`** - 开发分支
   - 受保护分支
   - 功能开发集成分支
   - 从 `main` 分支创建
   - 合并到 `main` 分支进行发布

### 支持分支
3. **`feature/*`** - 功能分支
   - 命名格式：`feature/<feature-name>`
   - 从 `develop` 分支创建
   - 合并到 `develop` 分支
   - 示例：`feature/user-authentication`

4. **`bugfix/*`** - Bug修复分支
   - 命名格式：`bugfix/<bug-description>`
   - 从 `develop` 分支创建（生产bug从 `main` 创建）
   - 合并到 `develop` 分支（或 `main` 分支用于热修复）
   - 示例：`bugfix/login-error`

5. **`release/*`** - 发布分支
   - 命名格式：`release/v<version>`
   - 从 `develop` 分支创建
   - 合并到 `main` 和 `develop` 分支
   - 示例：`release/v1.0.0`

6. **`hotfix/*`** - 热修复分支
   - 命名格式：`hotfix/<issue-description>`
   - 从 `main` 分支创建
   - 合并到 `main` 和 `develop` 分支
   - 示例：`hotfix/critical-security-fix`

## 分支保护规则

### `main` 分支保护
- **要求PR审查**: 至少1个批准
- **要求状态检查**: 所有CI检查必须通过
- **限制推送**: 禁止直接推送
- **线性历史**: 要求线性提交历史
- **管理员覆盖**: 允许管理员覆盖（紧急情况）

### `develop` 分支保护
- **要求PR审查**: 至少1个批准
- **要求状态检查**: 所有CI检查必须通过
- **限制推送**: 禁止直接推送
- **对话解决**: 要求所有对话已解决

## 分支命名规范

### 功能分支
```
feature/<feature-name>
feature/<issue-number>-<short-description>
```
示例：
- `feature/user-profile`
- `feature/123-add-login-form`

### Bug修复分支
```
bugfix/<bug-description>
bugfix/<issue-number>-<short-description>
```
示例：
- `bugfix/login-crash`
- `bugfix/456-fix-navigation`

### 发布分支
```
release/v<major>.<minor>.<patch>
```
示例：
- `release/v1.0.0`
- `release/v1.1.0`

### 热修复分支
```
hotfix/<issue-description>
hotfix/<issue-number>-<short-description>
```
示例：
- `hotfix/security-vulnerability`
- `hotfix/789-fix-data-leak`

## 工作流程

### 新功能开发
1. 从 `develop` 创建 `feature/*` 分支
2. 在功能分支上开发
3. 提交PR到 `develop` 分支
4. 通过代码审查和CI检查
5. 合并到 `develop` 分支
6. 删除功能分支

### Bug修复
1. 从 `develop` 创建 `bugfix/*` 分支
2. 在修复分支上工作
3. 提交PR到 `develop` 分支
4. 通过代码审查和CI检查
5. 合并到 `develop` 分支
6. 删除修复分支

### 发布流程
1. 从 `develop` 创建 `release/v*` 分支
2. 进行最终测试和修复
3. 合并到 `main` 分支（打标签）
4. 合并到 `develop` 分支
5. 删除发布分支

### 热修复流程
1. 从 `main` 创建 `hotfix/*` 分支
2. 修复问题
3. 合并到 `main` 分支（打补丁标签）
4. 合并到 `develop` 分支
5. 删除热修复分支

## 提交信息规范

使用 [Conventional Commits](https://www.conventionalcommits.org/) 规范：

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

**类型 (type)**:
- `feat`: 新功能
- `fix`: bug修复
- `docs`: 文档更新
- `style`: 代码格式调整
- `refactor`: 代码重构
- `test`: 测试相关
- `chore`: 构建过程或辅助工具变动

**示例**:
```
feat(game): 添加棋子移动动画
fix(ui): 修复移动端布局问题
docs(readme): 更新快速开始指南
```

## 分支管理工具

### 创建功能分支
```bash
git checkout develop
git pull origin develop
git checkout -b feature/feature-name
```

### 创建修复分支
```bash
git checkout develop
git pull origin develop
git checkout -b bugfix/bug-description
```

### 合并分支
```bash
# 切换到目标分支
git checkout develop
git pull origin develop

# 合并功能分支
git merge --no-ff feature/feature-name -m "Merge feature/feature-name"

# 推送更改
git push origin develop

# 删除本地和远程功能分支
git branch -d feature/feature-name
git push origin --delete feature/feature-name
```

## 最佳实践

1. **保持分支小且专注**: 一个分支一个功能/修复
2. **频繁合并**: 定期从 `develop` 分支拉取更新
3. **及时清理**: 合并后删除不再需要的分支
4. **使用描述性名称**: 分支名称应清晰描述其目的
5. **遵循规范**: 严格遵守分支命名和提交信息规范
6. **测试充分**: 确保所有更改都经过充分测试
7. **文档更新**: 相关文档随代码变更一起更新

## 异常处理

### 分支冲突
1. 优先使用 `git rebase` 而不是 `git merge`
2. 在合并前解决所有冲突
3. 保持提交历史清晰

### 紧急修复
1. 使用热修复分支
2. 快速但谨慎地处理
3. 事后进行完整测试

### 长期分支
1. 避免长期存在的功能分支
2. 定期从 `develop` 分支拉取更新
3. 考虑将大功能拆分为小功能分支

---

**最后更新**: 2026-03-11  
**版本**: 1.0  
**状态**: 待实施