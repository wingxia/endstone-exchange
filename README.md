# Endstone Exchange

Endstone Exchange 是面向 Endstone 的 C++ 物品交易插件，支持世界交易点、命令方块背包一键出售、展示框一口价交易、交易所区域保护、完整 NBT 物品、MySQL 持久化和 UMoney 资金系统。

- 当前版本为 [**v1.10.1**](https://github.com/wingxia/endstone-exchange/releases/tag/v1.10.1)，适配 [Endstone 0.11.18](https://github.com/EndstoneMC/endstone/releases/tag/v0.11.18)。
- 构建状态：[main CI](https://github.com/wingxia/endstone-exchange/actions/workflows/ci.yml?query=branch%3Amain)

## 兼容性

| 组件 | 版本 |
| --- | --- |
| Endstone | 0.11.18（插件 API 0.11） |
| BDS | 1.26.71（协议 2259） |
| Python | 3.11 起，构建与运行时的主、次版本须一致 |
| UMoney | 260602 |
| Linux 编译器 | LLVM/Clang 20 + libc++ |
| 数据库 | MySQL 8 / MariaDB，InnoDB |

## 展示框一口价交易

1. 所有玩家都可以在铁砧中把普通木棍精确命名为 `price`，不需要管理权限。
2. 玩家手持 `price` 右击装有物品的展示框，填写 `1` 到 `5000` 的整数 `u` 价格。
3. 卖家或 OP 可再次右击该展示框修改价格或取消挂牌。
4. 买家左击已挂牌展示框，核对物品、卖家、价格和余额后确认付款。
5. 付款成功后，展示框内物品以完整 NBT 掉落。

挂牌期间展示框物品不能旋转、破坏，也不会被爆炸破坏。余额不足、物品被替换、重复确认或多人同时确认时不会产生重复扣款或重复成交。

## 世界交易点

- OP 使用精确命名为 `exchanger` 的木棍创建或关闭交易点。
- 方块、掉落物、展示框和可映射实体均可作为交易目标。
- 玩家右击交易点即可查看订单簿、余额和可出售数量。
- 支持限价买入、限价卖出、直接购买和直接出售。
- 价格优先级为价格优先、同价时间优先。
- 相同完整 NBT 的物品共享订单，不同物品快照分别交易。
- 简体中文、繁体中文、英文和日文界面按客户端语言自动显示。

## 命令方块背包一键出售

玩家空手或手持普通物品右击命令方块、连锁命令方块或循环命令方块，会看到一键出售确认框。确认后插件按以下规则处理玩家主背包和副手：

1. 只选择当前已有活跃交易点、且完整 NBT 与交易物快照完全相同的物品。
2. 每种物品先按订单簿当前最高买价成交，同价时优先成交更早的订单。
3. 没有买单或未全部成交的余量自动以每件 `1u` 建立限价卖单。
4. 没有被设为交易物的物品、不同 NBT 的物品及护甲栏物品保持不变；副手中的交易物按相同规则出售。
5. 相同完整 NBT 的多个物理交易点共享同一订单簿，只处理一次；数量超过单笔上限时自动拆单。

成交收入自动结算到 UMoney。未成交的 `1u` 卖单可通过 `/exchange orders` 查看或取消，取消后物品由正常的暂存领取流程安全返还。命令方块位于已配置的交易所保护范围内时，此交易入口仍然可用。

## 交易所保护范围

在 `plugins/exchange/config.toml` 中用同一维度的两个三维坐标点设置一个包含边界的长方体。两个点的顺序不限，维度名大小写不敏感；启用后，所有玩家（包括 OP）都不能在范围内破坏、放置或通过普通右键修改方块，爆炸也不会破坏范围内的方块。交易点、挂牌展示框和命令方块一键出售的交易交互仍可正常使用。

```toml
[protection]
enabled = true
dimension = "Overworld"
point1_x = -20
point1_y = 50
point1_z = -20
point2_x = 20
point2_y = 100
point2_z = 20
```

启用时必须填写全部六个坐标；修改后需重启服务端。

## UMoney

Exchange 在 Endstone 主线程直接调用 UMoney 的 `api_get_player_money` 和 `api_change_player_money`，读取和修改 UMoney 的整数余额。订单和交易临时余额在 Exchange 内部按交易分保存，金额单位为 `1 UMoney = 1u = 100 交易分`。玩家不需要手动换算或划转资金。

- 可用余额为 UMoney 余额和交易临时余额的合计；购买时按需直接扣减 UMoney 的整数余额。
- 卖家所得、订单取消、价格改善和失败交易的退款自动结算到 UMoney。
- 不足 1 UMoney 的交易临时余额按交易分保留，累计到整数单位后自动结算到 UMoney。
- UMoney 模式下 `/exchange addbalance` 不可用。

推荐配置：

```toml
[market]
initial_balance = 0

[economy]
provider = "umoney"
umoney_plugin = "umoney"
recovery_interval_ticks = 100
```

## 数据与恢复

- MySQL/InnoDB 保存账户、交易点、订单、成交记录、待领取物品和不可变资金账本。
- UMoney 余额变更保存调用前余额、目标余额和执行状态；重启恢复会区分未执行、已执行和余额冲突。
- 展示框成交使用持久化状态机，服务器中断后可继续完成扣款、清空展示框和生成唯一掉落物。
- 买入交付和卖出暂存使用可恢复状态，玩家离线或背包已满时物品保存在待领取队列。
- 物品匹配与交付包含类型、数据值、自定义名称、说明、附魔、耐久和确定性编码的完整 NBT。

## 命令与权限

| 命令 | 权限 | 作用 |
| --- | --- | --- |
| `/exchange give [在线玩家]` | `exchange.admin` | 发放名为 `exchanger` 的木棍 |
| `/exchange balance` | `exchange.use` | 查询可用余额（UMoney 与交易临时余额合计） |
| `/exchange orders` | `exchange.use` | 查看并取消自己的未完成订单 |
| `/exchange claim` | `exchange.use` | 领取暂存物品 |
| `/exchange addbalance <玩家> <金额>` | `exchange.admin` | 调整内部经济余额（UMoney 模式不可用） |
| `/exchange status` | `exchange.use` | 检查数据库、市场、资金操作和恢复队列 |

`exchange.use` 默认授予所有玩家，`exchange.admin` 默认授予 OP。

## 安装

1. 在服务端 Python 环境中安装 `endstone==0.11.18`，使用配套的 BDS 1.26.71。使用 UMoney 时安装 UMoney 260602 wheel。
2. Linux x86_64、Python 3.11 用户可直接下载 [插件 .so](https://github.com/wingxia/endstone-exchange/releases/download/v1.10.1/endstone_exchange-v1.10.1-linux-x86_64.so) 或 [完整安装包](https://github.com/wingxia/endstone-exchange/releases/download/v1.10.1/endstone-exchange-v1.10.1-linux-x86_64.tar.gz)，并用 [SHA256SUMS](https://github.com/wingxia/endstone-exchange/releases/download/v1.10.1/SHA256SUMS) 校验。其他 Python 版本请按下方步骤构建。停服后将插件复制到服务端 `plugins/endstone_exchange.so`，确保目录里只有一份 Exchange 插件。
3. 首次安装时启动一次服务端生成 `plugins/exchange/config.toml`，配置 MySQL 并按需启用 UMoney。由 1.10.0 升级可保留原配置和数据库。
4. 将配置文件权限限制为服务账号可读，例如 `chmod 600 plugins/exchange/config.toml`。
5. 重启服务端并执行 `exchange status`，确认 Exchange `1.10.1`、数据库和配置的经济系统均可用。

完整配置模板位于 [config/config.example.toml](config/config.example.toml)。

## 构建与测试

在 Endstone 所用的 Python 环境中运行以下命令，并安装对应版本的 Python 开发库。插件直接链接 `libpython`。例如，使用 Python 3.11 编译的插件应由 Python 3.11 运行。`--fresh` 会清除旧构建目录中缓存的 SDK 版本。

```bash
wget https://apt.llvm.org/llvm.sh -O /tmp/llvm.sh
chmod +x /tmp/llvm.sh
sudo /tmp/llvm.sh 20
sudo apt-get install cmake ninja-build pkg-config libc++-20-dev libc++abi-20-dev libmariadb-dev python3-dev

cmake --fresh -S . -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DPython_EXECUTABLE="$(command -v python3)" \
  -DCMAKE_CXX_COMPILER=clang++-20 \
  -DEXCHANGE_BUILD_TESTS=ON \
  -DEXCHANGE_BUILD_E2E_DRIVER=OFF
cmake --build build --parallel
ctest --test-dir build --output-on-failure
```

MySQL 集成测试必须使用独立测试库：

```bash
EXCHANGE_TEST_DB_CONFIG=/secure/path/config.toml \
ctest --test-dir build --output-on-failure
```

测试会清理测试库中以 `exchange_` 开头的表，测试配置不能指向生产数据库。

## 1.10.1 验证结果

- 在隔离的 Linux x86_64 环境中使用 Clang 20、Python 3.11 和 Endstone 0.11.18 完成 Release 构建，CTest 和 MariaDB 10.11 集成测试通过。
- 在 BDS 1.26.71 和 UMoney 260602 上用两个 Bedrock 测试客户端验证限价买入、命令方块一键出售、自动结算和重连领取。买家以每件 5u 买到 2 个钻石块，卖家收到 10u，余下 3 个按每件 1u 挂单，7 根羽毛保留。
- 展示框内的自定义命名绿宝石以 3u 成交。付款后、掉落前停服，移除测试驱动并重启，买家领取到 1 个绿宝石，未重复扣款。客户端成功解码英文悬浮文字、缩放比例和碰撞箱数据。

测试工具和用法见 [隔离服测试说明](tests/e2e/README.md)。

## v1.10.0 历史验证结果

- LLVM/Clang 20 Clean Release 构建通过，确认 `EXCHANGE_BUILD_E2E_DRIVER=OFF`，CTest 全部通过。
- 2026-08-27 在隔离的 NAS UDP 19141、全新地图 `ExchangeTestFreshV1100`、独立数据库、BDS 1.26.40 与 Endstone 0.11.8 运行时完成真实 Bedrock 假人回归；生产服进程未参与测试。
- 普通、连锁和循环命令方块入口均通过。核心场景中卖家背包有 5 个钻石块与 7 根羽毛，买单以 `5u` 收购 2 个：确认后 2 个成交并获得 `10u`，其余 3 个以 `1u` 挂单，在线背包探测确认钻石块为 0、7 根非交易物羽毛完整保留；买家重连后恰好领取 2 个钻石块。
- 限价买卖、直接买卖、部分成交、价格优先、取消返还、退款、离线领取、重连、共享订单簿、市场关闭/重开、非 OP 权限拒绝和保护范围内外交互均通过。
- 持久化核对确认买单已成交、卖单剩余 3 件且价格为 `1u`、成交为 2 件 × `5u`，资金账本差异与暂存、领取、转账恢复队列均为 0；最终卸载全部临时 E2E 驱动并以正式产物重启，恢复全新地图上的 1 个活跃交易点，数据库正常，未完成/待核对直接转账为 0。
- 展示框一口价路径继续由 CTest 与 v1.9.0 的完整 NAS 发布回归覆盖；本版本未修改展示框状态机。

## 许可证

[MIT](LICENSE)
