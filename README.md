# Web3 ERC20 Token Balance Dashboard

一个简单的 Web3 应用，用于读取 ERC20 代币余额。

## 功能

- 连接 MetaMask 钱包
- 显示 ETH 余额
- 显示 ERC20 代币余额（默认：LINK、UNI）
- 支持自定义 ERC20 代币地址
- 自动刷新余额
- 在 Sepolia 测试网运行（只读调用，不消耗 Gas）

## 使用方法

1. 安装 MetaMask 浏览器扩展
2. 切换到 Sepolia 测试网
3. 打开 index.html
4. 点击"连接钱包"按钮
5. 查看余额或自定义代币地址

## 配置

可以在页面底部添加自定义 ERC20 代币地址和名称。

## 注意事项

- 需要浏览器支持 Web3（如 MetaMask）
- 推荐在 Sepolia 测试网使用
- 只读调用不消耗 Gas
- LINK代币可以从[Faucets](https://faucets.chain.link/)unichain-testnet获取，然后在钱包添加对应的代币合约地址验证代币是否获取成功（必须在对应网络下添加代币，否则无法显示LINK代币余额）
- UNI代币不好直接获取，但可以通过[uniswap](https://app.uniswap.org/swap?chain=sepolia)购买，购买的时候其中的购买代币要选择地址为：0x1f9840a85d5aF5bf1D1762F925BDADdC4201F984的uniswap，之后通过RPC获取UNI余额，钱包因为该UNI代币合约地址与其主网地址一致，导致无法添加该代币，无法直接看到UNI代币余额
- 各个网络下LINK代币合约地址可从此处查看[link-token-contracts](https://docs.chain.link/resources/link-token-contracts#sepolia-testnet)