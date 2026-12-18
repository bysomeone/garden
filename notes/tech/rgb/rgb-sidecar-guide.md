# RGB 协议与 sidecar 方案，一次讲清楚

面向已了解 Chain33 BTC 跨链桥（lightclient + rgbx + TSS）的读者，在已有跨链知识的背景下，导读 **RGB 协议到底怎么运作**、以及我们**为什么用一个 Rust sidecar **来做跨链集成。不讲全部细节，但把大方向、关键点、和最容易误解的地方讲透。

---

## 1. 一句话总结

RGB 是一种“把资产账本搬下链”的方案：**比特币链上只存一个极小的“承诺”（指纹），真正的资产账本在参与者的软件里各自维护、互相验证**。我们要做的跨链桥，本质是“**帮 Chain33 学会验证 RGB 的账本**”——而这个验证逻辑在 Rust 生态里最成熟，所以用一个 Rust 小进程（sidecar）专门干这件事。

---

## 2. RGB 协议到底是什么

### 2.1 一个常见理解：seal UTXO 确实是最核心的东西

对 RGB 的一个常见印象是“RGB 就是一个 seal UTXO”，这个印象**方向正确**。在 RGB 里，资产的“所有权”确实锚定在一个比特币 UTXO 上——这个 UTXO 叫 **seal（封印）**：

- 谁能花这个 UTXO，谁就拥有它封住的那笔资产；
- 转账 = 花掉旧的 seal，产生一个新的 seal 落在收款人那边，资产跟着“搬家”。

**但 “seal UTXO” 只是冰山一角**。RGB 真正的难点，也是和比特币完全不同的地方，在下面三点。

### 2.2 核心思想：资产账本不在链上

比特币怎么记资产？每笔转账写进区块链，所有全节点都存一份。好处公开透明，代价是链越来越重。

RGB 换了个思路：

> **资产账本 = 一份“私人的账本”，放在参与者的软件里；比特币只负责“盖章”（存一个哈希指纹），证明“账本的这次变动和某一笔链上交易是绑定的”。**

打个比方：
- 比特币是一条大马路，人人都看得见；
- RGB 资产是马路两旁**仓库里的存货**——存货账本各自保管；
- 每次存货变化，仓库主人在**马路边贴一个指纹**（哈希承诺），这个指纹和某笔链上交易绑在一起；
- 别人要看存货账对不对，需要把**账本（consignment）给他看**，他用指纹验证账本没问题。

**这就是“客户端验证（client-side validation）”**：资产真伪由参与的各方软件验证，而不是由比特币矿工验证。

### 2.3 三个关键词，讲透 RGB

| 概念 | 白话 | 技术名 |
|---|---|---|
| **seal（封印）** | 一个装着“某笔资产所有权”的比特币 UTXO；谁能花它，谁拥有资产 | single-use seal，单次使用封印 |
| **承诺（commitment）** | 贴进比特币交易里的“指纹”，绑定“账本这次怎么变”。两种贴法：OP_RETURN（**opret**，简单）或 Taproot 脚本（**tapret**，更强） | opret / tapret commitment |
| **状态转移 + consignment** | 转账时钱包生成一份“文档”：从 seal A 转 X 个币到 seal B，并跑一遍合约规则确认合法。这份文档的指纹贴到链上，文档全文（**consignment**）直接发给对方 | state transition（状态转移）、consignment（交接文书） |

### 2.4 合约与 Schema：资产不是随便发的

RGB 资产由一份**合约**定义，合约里有一个 **Schema（模板）**规定这类资产怎么运转：

- **RGB20（IFA）**：同质化代币（FT），固定精度、可增发（发行者拥有增发权），如桥自有的 XRGB20_USDT；
- **UDA**：NFT；
- **BFA（Bridged Fungible Asset）**：桥接型同质化资产，Tether 发行的 USDT on RGB 走这个 Schema。BFA 的精度以合约为权威——桥从侧车读取合约精度、核对后写入链上 `crossChainInfo.precision`；精度未知时用 `4294967295`（`PrecisionUnknown`）作哨兵值，前端在此状态下禁止做金额换算；
- 等等。

