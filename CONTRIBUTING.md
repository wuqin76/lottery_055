# 贡献指南

感谢你考虑为本项目做出贡献！这份文档将帮助你了解如何参与项目开发。

## 📋 行为准则

### 我们的承诺

为了营造一个开放和友好的环境，我们作为贡献者和维护者承诺：无论年龄、体型、残疾、种族、性别认同和表达、经验水平、国籍、个人外貌、种族、宗教或性取向如何，参与我们的项目和社区的每个人都将获得无骚扰的体验。

### 我们的标准

有助于创建积极环境的行为包括：

-   使用友好和包容的语言
-   尊重不同的观点和经验
-   优雅地接受建设性批评
-   关注对社区最有利的事情
-   对其他社区成员表示同理心

## 🚀 如何贡献

### 报告 Bug

如果你发现了 Bug，请创建一个 Issue，并包含以下信息：

1. **Bug 描述**：清晰简洁地描述问题
2. **重现步骤**：
    - 执行的命令或操作
    - 使用的网络环境
    - 相关的配置信息
3. **期望行为**：描述你期望发生什么
4. **实际行为**：描述实际发生了什么
5. **截图**：如果适用，添加截图帮助解释问题
6. **环境信息**：
    - Node.js 版本
    - Hardhat 版本
    - 操作系统

### 提出新功能

如果你有新功能的想法：

1. 首先创建一个 Issue 讨论这个功能
2. 描述功能的用途和价值
3. 如果可能，提供实现思路
4. 等待维护者的反馈

### 提交 Pull Request

#### 准备工作

1. Fork 本仓库
2. 克隆你的 Fork：

    ```bash
    git clone https://github.com/你的用户名/hardhat-defi_55.git
    cd hardhat-defi_55
    ```

3. 添加上游仓库：

    ```bash
    git remote add upstream https://github.com/drh123/hardhat-defi_55.git
    ```

4. 安装依赖：
    ```bash
    yarn install
    ```

#### 开发流程

1. **创建分支**：

    ```bash
    git checkout -b feature/你的功能名称
    # 或
    git checkout -b fix/你要修复的问题
    ```

2. **进行开发**：

    - 编写代码
    - 遵循项目的代码风格
    - 添加必要的注释
    - 确保代码通过 lint 检查

3. **提交更改**：

    ```bash
    git add .
    git commit -m "feat: 添加某某功能"
    # 或
    git commit -m "fix: 修复某某问题"
    ```

    提交信息格式：

    - `feat`: 新功能
    - `fix`: Bug 修复
    - `docs`: 文档更新
    - `style`: 代码格式调整
    - `refactor`: 代码重构
    - `test`: 测试相关
    - `chore`: 构建/工具链相关

4. **保持同步**：

    ```bash
    git fetch upstream
    git rebase upstream/main
    ```

5. **推送到你的 Fork**：

    ```bash
    git push origin feature/你的功能名称
    ```

6. **创建 Pull Request**：
    - 前往 GitHub 上你的 Fork
    - 点击 "New Pull Request"
    - 填写 PR 描述，说明你的更改
    - 等待代码审查

#### Pull Request 检查清单

在提交 PR 之前，请确保：

-   [ ] 代码遵循项目的编码规范
-   [ ] 通过了所有的 lint 检查（`yarn lint`）
-   [ ] 添加了必要的注释和文档
-   [ ] 更新了相关的 README 文档
-   [ ] 测试了你的更改（如果适用）
-   [ ] 提交信息清晰明了
-   [ ] 一个 PR 只解决一个问题或添加一个功能

## 💻 开发规范

### 代码风格

本项目使用以下工具保证代码质量：

-   **Prettier**: 代码格式化
-   **Solhint**: Solidity 代码检查
-   **ESLint**: JavaScript 代码检查（如果配置）

运行检查：

```bash
# 格式化代码
yarn format

# 检查 Solidity 代码
yarn lint

# 自动修复
yarn lint:fix
```

### JavaScript/Solidity 规范

-   使用有意义的变量名和函数名
-   函数应该简短且专注于单一职责
-   添加必要的注释，特别是复杂逻辑
-   使用 async/await 而不是 Promise 链
-   合约函数应添加 NatSpec 注释

### Git 提交规范

-   提交信息使用中文或英文，保持一致
-   每次提交应该是一个独立的逻辑单元
-   避免提交大量不相关的更改
-   提交前先 pull 最新代码

## 🧪 测试

如果你添加了新功能，请考虑添加测试：

```bash
# 运行测试
npx hardhat test

# 运行特定测试
npx hardhat test test/你的测试文件.js
```

## 📝 文档

好的文档和好的代码同样重要：

-   更新 README.md 如果你添加了新功能
-   添加代码注释解释复杂逻辑
-   在 CHANGELOG.md 中记录重要更改（如果有）

## 🤔 需要帮助？

如果你在贡献过程中遇到问题：

1. 查看已有的 Issues 和 PR
2. 阅读项目文档
3. 在 Issue 中提问
4. 联系项目维护者

## 📜 许可证

通过贡献代码，你同意你的贡献将在 MIT 许可证下发布。

---

再次感谢你的贡献！🎉
