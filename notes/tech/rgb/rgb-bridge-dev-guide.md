# RGB 跨链桥联调环境入门

给想跑通 / 联调 RGB ↔ Chain33 跨链桥（XBTC / RGB20 USDT）的开发者：代码在哪个分支、文档去哪看、怎么起本地 regtest 环境、怎么跑 Demo 与监控。细节都在仓库既有文档里，本文只做入口。

## 代码位置与分支

- 公开 fork：<https://github.com/bysomeone/plugin>（无需授权即可克隆）
- 分支：`feat-rgb-usdt-integration`
- 上游 PR：[33cn/plugin#1366](https://github.com/33cn/plugin/pull/1366)（draft，尚未合入 master）

```bash
git clone https://github.com/bysomeone/plugin.git
cd plugin
git checkout feat-rgb-usdt-integration
```

关键目录：

| 目录 | 内容 |
| --- | --- |
| `plugin/dapp/rgbx/cmd/ci/` | regtest harness（compose、脚本、E2E 用例） |
| `plugin/dapp/rgbx/cmd/ci/signet/` | signet harness 与 Demo |
| `plugin/dapp/lightclient/rpc/lightclient/neutrino/` | 光客户端 / 侧车 / 网关；`rgb-sidecar/` 为 Rust 源码 |
| `monitoring/` | 监控栈（Prometheus / Alertmanager / Grafana） |
| `docs/rgbx-bridge/` | 公开文档 |

## 文档去哪看

| 主题 | 文档 |
| --- | --- |
| 总索引 | [docs/rgbx-bridge/README.md](https://github.com/bysomeone/plugin/blob/feat-rgb-usdt-integration/docs/rgbx-bridge/README.md) |
| 前端 / 钱包对接 | [docs/rgbx-bridge/03-前端对接.md](https://github.com/bysomeone/plugin/blob/feat-rgb-usdt-integration/docs/rgbx-bridge/03-前端对接.md) |
| 部署 / 配置 / 运维 | [docs/rgbx-bridge/02-运维手册.md](https://github.com/bysomeone/plugin/blob/feat-rgb-usdt-integration/docs/rgbx-bridge/02-运维手册.md)、[docs/rgbx-bridge/02-1-部署与配置.md](https://github.com/bysomeone/plugin/blob/feat-rgb-usdt-integration/docs/rgbx-bridge/02-1-部署与配置.md) |
| 配置项权威说明 | [plugin/dapp/lightclient/rpc/lightclient/neutrino/CONFIG.md](https://github.com/bysomeone/plugin/blob/feat-rgb-usdt-integration/plugin/dapp/lightclient/rpc/lightclient/neutrino/CONFIG.md) |
| 跨链资产 EVM 映射 / 包装 ERC20 | [docs/rgbx-bridge/04-EVM资产映射.md](https://github.com/bysomeone/plugin/blob/feat-rgb-usdt-integration/docs/rgbx-bridge/04-EVM资产映射.md) |
| 监控栈 | [monitoring/README.md](https://github.com/bysomeone/plugin/blob/feat-rgb-usdt-integration/monitoring/README.md) |
| signet harness | [plugin/dapp/rgbx/cmd/ci/signet/README.md](https://github.com/bysomeone/plugin/blob/feat-rgb-usdt-integration/plugin/dapp/rgbx/cmd/ci/signet/README.md) |
| Demo | [plugin/dapp/rgbx/cmd/ci/signet/demo/README.md](https://github.com/bysomeone/plugin/blob/feat-rgb-usdt-integration/plugin/dapp/rgbx/cmd/ci/signet/demo/README.md)、[plugin/dapp/rgbx/cmd/ci/signet/demo/使用指南.md](https://github.com/bysomeone/plugin/blob/feat-rgb-usdt-integration/plugin/dapp/rgbx/cmd/ci/signet/demo/使用指南.md) |

## 本地 regtest 环境

推荐对接方用这套，不需要外部 BTC 节点。

前置：Docker Desktop（给 Docker 至少 4 GB 内存，Rust 侧车冷构建需要；磁盘留足）、Go 工具链、make。

```bash
make build_ci_dapp dapp=rgbx     # 编 chain33 / chain33-cli + rgbx 产物
cd build/ci/rgbx && ./docker-compose.sh env
```

`env` 动作会起 regtest btcd + main + 4 个 para + rgb-sidecar + gateway，完成 DKG、发行测试 USDT、回填资产 id，并在主链暴露 ethrpc（`http://127.0.0.1:8545`，chainId `2998`）、部署/复用 `XBTC` 与 `XRGB20_USDT` 两个 `RgbxToken` 包装合约；等侧车与桥可签名就绪后不跑测试用例，直接可用并打印端口、EVM RPC 与包装合约地址。

其它动作：

| 动作 | 作用 |
| --- | --- |
| `./docker-compose.sh test` | 重跑 E2E 用例 |
| `./docker-compose.sh run` | up + 全部用例 |
| `./docker-compose.sh down` | 停栈 |
| `./docker-compose.sh reset` | 删卷重置；下次需重新 DKG |
| `./docker-compose.sh up` | 只起容器，不含 DKG，不可直接用于对接 |

regtest 端口：

| 服务 | 端口 |
| --- | --- |
| 主链 JSON-RPC | 8801 / 8802 |
| ethrpc（EVM JSON-RPC） | 8545（chainId `2998`；本地 regtest 测试值，生产 bityuan 约定 `2999`） |
| 网关 HTTP | 18080（token 取 compose 的 `RGB20_GATEWAY_TOKEN` 缺省值，见 [plugin/dapp/rgbx/cmd/ci/docker-compose.yml](https://github.com/bysomeone/plugin/blob/feat-rgb-usdt-integration/plugin/dapp/rgbx/cmd/ci/docker-compose.yml)） |
| 侧车 gRPC | 50061 |
| 侧车 test HTTP | 50064 |
| btcd RPC | 18443（凭据见同一 compose 的 `BTCD_RPC_USER` / `BTCD_RPC_PASS` 缺省值） |
| btcd P2P | 18444 |

注意：btcd regtest 重启会清链（容器被重建 / 重启后，chain33 已提交的 BTC 头会失效）。已起的环境尽量原地复用，要全新环境用 `reset`。

完整回归（执行全部用例，耗时且会改动链上状态）：

```bash
make build_ci_dapp dapp=rgbx && make docker-compose dapp=rgbx
```

signet 环境需要外部 btcd + SSH 隧道 + rpc.cert + 水龙头 WIF，不是开箱即用；需要时看 [signet harness README](https://github.com/bysomeone/plugin/blob/feat-rgb-usdt-integration/plugin/dapp/rgbx/cmd/ci/signet/README.md)。

## Demo 与监控

### Demo

```bash
cd plugin/dapp/rgbx/cmd/ci/signet/demo
cp config.example.json config.json
go run . -config config.json
```

打开 `http://127.0.0.1:8099`。

当前仓库没有 regtest 专用的 Demo 配置模板，需手动把 `config.json` 改为本机 regtest 的值：

- `chain33.rpc`：`http://127.0.0.1:8801`
- `gateway.baseUrl`：`http://127.0.0.1:18080`，`gateway.bridgeToken` 填上面的网关 token
- `sidecar.grpc` / `sidecar.testHttp`：`127.0.0.1:50061` / `http://127.0.0.1:50064`
- `btc.network`：`regtest`
- `btc.rpcHost`：`127.0.0.1:18443`，`btc.rpcUser` / `btc.rpcPass` 填 compose 缺省凭据
- `btc.rpcCert`：`build/ci/rgbx/btcd-data/rpc.cert`
- `ops.paraNodes[].container` 与 `simulatedPayment.paraContainer`：用 `docker compose ps` 查到的实际容器名
- `simulatedPayment.enabled`：`true`，提供测试 USDT
- `evm.rpcUrl`：`http://127.0.0.1:8545`；`evm.chainId`：`2998`；`evm.nativeSymbol`：`BTY`；`evm.nativePrecision`：`8`
- `evm.assets`：`XBTC` 与 `XRGB20_USDT` 的包装合约地址取 `./docker-compose.sh env` 输出的 `EVM wrapper: ...` 两行（每次 `reset` 后重新部署，地址可能变化，需重新拷贝）
- EVM 测试水龙头（仅测试环境）：按需开启 `evm.faucetEnabled` / `evm.assetFaucetEnabled`；`evm.faucetKey` 应使用独立且有余额的测试账户（本地 harness 可用 `AUTH_KEY2`），不要留空回退到 `users[0]`；配置项与说明见使用指南

Demo 功能（四个页签）：**用户**页（BTC / USDT 充值提现、纯 BTC 链与 BTY 测试水龙头、发票校验面板位于 USDT 卡片内、RGBX 资产转账）；**EVM 钱包**页（MetaMask / OKX 等 EIP-6963 钱包选择、切换/添加网络、包装资产余额与 ERC20 转账、只发给当前 `0x` 地址的 BTY / XBTC 测试水龙头）；**治理**页；**开发者集成**页。细节见 [Demo README](https://github.com/bysomeone/plugin/blob/feat-rgb-usdt-integration/plugin/dapp/rgbx/cmd/ci/signet/demo/README.md) 与 [使用指南](https://github.com/bysomeone/plugin/blob/feat-rgb-usdt-integration/plugin/dapp/rgbx/cmd/ci/signet/demo/使用指南.md)。

### 监控（可选）

见 [monitoring/README.md](https://github.com/bysomeone/plugin/blob/feat-rgb-usdt-integration/monitoring/README.md)。regtest 下需先把 `monitoring/prometheus/prometheus.yml` 的网关抓取目标改为 `host.docker.internal:18080`，然后：

```bash
cd monitoring && cp .env.example .env && ./scripts/gen-cert.sh && docker compose up -d
```

Grafana：`https://127.0.0.1:3000`。

对账命令：

```bash
rgbx-reconcile -asset RGB20_USDT -asset BTC \
  -chain33-rpc http://127.0.0.1:8801 \
  -sidecar-grpc 127.0.0.1:50061 \
  -gateway-url http://127.0.0.1:18080 \
  -gateway-token <token> \
  -metrics-push http://127.0.0.1:9091
```

`<token>` 同上（compose 的 `RGB20_GATEWAY_TOKEN` 缺省值）。regtest 暂无对应的 `run.sh monitoring` 自动化脚本。

## 已知缺口 / 注意

- regtest 暂无专用 Demo 配置模板与监控一键脚本，需按上文手动配置；EVM 包装合约地址以 `env` 输出为准。
- 所有 key / token 均为测试环境默认值，无真实资产。
