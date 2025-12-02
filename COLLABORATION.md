# 协作指南

欢迎参与 Hardhat DeFi_55 项目的协作！本文档将帮助你了解如何与其他开发者有效协作。

## 🤝 参与方式

### 1. Star ⭐ 和 Watch 👀

如果你觉得这个项目对你有帮助：

-   **Star**: 点击右上角的 ⭐ 按钮表示支持
-   **Watch**: 关注项目动态，及时接收更新通知
    -   **Watching**: 接收所有通知
    -   **Releases only**: 仅接收发布版本通知
    -   **Ignore**: 不接收通知

### 2. 提出 Issue 💬

#### 何时创建 Issue：

-   发现 Bug 或错误
-   有新功能建议
-   对文档有疑问
-   需要技术帮助
-   想讨论技术方案

#### Issue 最佳实践：

1. **搜索已有 Issue**：避免重复提交
2. **使用模板**：选择合适的 Issue 模板
3. **清晰的标题**：`[BUG] 无法连接到主网` 比 `不工作` 好
4. **详细的描述**：包含环境、步骤、期望结果等
5. **添加标签**：帮助分类（bug, enhancement, question 等）

#### Issue 示例：

```markdown
标题: [BUG] 执行 aaveBorrow.js 时出现 approval 错误

环境:

-   OS: Ubuntu 22.04
-   Node: v18.17.0
-   Network: Hardhat 本地网络

重现步骤:

1. 运行 `npx hardhat run scripts/aaveBorrow.js`
2. 在 approveErc20 函数处失败

错误信息:
Error: transaction failed

期望: 应该成功授权并继续执行
```

### 3. 贡献代码 👨‍💻

#### 贡献流程：

```mermaid
graph LR
    A[Fork 项目] --> B[Clone 到本地]
    B --> C[创建分支]
    C --> D[编写代码]
    D --> E[测试]
    E --> F[提交 Commit]
    F --> G[Push 到 Fork]
    G --> H[创建 PR]
    H --> I[代码审查]
    I --> J{通过?}
    J -->|是| K[合并]
    J -->|否| D
```

#### 详细步骤：

**Step 1: Fork 并 Clone**

```bash
# Fork 项目到你的账号
# 然后 clone 你的 fork
git clone https://github.com/你的用户名/hardhat-defi_55.git
cd hardhat-defi_55

# 添加上游仓库
git remote add upstream https://github.com/drh123/hardhat-defi_55.git
```

**Step 2: 创建分支**

```bash
# 从 dev 分支创建功能分支
git checkout dev
git checkout -b feature/你的功能名称

# 或修复分支
git checkout -b fix/问题描述
```

**Step 3: 开发和测试**

```bash
# 编写代码
# ...

# 运行 lint 检查
yarn lint

# 运行测试（如果有）
npx hardhat test

# 格式化代码
yarn format
```

**Step 4: 提交代码**

```bash
# 暂存修改
git add .

# 提交（使用规范的提交信息）
git commit -m "feat: 添加 Uniswap 协议示例"
```

**Step 5: 保持同步**

```bash
# 获取上游更新
git fetch upstream

# 合并到你的分支
git rebase upstream/dev
```

**Step 6: 推送和 PR**

```bash
# 推送到你的 Fork
git push origin feature/你的功能名称

# 然后在 GitHub 上创建 Pull Request
```

### 4. 代码审查 🔍

#### 作为贡献者：

-   对审查意见保持开放态度
-   及时回复评论和问题
-   根据反馈修改代码
-   保持友好和专业

#### 作为审查者：

-   提供建设性的反馈
-   指出问题时解释原因
-   表扬好的实践
-   保持尊重和礼貌

### 5. 参与讨论 💭

#### GitHub Discussions

参与以下讨论：

-   **💡 Ideas**: 分享新想法
-   **🙏 Q&A**: 提问和回答问题
-   **📣 Announcements**: 项目公告
-   **🎉 Show and tell**: 展示你的使用案例

#### 讨论礼仪：

-   保持话题相关
-   尊重不同观点
-   避免重复话题
-   提供有价值的输入

## 🏷️ 标签系统

### Issue 标签

| 标签               | 说明         | 颜色    |
| ------------------ | ------------ | ------- |
| `bug`              | 问题或错误   | 🔴 红色 |
| `enhancement`      | 新功能或改进 | 🟢 绿色 |
| `documentation`    | 文档相关     | 🔵 蓝色 |
| `question`         | 问题咨询     | 🟣 紫色 |
| `good first issue` | 适合新手     | 🟡 黄色 |
| `help wanted`      | 需要帮助     | 🟠 橙色 |
| `duplicate`        | 重复的 Issue | ⚪ 灰色 |
| `wontfix`          | 不会修复     | ⚫ 黑色 |

## 🎓 学习资源

### 推荐给新贡献者

1. **Git 和 GitHub**

    - [GitHub Guides](https://guides.github.com/)
    - [Pro Git 书籍](https://git-scm.com/book/zh/v2)

2. **Hardhat 开发**

    - [Hardhat 官方文档](https://hardhat.org/docs)
    - [Solidity 文档](https://docs.soliditylang.org/)

3. **DeFi 概念**
    - [Aave 文档](https://docs.aave.com/)
    - [DeFi 教程](https://chain.link/education/defi)

## 🌟 贡献者名人堂

感谢所有贡献者的付出！

<!-- 这里会自动更新贡献者列表 -->

### 核心贡献者

-   [@drh123](https://github.com/drh123) - 项目创建者

### 代码贡献者

<!-- 待添加 -->

### 文档贡献者

<!-- 待添加 -->

### Bug 猎人

<!-- 待添加 -->

## 📞 联系方式

### 获取帮助

-   📝 **GitHub Issues**: 技术问题和 Bug 报告
-   💬 **GitHub Discussions**: 一般讨论和问答
-   📧 **Email**: [你的邮箱] (紧急事项)

### 社交媒体

-   🐦 **Twitter**: [@你的推特]
-   📱 **微信公众号**: [你的公众号]
-   💬 **Discord**: [Discord 链接]

## 📜 行为准则

### 我们的承诺

我们致力于为每个人提供友好、安全和受欢迎的环境。

### 我们的标准

**积极的行为包括：**

-   使用友好和包容的语言
-   尊重不同的观点和经验
-   优雅地接受建设性批评
-   关注对社区最有利的事情

**不可接受的行为包括：**

-   使用性化的语言或图像
-   攻击性/贬损性评论
-   公开或私下骚扰
-   未经许可发布他人私人信息

## 🎉 认可和奖励

### 贡献者认可

-   在 README 中列出所有贡献者
-   重要贡献者获得"核心贡献者"称号
-   每月评选"最佳贡献者"

### 贡献类型

所有形式的贡献都会被认可：

-   💻 代码贡献
-   📝 文档改进
-   🐛 Bug 报告
-   💡 功能建议
-   🌍 翻译
-   🎨 设计
-   📣 推广

## 📊 项目统计

<!-- GitHub 会自动显示这些统计 -->

-   **Stars**: 记得给我们一个 ⭐
-   **Forks**: 欢迎 Fork 和改进
-   **Issues**: 活跃讨论中
-   **Pull Requests**: 等待你的贡献

---

**让我们一起构建更好的 DeFi 教育项目！** 🚀

有任何问题？随时在 Issues 中提问！