每次转账，软件要**执行 Schema 里定义的逻辑**来校验（比如“转出的不能超过持有量”）。这个“执行逻辑”在一个叫 **AluVM** 的虚拟机里跑，数据用 **strict_types** 编码。这两样东西加上校验规则本身，构成 RGB 的“共识层”——**也是整件事最复杂、最难写对的部分**。

### 2.5 所以，“光看链上”为什么看不到 RGB 资产

因为资产账本根本不在链上，链上只有一个哈希指纹。**任何普通比特币浏览器上都看不到“某某地址有 1000 USDT”**。要看，必须：

1. 拿到转账的 consignment（交接文书）；
2. 用软件验证它（跑 Schema 逻辑、核对 seal 链、核对链上指纹对得上）。

**这也是对我们跨链桥最大的影响**：充值进桥的钱，光靠“看比特币区块”认不出来，必须“收到 consignment + 跑验证”才能确认。

---

## 3. 为什么需要 Rust sidecar

### 3.1 集成 RGB = 学会验证链下数据

我们现有的 BTC 桥是**链上验证**：看比特币区块、验 SPV 证明就够了。RGB 完全不同——它是**链下验证**：

- **充值**：要收到用户的 consignment，跑一遍客户端验证，确认资产真的到桥的 seal 上、金额正确；
- **提现**：要构造一份合法的状态转移（走 AluVM 执行、strict_types 编码），锚进一笔比特币交易。

这两件事就是“学会 RGB 共识”。而**共识验证是最不能写错的东西**——写错一点，就可能凭空铸造出没有实打实资产支撑的币，或把用户的钱卡住。

### 3.2 RGB 生态没有 Go 库

最现实的问题：**整个 RGB 生态的参考实现都是 Rust**（共识、虚拟机、编码全是）。Go 生态里没有现成可用的库。自己用 Go 从零写 = 约 1.5~2.5 万行，还要冒着“和官方实现不一致”的共识风险。

### 3.3 为什么不直接用现成的 RGB 程序（比如 RGB 闪电节点 RLN）？

我们认真评估过现成的 **RLN（RGB Lightning Node）**——Go 直接调它的 HTTP 接口就行，零 Rust 代码。但放弃了，三个硬伤：

1. **它自持密钥**（种子在自己手里），跟我们的“TSS 门限签名托管”冲突——资产交给它，就绕开了门限签名这道安全底线；
2. **alpha 软件**，官方声明“不对资金损失负责”；
3. **官方只支持测试网**，mainnet 的 RGB 功能要自己改代码。

### 3.4 所以：自己写一个小的 Rust sidecar

**sidecar = 一个独立的小 Rust 进程，专门负责“RGB 共识”这件事**：

- 持有**零私钥**（watch-only，只看不签）——所有签名都在我们的 TSS 门限组；
- 对 Go 桥暴露一个 **gRPC 接口**：你帮我验证这个 consignment / 帮我构造这笔提现；
- 链下把 RGB“看不懂的部分”全部消化掉，Go 桥只管编排和上链。

就像一个“翻译官”：Go 说 Chain33 的话，Rust 说 RGB 的话，sidecar 在中间做翻译和校验。

---

## 4. TSS 公钥的确定性派生：每用户 P2WSH 脚本

这里的约束最特别、也最容易误解：托管底座是 **TSS 门限签名**，5 个节点凑够 3 个才能签名，资产在 TSS 门限组控制的地址上。**TSS 组只有一个公钥，没有 BIP32 的 chain code**，没法像普通钱包那样从种子派生出任意子密钥。

早期 Spike 1 验证过“‘单脚本 P2WPKH、零派生 watch-only 钱包’可行”：所有地址都锁死成 TSS 那一个 P2WPKH 脚本，所有 seal 都落在 TSS 脚本上，TSS 能签。那是方案的**历史起点**，现行形态已经不是全系统单脚本。

