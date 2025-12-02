# 常见问题解答 (FAQ)

## 安装和配置

### Q: 如何安装项目依赖?
A: 运行 `yarn install` 或 `npm install`

### Q: 需要哪些环境变量?
A: 需要配置 `.env` 文件，包括:
- MAINNET_RPC_URL
- PRIVATE_KEY
- ETHERSCAN_API_KEY

## 使用问题

### Q: 如何运行脚本?
A: 使用命令 `npx hardhat run scripts/aaveBorrow.js`

### Q: 什么是 WETH?
A: WETH (Wrapped ETH) 是 ETH 的 ERC20 版本，用于在 DeFi 协议中交互

### Q: 为什么需要授权?
A: 在存入资产到 Aave 之前，需要授权协议可以使用你的代币

## DeFi 概念

### Q: 什么是抵押率?
A: 抵押率决定了你可以借出多少资产，通常是抵押品价值的一定百分比

### Q: 什么是健康因子?
A: 健康因子表示你的头寸安全程度，低于 1 会被清算

## 错误处理

### Q: 如果交易失败怎么办?
A: 检查:
1. Gas 费是否足够
2. 授权是否成功
3. 抵押品是否足够
4. 网络连接是否正常

### Q: 如何调试错误?
A: 使用 `console.log` 或 Hardhat 的调试工具

---

**更多问题?** 请在 GitHub Issues 中提问!
