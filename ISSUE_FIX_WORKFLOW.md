# GitHub Issue 修复工作流程

## 标准修复步骤

### 1. 获取 Issue 详情
```bash
gh issue view <issue_number>
```

### 2. 理解问题
- 仔细阅读 issue 描述
- 识别问题的根本原因
- 确定受影响的代码区域

### 3. 搜索相关代码
- 定位需要修改的文件
- 理解现有代码逻辑
- 评估修改影响范围

### 4. 实施修复
- 创建新分支进行修复
- 编写必要的代码更改
- 遵循项目代码规范

### 5. 测试验证
- 编写单元测试
- 运行现有测试套件
- 手动测试修复效果

### 6. 代码质量检查
- 运行代码检查工具
- 执行类型检查
- 确保无新增警告或错误

### 7. 提交更改
- 编写清晰的提交消息
- 引用相关 issue 编号
- 遵循提交消息规范

### 8. 创建 Pull Request
- 推送分支到远程仓库
- 创建 PR 并关联 issue
- 填写 PR 描述和变更说明

## 提交消息规范

```
<type>(<scope>): <subject>

<body>

Fixes #<issue_number>
```

### Type 类型
- `fix`: 修复 bug
- `feat`: 新功能
- `docs`: 文档更新
- `style`: 代码格式调整
- `refactor`: 重构
- `test`: 测试相关
- `chore`: 构建或辅助工具变动

## 示例工作流

```bash
# 1. 查看 issue
gh issue view 1

# 2. 创建修复分支
git checkout -b fix/issue-1-game-difficulty

# 3. 进行代码修改
# ... 编辑文件 ...

# 4. 运行测试
npm test

# 5. 提交更改
git add .
git commit -m "fix(game): 优化游戏难度曲线

- 调整速度增长算法，使难度提升更平滑
- 修改 getInterval() 函数的计算逻辑

Fixes #1"

# 6. 推送并创建 PR
git push -u origin fix/issue-1-game-difficulty
gh pr create --title "修复 #1: 优化游戏难度曲线" --body "修复了游戏难度曲线过陡的问题，详见 #1"
```

## 注意事项

- 每个 issue 创建独立的分支
- 保持提交粒度适中
- PR 描述要清晰完整
- 及时响应 code review 意见