**不需要 chain code，也能按冻结的确定性规格从 `(userID, TSS 群公钥)` 派生出每用户的 P2WSH 脚本**：

- `witnessScript = push(userID) || OP_DROP || push(tssPub) || OP_CHECKSIG`
- `program = SHA256(witnessScript)`
- `pkScript = OP_0 || push(program)`
- 规格标识 `spec = p2wsh-deposit-v1`

围绕这套规格，现行形态是：

- **每用户 BTC 充值脚本**与**每用户 RGB 封存脚本**都按同一方式派生；RGB 封存脚本的 push 数据带 `rgb-seal:` 域分隔前缀（`push(userID)` 换为 `push(rgb-seal: || userID)`），避免与充值脚本重合；
- 跨用户合并后的 RGB seal 落在共享封存脚本 `rgb-seal-pool` 上；
- 花费仍由同一把 TSS 门限私钥完成；桥的主池 / 手续费池仍是 TSS 控制的 P2WPKH 地址；
- 链上 `RegisterDepositScript` 绑定 userID → 脚本（同时登记 BTC 充值脚本与 RGB 封存脚本）；`GetDepositAddress` 只读登记表、不在现场派生；
- 参考实现：`plugin/dapp/rgbx/types/p2wsh_deposit.go`。

---

## 5. 整体架构

```mermaid
flowchart TD
    U[用户 App / 钱包]
    GW[网关]
    B[Go 桥<br/>neutrino, 无入站端口]
    S[sidecar<br/>Rust, full 形态 watch-only<br/>带账本 / 钱包]
    V[validator 侧车<br/>可选，只读校验 consignment]
    T[TSS 门限签名节点]
    C[Bitcoin 链]
    X[Chain33<br/>rgbx 执行器]

    U <-->|签名充值请求 / invoice / consignment 交付与标准 transport| GW
    GW <-->|SSE / polling，非权威，仅传输与事件账本| B
    B <-->|gRPC：验证 / 构造状态转移与 PSBT| S
    B -.->|可选| V
    B <-->|提现签名门控| T
    T <-->|主池 / 费池 btcwallet；每用户 P2WSH 充值地址；扫集归集回主池| C
    B <-->|登记 / 铸造 / 提现锁定与确认销毁 / 治理限额| X
```

一句话：**网关只做传输与事件账本，Go 桥负责编排与链上状态，sidecar 消化 RGB 共识，TSS 在底下把每一次花费都门限签名。**

---

## 6. 两条核心链路

### 6.1 充值（把链下资产变成 Chain33 上的资产）

**路径 A（RGB20 / USDT）**：

1. 用户 App 对规范消息签名后 `POST /deposit/requests`；
2. 桥生成 invoice（经网关返回给用户）；
3. 用户用支持 RGB transport 的钱包支付；
4. 桥经网关的标准 transport 拉取 consignment；
5. 侧车验证并结算；
6. 桥提交铸造交易——`rgbx` 执行器校验用户签名、SPV 证明、合约身份、确认深度与防重放；
7. 铸造等额的 XRGB20_USDT。

**路径 B（XBTC）**：

1. 链上 `RegisterDepositScript` 绑定每用户 P2WSH 充值地址；
2. 用户直接向该地址转 BTC；
3. 桥按脚本归因并等待确认深度；
4. 铸造 XBTC；
5. 后台扫集把用户 UTXO 归集回 TSS 主池。

### 6.2 提现（把 Chain33 资产变回链下资产）

1. 用户在 Chain33 提交 `Withdraw`：资产立即从用户余额转入确定性锁定地址并生成 pending（提交即扣）；
2. **BTC 提现**：桥用主池 / 费池钱包选输入，构造、签名并广播交易；确认后提交 `Confirm`（SPV + 确认深度 + 台账），从锁定地址 Burn；
3. **RGB20 提现**：
   - Go 桥先向 btcwallet 主池（手续费池）预留费输入候选并下发给 sidecar；
   - sidecar 构造状态转移与 PSBT（含 RGB 找零封印等），桥交叉核对；
   - RGB20 固定手续费读链上治理配置，发票金额 = 提现额 − 手续费（手续费为 0 时等于提现额；桥始终做精确比对）；
   - TSS 门限组签名 → 广播；
   - consignment 经标准 transport / 网关投递用户；
   - 等 BTC 确认后提交 `Confirm` 销毁锁定资产；
