# QMT-MCP · 中文使用说明

> 基于 FastMCP 与 XTQuant 的模块化量化交易助手，把策略生成、下单执行与回测分析封装成 MCP 工具，供 AI 助手调用。
>
> 来源仓库：https://github.com/zexiwenyi/QMT-MCP ｜ 可见性：公开 ｜ 主分支：main
> 最后同步：2026-06-20 ｜ 文件数：54

## 一、这是什么

`QMT-MCP`（原 README 标注版本 2.0.0）是一个把国金/迅投 QMT 交易客户端接入 Model Context Protocol 的服务端项目。它以 `main.py` 为 FastMCP 服务器入口，将行情数据处理、双均线策略生成、自定义策略保存、下单与撤单等能力暴露为 MCP 工具，让支持 MCP 的 AI 助手可以通过自然语言驱动 A 股交易流程。项目自带多层风险控制参数与回测绩效评估，适合学习"AI 助手 + QMT"的工程链路，而非开箱即用的成熟交易系统。

## 二、核心机制

- **MCP 工具化**：用 `@mcp.tool()` 注册工具，对外提供 `place_order`、`cancel_order`、`save_qmt_strategy`、`generate_ma_strategy` 四个主要工具。
- **SSE 直连**：推荐以 `QUANTMCP_HOST/PORT/TRANSPORT` 启动服务，客户端通过 `http://127.0.0.1:8000/sse` 接入；也支持 `command/args` 模式由客户端拉起服务。
- **XTQuant 桥接**：通过 `QMT_PATH`、`QMT_SESSION_ID`、`QMT_ACCOUNT_ID` 连接本机 QMT 客户端的 `userdata_mini` 目录与交易账户。
- **模块化分层**：`src/tools` 放交易与 QMT 工具，`src/strategies` 放策略生成与双均线实现，`src/utils` 放 XTQuant 客户端和数据处理器。
- **三层风控**：交易层限制单笔金额/单票持仓/最小数量/市价单价差；策略层限制回撤、夏普、杠杆与止损；系统层监控连接状态并记录日志。
- **回测评估**：输出总收益率、年化收益率、最大回撤、波动率、夏普比率、交易次数与胜率等指标。

## 三、目录结构

```
QMT-MCP/
├── main.py                      # FastMCP 服务器主入口，注册 MCP 工具
├── config.json                  # 系统配置文件
├── requirements.txt             # Python 依赖
├── .env.example                 # 环境变量模板（需复制为 .env 填写）
├── create_env_example.py        # 生成环境变量示例的脚本
├── layout.png                   # 原 README 演示视频封面图
├── src/
│   ├── config.py                # 配置管理，支持环境变量
│   ├── tools/                   # MCP 工具实现
│   │   ├── trading_tool.py      # 下单/撤单工具
│   │   └── qmt_tool.py          # QMT 策略工具
│   ├── strategies/              # 策略模块
│   │   ├── ma_strategy.py       # 双均线策略
│   │   └── strategy_generator.py# 策略生成器
│   └── utils/                   # 工具模块
│       ├── xtquant_client.py    # XTQuant 客户端封装
│       └── data_handler.py      # 数据处理器
└── logs/                        # 日志输出目录
```

## 四、快速开始

环境要求：Python 3.8+、Windows（XTQuant 仅支持 Windows）、已安装并登录的 QMT/迅投量化客户端。

```bash
git clone https://github.com/zexiwenyi/QMT-MCP.git
cd QMT-MCP
pip install -r requirements.txt
```

创建 `.env`，按本机环境填写关键项（其余参数可沿用 `.env.example`）：

```env
QUANTMCP_HOST=127.0.0.1
QUANTMCP_PORT=8000
QUANTMCP_TRANSPORT=sse
QMT_PATH=D:\QMT\userdata_mini
QMT_SESSION_ID=12345
QMT_ACCOUNT_ID=你的交易账户ID
QMT_STRATEGY_DIR=D:\QMT\mpython
MAX_ORDER_VALUE=100000.0
MAX_POSITION_VALUE=500000.0
MIN_ORDER_QUANTITY=100
MARKET_ORDER_SPREAD=0.1
DEFAULT_SYMBOL=000001.SZ
```

启动客户端登录后再启动服务：

```bash
python main.py
# 服务地址：http://127.0.0.1:8000
```

在 MCP 客户端（Claude Desktop / Cline / Cursor 等）中使用 SSE 直连配置：

```json
{
  "mcpServers": {
    "qmt-mcp": {
      "type": "sse",
      "url": "http://127.0.0.1:8000/sse",
      "timeout": 60,
      "autoApprove": []
    }
  }
}
```

调用示例（通过 MCP 接口执行）：

```python
place_order(symbol="000001.SZ", quantity=100, price=10.5, direction="BUY")
generate_ma_strategy(symbol="000001.SZ", short_period=5, long_period=20, strategy_name="my_ma")
```

## 五、注意事项

- **实盘警告**：本项目仅供学习、谨慎实盘。下单前用 QMT 模拟盘充分验证，`quantity` 必须为 100 的整数倍，回测收益不代表未来表现。
- **环境限制**：XTQuant 仅支持 Windows；`QMT_PATH` 必须指向本机 `userdata_mini` 目录，连接失败请检查客户端是否已登录。
- **风控配置**：`MAX_ORDER_VALUE`、`MAX_POSITION_VALUE`、`MARKET_ORDER_SPREAD` 等参数直接在 `.env` 修改；实盘建议先调低限额。
- **文档来源**：原 README 的"项目地址/问题反馈/wiki"均指向 `https://github.com/guangxiangdebizi/QMT-MCP`，克隆示例仍是占位符 `<repository-url>` 与 `Nondescript-MCP` 目录名。本仓库很可能是该项目的 fork 或二次整理版，引用时请注明上游出处；本说明中的克隆地址已替换为当前仓库。
- **许可证**：原 README 声明 MIT，仓库文件树中未列出 LICENSE 文件，使用前请向上游确认。
- **文档完整性**：原 README 中的演示视频与配置表格已提炼，细节以原仓库 README 为准。

## 六、相关链接

- 原仓库：https://github.com/zexiwenyi/QMT-MCP
- 原 README 指向的上游项目：https://github.com/guangxiangdebizi/QMT-MCP
- 演示视频（Bilibili）：https://www.bilibili.com/video/BV1SFGjz6EKN/?vd_source=26053b834f0ddd4f57b22169d74b6f78
