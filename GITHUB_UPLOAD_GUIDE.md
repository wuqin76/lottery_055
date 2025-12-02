# GitHub 上传指南

本文档指导你如何将本地项目推送到 GitHub。

## 📋 准备工作

### 1. 创建 GitHub 仓库

1. 登录 [GitHub](https://github.com)
2. 点击右上角的 `+` 号，选择 `New repository`
3. 填写仓库信息:
    - **Repository name**: `hardhat-defi_55`
    - **Description**: `Hardhat DeFi 项目 - 学号055 - 完整的 Aave 协议交互教程`
    - **Visibility**: `Public` (公开) 或 `Private` (私有)
    - **不要**勾选 "Initialize this repository with a README"
4. 点击 `Create repository`

### 2. 配置 Git 用户信息 (如果还没配置)

```bash
git config --global user.name "你的GitHub用户名"
git config --global user.email "你的GitHub邮箱"
```

## 🚀 推送到 GitHub

### 方式一: HTTPS (推荐新手)

```bash
# 在项目目录下
cd /home/drh123/hardhat-lottery/hardhat-defi_55

# 添加远程仓库
git remote add origin https://github.com/你的用户名/hardhat-defi_55.git

# 推送到 GitHub
git push -u origin main

# 推送其他分支
git push origin dev
git push origin feature/add-tests
git push origin feature/add-docs
```

### 方式二: SSH (更安全)

**首先配置 SSH 密钥:**

```bash
# 生成 SSH 密钥
ssh-keygen -t ed25519 -C "你的邮箱@example.com"

# 查看公钥
cat ~/.ssh/id_ed25519.pub

# 复制公钥内容，然后:
# 1. 打开 GitHub -> Settings -> SSH and GPG keys
# 2. 点击 "New SSH key"
# 3. 粘贴公钥内容并保存
```

**然后推送:**

```bash
# 添加远程仓库 (SSH 方式)
git remote add origin git@github.com:你的用户名/hardhat-defi_55.git

# 推送
git push -u origin main
```

## 📦 完整推送脚本

创建一个脚本文件 `push_to_github.sh`:

```bash
#!/bin/bash

# 颜色输出
GREEN='\033[0;32m'
BLUE='\033[0;34m'
NC='\033[0m' # No Color

# 你的 GitHub 用户名
GITHUB_USERNAME="你的用户名"

echo -e "${BLUE}=== 开始推送到 GitHub ===${NC}"

# 检查是否已添加 remote
if git remote | grep -q "origin"; then
    echo -e "${GREEN}✓ Remote 已存在${NC}"
else
    echo -e "${BLUE}添加 remote...${NC}"
    git remote add origin https://github.com/$GITHUB_USERNAME/hardhat-defi_55.git
    echo -e "${GREEN}✓ Remote 添加成功${NC}"
fi

# 推送 main 分支
echo -e "${BLUE}推送 main 分支...${NC}"
git push -u origin main

# 推送 dev 分支
echo -e "${BLUE}推送 dev 分支...${NC}"
git push origin dev

# 推送 feature 分支
echo -e "${BLUE}推送 feature 分支...${NC}"
git push origin feature/add-tests
git push origin feature/add-docs

# 推送所有标签
echo -e "${BLUE}推送标签...${NC}"
git push --tags

echo -e "${GREEN}=== 推送完成! ===${NC}"
echo -e "${GREEN}访问: https://github.com/$GITHUB_USERNAME/hardhat-defi_55${NC}"
```

使用脚本:

```bash
# 给脚本执行权限
chmod +x push_to_github.sh

# 运行脚本
./push_to_github.sh
```

## 🔧 常见问题

### 问题 1: 推送被拒绝

```
error: failed to push some refs to 'https://github.com/xxx/hardhat-defi_55.git'
```

**解决方法:**

```bash
# 先拉取远程更改
git pull origin main --rebase

# 再推送
git push origin main
```

### 问题 2: 需要输入用户名密码

如果使用 HTTPS 方式，GitHub 现在要求使用 Personal Access Token (PAT) 而不是密码。

**获取 PAT:**

1. GitHub -> Settings -> Developer settings -> Personal access tokens -> Tokens (classic)
2. Generate new token
3. 选择权限: `repo` (完整仓库访问)
4. 复制生成的 token
5. 推送时使用 token 作为密码

### 问题 3: 更改远程仓库地址

```bash
# 查看当前 remote
git remote -v

# 修改 remote URL
git remote set-url origin https://github.com/新用户名/hardhat-defi_55.git

# 或者删除并重新添加
git remote remove origin
git remote add origin https://github.com/新用户名/hardhat-defi_55.git
```

## 📝 推送后的工作

### 1. 设置仓库描述和主题

在 GitHub 仓库页面:

1. 点击右侧的 ⚙️ (设置)
2. 添加描述: `Hardhat DeFi 教程项目 - Aave 协议交互示例`
3. 添加主题标签:
    - `hardhat`
    - `defi`
    - `aave`
    - `ethereum`
    - `solidity`
    - `blockchain`
    - `tutorial`

### 2. 创建第一个 Issue

示例 Issue:

**标题**: `[QUESTION] 欢迎大家提问和讨论`

**内容**:

```markdown
## 👋 欢迎来到 Hardhat DeFi_55 项目!

这是我的期末考查项目,演示如何与 Aave 协议交互。

### 📚 项目内容

-   ✅ 完整的 Aave V2 协议交互代码
-   ✅ 详细的中文文档
-   ✅ 分支管理演示
-   ✅ 五看三定战略分析

### 🤝 欢迎参与

如果你对这个项目感兴趣:

-   ⭐ 给个 Star 表示支持
-   👀 Watch 关注项目更新
-   🐛 发现问题请提 Issue
-   💡 有想法请提建议
-   🔀 欢迎提 Pull Request

### 📝 讨论话题

-   DeFi 协议学习经验
-   Hardhat 开发技巧
-   智能合约最佳实践
-   项目改进建议

期待与大家交流! 🎉
```

### 3. 邀请同学协作

发送邀请信息给同学:

```
嘿! 我创建了一个 DeFi 学习项目,欢迎来看看!

项目地址: https://github.com/你的用户名/hardhat-defi_55

这个项目演示了:
- Aave 协议交互
- Hardhat 开发环境
- Git 分支管理
- 完整的中文文档

如果你对 DeFi 开发感兴趣,欢迎:
⭐ Star 支持
💬 提 Issue 讨论
🔀 提 PR 贡献

一起学习进步! 🚀
```

### 4. 在 README 中添加项目链接

更新 README 中的 GitHub 链接为你的实际仓库地址。

## 📊 验证推送成功

访问你的 GitHub 仓库,应该看到:

-   ✅ 所有文件已上传
-   ✅ 多个分支 (main, dev, feature/\*)
-   ✅ 提交历史完整
-   ✅ README 正确显示
-   ✅ LICENSE 文件存在
-   ✅ Issue/PR 模板可用

## 🎯 下一步

1. **完善文档**

    - 根据实际测试更新文档
    - 添加截图和示例

2. **创建 Release**

    - 打标签: `git tag -a v1.0.0 -m "第一个版本"`
    - 推送标签: `git push --tags`
    - 在 GitHub 创建 Release

3. **推广项目**

    - 在技术社区分享
    - 写博客介绍
    - 与同学交流

4. **持续更新**
    - 修复 Bug
    - 添加新功能
    - 更新文档

---

## 🆘 需要帮助?

如果遇到问题:

1. 查看 Git 文档: https://git-scm.com/doc
2. 查看 GitHub 指南: https://guides.github.com/
3. 搜索 Stack Overflow
4. 向老师或同学求助

**祝你成功! 🎉**
