# Hardhat DeFi 项目\_55

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Hardhat](https://img.shields.io/badge/Built%20with-Hardhat-FFDB1C.svg)](https://hardhat.org/)

## 📖 项目简介

这是一个基于 Hardhat 的 DeFi（去中心化金融）项目，演示如何与 Aave 协议进行交互。本项目展示了如何：

-   将 ETH 转换为 WETH（Wrapped ETH）
-   在 Aave 协议中存入资产作为抵押品
-   借出其他资产（如 DAI）
-   偿还借款
-   查询账户数据和借贷能力

## 🎯 项目特点

-   ✅ 完整的 Aave V2 协议交互示例
-   ✅ 使用 Chainlink 价格预言机获取实时价格
-   ✅ 支持主网分叉测试
-   ✅ 包含完整的借贷流程演示
-   ✅ 模块化的代码结构，易于理解和扩展

## 🛠 技术栈

-   **Hardhat**: 以太坊开发环境
-   **Ethers.js**: 以太坊库，用于与区块链交互
-   **Aave Protocol V2**: 去中心化借贷协议
-   **Chainlink**: 去中心化预言机网络
-   **Solidity**: 智能合约开发语言

## 📦 安装依赖

```bash
# 克隆项目
git clone https://github.com/你的用户名/hardhat-defi_55.git
cd hardhat-defi_55

# 安装依赖
yarn install
# 或
npm install
```

## ⚙️ 配置环境变量

创建 `.env` 文件并配置以下变量：

```bash
# RPC 节点 URL（可以使用 Alchemy 或 Infura）
MAINNET_RPC_URL=你的主网RPC_URL

# 私钥（测试用，不要使用真实资金的私钥）
PRIVATE_KEY=你的私钥

# Etherscan API Key（用于验证合约）
ETHERSCAN_API_KEY=你的Etherscan_API_Key
```

## 🚀 使用方法

### 运行 Aave 借贷脚本

```bash
# 在主网分叉上运行
npx hardhat run scripts/aaveBorrow.js --network hardhat
```

### 脚本执行流程

1. **获取 WETH**: 将 ETH 转换为 WETH
2. **授权**: 授权 Aave 协议使用你的 WETH
3. **存入抵押品**: 将 WETH 存入 Aave 作为抵押品
4. **查询借贷能力**: 获取可借贷的金额
5. **借出资产**: 借出 DAI（基于抵押品价值）
6. **偿还借款**: 偿还借出的 DAI

## 📁 项目结构

```
hardhat-defi_55/
├── contracts/              # 智能合约
│   └── interfaces/         # 接口文件
│       ├── AggregatorV3Interface.sol  # Chainlink 价格预言机接口
│       ├── IERC20.sol                 # ERC20 代币接口
│       ├── ILendingPool.sol           # Aave 借贷池接口
│       └── IWeth.sol                  # WETH 接口
├── scripts/               # 脚本文件
│   ├── aaveBorrow.js     # Aave 借贷主脚本
│   └── getWeth.js        # 获取 WETH 的脚本
├── hardhat.config.js     # Hardhat 配置文件
├── helper-hardhat-config.js  # 辅助配置（网络地址等）
└── package.json          # 项目依赖
```

## 📚 核心概念

### 什么是 Aave？

Aave 是一个开源的去中心化借贷协议，允许用户：

-   **存入资产**并赚取利息
-   **借出资产**用于其他用途
-   **闪电贷**：无需抵押的即时贷款

### 什么是 WETH？

WETH（Wrapped ETH）是 ETH 的 ERC20 代币版本。因为 ETH 本身不符合 ERC20 标准，所以需要"包装"成 WETH 才能在 DeFi 协议中使用。

### 接口模式

本项目使用接口（Interface）来与已部署的合约交互，而不需要完整的合约实现代码。这是一种高效的设计模式。

## 🔍 代码示例

### 获取 Lending Pool

```javascript
async function getLendingPool(account) {
    const lendingPoolAddressesProvider = await ethers.getContractAt(
        "ILendingPoolAddressesProvider",
        LENDING_POOL_ADDRESS_PROVIDER,
        account
    )
    const lendingPoolAddress = await lendingPoolAddressesProvider.getLendingPool()
    const lendingPool = await ethers.getContractAt("ILendingPool", lendingPoolAddress, account)
    return lendingPool
}
```

### 存入抵押品

```javascript
await lendingPool.deposit(wethTokenAddress, amount, userAddress, 0)
```

### 借出资产

```javascript
await lendingPool.borrow(daiAddress, amount, BORROW_MODE, 0, userAddress)
```

## 🧪 测试

```bash
# 运行测试（如果有）
npx hardhat test

# 生成覆盖率报告
npx hardhat coverage
```

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request！请参考 [CONTRIBUTING.md](CONTRIBUTING.md) 了解详细的贡献指南。

### 如何贡献

1. Fork 本项目
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 提交 Pull Request

## 📋 待办事项

-   [ ] 添加更多 Aave 协议功能示例
-   [ ] 支持 Aave V3 协议
-   [ ] 添加单元测试
-   [ ] 添加闪电贷示例
-   [ ] 支持更多 DeFi 协议集成

## ⚠️ 注意事项

-   本项目仅用于学习和演示目的
-   不要在主网上使用测试私钥
-   请确保理解代码逻辑后再在主网上操作
-   DeFi 操作存在风险，请谨慎使用

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情

## 🔗 相关链接

-   [Aave 官方文档](https://docs.aave.com/)
-   [Hardhat 文档](https://hardhat.org/docs)
-   [Ethers.js 文档](https://docs.ethers.io/)
-   [Chainlink 文档](https://docs.chain.link/)

## 👨‍💻 作者

-   学号: xxx055
-   GitHub: [@drh123](https://github.com/drh123)

## 🙏 致谢

-   Patrick Collins 的 [Hardhat FreeCodeCamp 教程](https://github.com/PatrickAlphaC/hardhat-defi-fcc)
-   Aave 团队提供的优秀协议
-   Hardhat 开发团队

---

⭐ 如果这个项目对你有帮助，请给个 Star！