4. **失败退款**：未产生付款签名时，可经 CGGMP 组签名 `Unlock` 解锁退回（用户可见终态 `released`）。

---

## 7. 关键决策一览

| 决策 | 为什么 |
|---|---|
| 用 Rust sidecar，不自己用 Go 写 RGB | RGB 共识验证在 Rust 生态最成熟；Go 自写风险大、工作量大 |
| 不用现成 RLN | 它自持密钥（绕开 TSS）、alpha、不支持 mainnet |
| sidecar watch-only（零私钥） | 签名全部留在 TSS 门限组，安全底线不破 |
| 每用户 P2WSH 派生脚本 + 共享封存脚本（`rgb-seal-pool`） | TSS 只有一个公钥、无 chain code，按 `p2wsh-deposit-v1` 冻结规格从（userID, TSS 公钥）确定性派生；RGB 封存脚本带 `rgb-seal:` 域前缀避免重合 |
| 网关签名充值请求 + invoice | 网关不可伪造充值请求，链上复核签名；invoice 归因单笔充值 |
| 提现 PSBT 外部签名 + 主池费输入候选 | RGB 库构造交易、TSS 签名，两边职责分离；费输入由桥从 btcwallet 主池预留 |
| 提现确认后销毁 + `Unlock` 退款 | 确认前不销毁，避免资金双出；未付款签名可经 CGGMP 组签名解锁退回（`released`） |
| 侧车 validator 独立校验（第二阶段） | 签名节点可另配只读 `validator` 侧车独立校验 consignment，与带账本钱包的 `full` 形态隔离 |
| 两段式手续费模型 | RGB20 固定手续费读链上治理配置（发票金额 = 提现额 − 手续费，手续费为 0 时等于提现额，桥始终精确比对）；BTC 矿工费由桥从主池选输入 |
| 跨链资产 EVM 映射（P1/P2） | 通过 `rgbx` 预编译 + `RgbxToken` 包装合约把 rgbx 账户余额暴露为标准 ERC20；余额仍是 rgbx 账本，不另铸一份；EVM 内 burn 直接提现（P3）暂缓 |

---

## 8. 延伸阅读（当前实现文档）

本仓库（公开 fork，分支 `feat-rgb-usdt-integration`）中的现行实现文档：

- [docs/rgbx-bridge/01-系统设计.md](https://github.com/bysomeone/plugin/blob/feat-rgb-usdt-integration/docs/rgbx-bridge/01-系统设计.md)
- [docs/rgbx-bridge/03-前端对接.md](https://github.com/bysomeone/plugin/blob/feat-rgb-usdt-integration/docs/rgbx-bridge/03-前端对接.md)
- [docs/rgbx-bridge/04-EVM资产映射.md](https://github.com/bysomeone/plugin/blob/feat-rgb-usdt-integration/docs/rgbx-bridge/04-EVM资产映射.md)
- [plugin/dapp/lightclient/rpc/lightclient/neutrino/CONFIG.md](https://github.com/bysomeone/plugin/blob/feat-rgb-usdt-integration/plugin/dapp/lightclient/rpc/lightclient/neutrino/CONFIG.md)
- [docs/rgbx-bridge/README.md](https://github.com/bysomeone/plugin/blob/feat-rgb-usdt-integration/docs/rgbx-bridge/README.md)

本文原理部分长期有效；实现细节（字段、脚本规格、手续费 / 状态机）以上述仓库文档为准。同目录还有联调入口：[联调测试环境入门](rgb-bridge-dev-guide)。

更新说明：2026-12 按现行实现（RGB 0.11.2-rc.2 / BFA / P2WSH 每用户脚本 / 确认后销毁）修订。
