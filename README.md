# Hack Vault - 重入攻击 + delegatecall 挑战

## 挑战说明

这是一个区块链安全 CTF 挑战，目标是从预先部署的 Vault 合约中提取所有资金（ETH）。

考察三个核心概念：
- **delegatecall 存储碰撞** — 利用 delegatecall 在调用者上下文中修改存储
- **ABI 编码** — 通过低级 call 构造函数调用
- **重入攻击** — 利用状态更新在外部调用之后的漏洞

## 合约分析

### Vault.sol

- `VaultLogic` — 逻辑合约，包含 `changeOwner()` 用于验证密码后修改 owner
- `Vault` — 代理合约，通过 `fallback()` + `delegatecall` 将调用转发到逻辑合约，包含存款/提款功能

### 三个漏洞

1. **delegatecall 存储碰撞**：Vault 的 `fallback()` 使用 delegatecall 调用 VaultLogic。delegatecall 在 Vault 的存储上下文中执行代码，而两个合约的 slot 0 都是 `owner`、slot 1 在 VaultLogic 中是 `password` 但在 Vault 中是 `logic` 地址。因此 `changeOwner` 读取的 "password" 实际是 Vault 存储中的 `logic` 地址。

2. **提款函数的检查-效果-交互模式缺陷**：`withdraw()` 先发送 ETH，后更新 `deposites` 状态，导致重入攻击可能。

3. **无意义的条件检查**：`deposites[msg.sender] >= 0` 对 `uint` 类型永远为 true，任何人均可调用 withdraw。

## 攻击步骤

1. **获取 owner 权限**：通过低级 call 触发 Vault 的 `fallback()`，利用 delegatecall 调用 `changeOwner()`。传递的 "密码" 实际是 logic 合约地址的 bytes32 形式，因为 delegatecall 会读取 Vault 的存储 slot 1（即 logic 地址）。

2. **开启提款**：成为 owner 后调用 `openWithdraw()` 将 `canWithdraw` 设为 true。

3. **重入攻击**：部署 Attacker 合约，存入与 Vault 余额相等的 ETH，然后在 `receive()` 中反复调用 `withdraw()`，在 `deposites` 被清零前重复提取资金。

## 运行测试

```shell
forge test -vvv
```

## 本地部署（可选）

```shell
# 启动本地链
anvil

# 部署合约
forge script script/Vault.s.sol --rpc-url http://127.0.0.1:8545 --broadcast
```

## 文件结构

```
├── src/Vault.sol          # 挑战合约
├── test/Vault.t.sol       # 测试用例 + 攻击合约
└── script/Vault.s.sol     # 部署脚本
```

## 参考资料

- [区块链 CTF 安全挑战](https://learnblockchain.cn/article/3278)
- [Solidity ABI 编码](https://decert.me/tutorial/solidity/solidity-adv/ABI)
- [Solidity address & call](https://decert.me/tutorial/solidity/solidity-adv/addr_call)
