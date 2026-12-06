# @chexian/cli — cx

chexian-api 只读命令行客户端。PAT（个人访问令牌）鉴权，权限完全继承令牌关联用户（数据范围 / 可访问路由），服务端架构层强制只读（任何 POST/PUT/DELETE 一律 403）。

## 安装

**一键安装（推荐，含 Agent 接入）**：下载二进制 → SHA-256 校验 → 安装 → `cx login` → `cx mcp install`，见下方「接入 Agent（MCP）」。

```bash
curl -fsSL https://raw.githubusercontent.com/alongor666/cx-cli/main/scripts/install.sh | sh     # macOS / Linux
```

```powershell
irm https://raw.githubusercontent.com/alongor666/cx-cli/main/scripts/install.ps1 | iex          # Windows
```

只装 cx 不接 Agent：加环境变量 `CX_SKIP_MCP=1`；固定安装的二进制版本：`CX_VERSION=v1.5.2`（安装脚本本身始终取 `main` 上的最新版）。

手动安装：从 [Releases](https://github.com/alongor666/cx-cli/releases) 下载对应平台文件（单文件自包含，60–100MB，覆盖 macOS / Linux(glibc) / Windows 的 x64 与 arm64，无需 Node）。

> **`@chexian/cli` 目前没有发布到 npm**：`npm install -g @chexian/cli` 会 404。请勿安装任何同名第三方包。有 Node ≥ 22 的开发者可按「仓库内开发运行」从源码构建。

二进制随附 `SHA256SUMS`，安装前建议校验：

```bash
shasum -a 256 -c SHA256SUMS --ignore-missing         # macOS / Linux
```

```powershell
Get-FileHash .\cx-windows-x64.exe -Algorithm SHA256  # Windows，与 SHA256SUMS 比对
```

从源码运行要求 Node ≥ 22：源码使用 `import ... with { type: 'json' }`（JSON 模块 import attributes），Node 22 起稳定；更早版本不受支持。

## 登录

```bash
cx login                     # 交互式隐藏输入 PAT；管道输入亦可：op read ... | cx login
                             # --token cx_pat_xxx.yyy 会进 shell history，不推荐
cx whoami                    # 验证身份与数据范围
```

PAT 在 Web 端「设置 → 访问令牌」生成。配置存放位置：macOS / Linux 为 `~/.chexian/config.json`，Windows 为 `%USERPROFILE%\.chexian\config.json`。

> **Windows 用户请注意**：写配置时代码指定了 `0o600` 权限（仅属主可读），用于防止同机其他用户读到 PAT。**该保护在 Windows 上不生效**——NTFS 不映射 POSIX 权限位，Node 会静默忽略该参数（不报错），文件将继承所在目录的默认 ACL。若该机器存在其他登录用户，请改用环境变量 `CX_PAT` 不落盘，或自行用 `icacls` 收紧该文件权限。

## 接入 Agent（MCP）

`cx mcp` 是内置的 stdio MCP server：启动时拉 `/api/auth/route-catalog`，把每条只读查询路由映射成一个 `cx_query_*` 工具，另加 `cx_discover_*` 与 `cx_whoami`。令牌复用 `cx login`（或 `CX_PAT`），**Agent 配置里不写 PAT**。

```bash
cx mcp install                           # 先自检（拉起 cx mcp 列工具），再写入本机检测到的 Agent
cx mcp install --client cursor,codex     # 只写指定客户端
cx mcp status                            # 各 Agent 配置状态
cx mcp uninstall                         # 移除条目（PAT 另用 cx logout 清）
```

| 客户端 id | 写入方式 |
|---|---|
| `claude-code` | `claude mcp add --scope user chexian -- <cx> mcp` |
| `codex` | `codex mcp add chexian -- <cx> mcp` |
| `cursor` | `~/.cursor/mcp.json` → `mcpServers.chexian` |
| `claude-desktop` | `claude_desktop_config.json` → `mcpServers.chexian` |
| `zcode` | `~/.zcode/cli/config.json` → `mcp.servers.chexian` |

JSON 文件写前备份为 `<文件>.cx-bak`，原子替换；文件不是合法 JSON 时拒绝写入。条目统一为 `{"command": "<cx 绝对路径>", "args": ["mcp"]}`，升级只需替换二进制。单次工具结果默认上限 100000 字节（超限按行截断并明示），可用 `CX_MCP_MAX_BYTES` 调整。

### 远端客户端（ChatGPT 等）：`cx mcp http`

stdio 之外还有 Streamable HTTP 入口 `cx mcp http`，给只接受远端 HTTPS 端点的客户端（ChatGPT 开发者模式 connector）。监听地址拒绝 `0.0.0.0` 等通配值（不校验内网/公网归属——公网暴露交给你自己的反向代理策略，默认 127.0.0.1）；访问令牌 `CX_MCP_HTTP_TOKEN`（≥32 字符，`openssl rand -hex 32`）以 `Authorization: Bearer` 或 URL 路径 `/mcp/<令牌>` 携带——ChatGPT 的 connector 不支持自定义请求头，用后者（代价：反向代理须关闭该路径的访问日志）。该入口与 stdio 共用同一份工具面，但**不暴露 SQL 直通工具与保单级中收台账工具**（`cx_query_sql` 与 `cx_query_network_outlet_ledger`——后者投影行级 VIN 明细，CX-ADR-f03914 剔除名单同步收窄）。

```bash
CX_MCP_HTTP_TOKEN=$(openssl rand -hex 32) cx mcp http    # 默认 127.0.0.1:8788；HOST/PORT 环境变量可调
curl -s -X POST "http://127.0.0.1:8788/mcp/<同令牌>" -H 'content-type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'    # 本地自测
```

生产部署（VPS 常驻 + nginx 反代 + 专用账号 PAT）见部署 runbook；数据身份仍由 `cx login` 的 PAT 决定，行级权限 / 审计 / 限流与 Web 端同源。

VPS 运维已提供主机侧 mihomo 时，与主机共享网络命名空间的服务可按需为获授权的外部依赖配置 HTTP `http://127.0.0.1:7890` 或 SOCKS5 `socks5h://127.0.0.1:7890`。该回环地址供服务端客户端使用。启用前从实际部署环境验证目标请求，原有 MCP 入站反代及内网 API 沿用各自配置。

## 仓库内开发运行

```bash
bun install                  # 在 chexian-api 主仓中先 cd cli；在 cx-cli 镜像中直接在仓库根目录执行
bunx tsx src/index.ts --help
bun run typecheck && bun run test   # 提交前检查（CI 同样执行）

# 构建后以 cx 运行
bun run build && bun link
```

## 命令总览

| 命令 | 说明 |
|---|---|
| `cx login` / `cx logout` | 保存 / 清除本地 PAT |
| `cx whoami [-f json]` | 当前用户、角色、数据范围、tokenId、baseUrl（不输出 PAT） |
| `cx capabilities` | 服务端登记的远程分析能力、参数 schema、固定参数、结果 schema、时间口径和目标领域 |
| `cx analyze <capability>` | 执行登记的远程聚合分析并校验结果 schema；多省账号必须显式指定 `--targetBranch`；`--evidence` 输出 skills 证据包 |
| `cx routes [--tag t] [--search kw] [--refresh]` | 列出全部查询路由（按 tag 分组；24h 本地缓存；含 timeWindow 时间口径列：window 任意窗口 / rolling 近 N 天 / policy-year 保单年度切片 / ytd-progress 年度计划进度 / cohort-development 批次发展 / snapshot 状态快照） |
| `cx query <key\|path> [--参数=值 ...]` | 调用查询路由（核心命令，见下） |
| `cx sql "<SELECT...>"` / `cx sql -` | DuckDB SQL 直通（强制聚合 + 行级权限自动注入；`-` 读 stdin） |
| `cx fields [--groupable]` | 字段注册表（含 PolicyFact 可查真值 column/queryable） |
| `cx metrics [--category c]` | 指标注册表 |
| `cx describe <relation>` | 自省视图 schema（列名/类型；联邦白名单内 PolicyFact / 派生视图） |
| `cx cube --metric=<id> [--dims=d1,d2]` | 语义层「指标 × 任意维度子集」可组合查询（续保族需 --start/--end/--cutoff） |
| `cx presets` | 筛选器 schema 与车型快捷预设 |
| `cx filters [--dimension d]` | 各筛选维度的可选值 |
| `cx data <version\|files\|metadata>` | 数据新鲜度 / 文件清单 / 数据集元数据 |
| `cx health` | 连通性诊断（服务存活 + 数据版本 + 延迟） |
| `cx batch [--concurrency n] [--summary]` | stdin 读 JSONL 批量调用（keep-alive 连接复用） |
| `cx config <get\|set\|unset\|list\|path>` | 本地配置管理（白名单：baseUrl） |
| `cx mcp [install\|uninstall\|status]` | stdio MCP server 与 Agent 配置写入（见「接入 Agent」） |
| `cx completion <bash\|zsh>` | 生成 shell 补全脚本（清单从命令注册运行时派生） |

## cx query 的三种寻址

```bash
cx query KPI --year=2026                  # 1) catalog key（大小写/中划线宽容：kpi、claims-detail-heatmap 均可）
cx query /kpi --year=2026                 # 2) catalog 登记的 path
cx query /repair/city                    # 3) 任意 / 开头 path 直通（不依赖 catalog，服务端仍鉴权）
```

常用选项：`--format table|json|csv`（非终端默认 json）· `--limit n`（客户端截断）· `--timeout ms`。

## 全局选项

全局选项可写在子命令前后，如 `cx -q health` 或 `cx health -q`。

| 选项 | 说明 |
|---|---|
| `--no-color` | 禁用彩色（也尊重 `NO_COLOR` 环境变量） |
| `--quiet / -q` | 抑制提示性 stderr 输出（错误仍打印） |
| `--verbose` | stderr 打印请求 URL 与耗时（注意：`cx fields --verbose` 是 fields 自己的选项，含义为附带 ETL 元数据） |

`--format / -f`（table / json / csv；终端默认 table，管道默认 json）是**各子命令**的选项，必须写在子命令之后：`cx whoami -f json`（`cx -f json whoami` 会报 unknown option）。

## 退出码契约

| 退出码 | 含义 |
|---|---|
| 0 | 成功 |
| 1 | 通用 / 服务端 / 网络错误 |
| 2 | 鉴权失败（PAT 缺失 / 失效，运行 `cx login`） |
| 3 | 权限不足（路由或数据范围受限） |
| 4 | 用法 / 参数错误 |
| 5 | 限流（429 重试后仍失败） |

## 管道与脚本示例

```bash
cx query KPI --year=2026 --format=json | jq '.[0]'
cx analyze operating-trend --startDate=2026-01-01 --endDate=2026-01-31 --targetBranch=SX
cx analyze agent-earned-loss-frequency --startDate=2026-01-01 --endDate=2026-12-31 \
  --dateField=policy_date --agentNames=中国邮政集团有限公司山西省分公司 \
  --targetBranch=SX --evidence --format=json
cx query TREND --granularity=week --format=csv > trend.csv
echo "SELECT org_level_3, SUM(premium) p FROM PolicyFact GROUP BY 1 ORDER BY p DESC" | cx sql -
cx routes --format=json | jq -r '.[].key'
cx data version --format=json | jq -r '.data_date // .date'
if ! cx health -q; then echo "服务异常"; fi
```

`--evidence` schema v2 额外包含服务端 `requestId`、能力 `resultSchema`，以及规范化参数、请求和结果的 SHA-256 指纹。对象键顺序不会改变指纹；结果字段缺失或响应形态偏离目录契约时命令 fail-closed，不输出看似成功的证据包。

## 配置优先级

`CX_BASE_URL` / `CX_PAT` 环境变量 > `~/.chexian/config.json` > 默认 `https://chexian.cretvalu.com`。

- 环境变量只在当前进程生效，**永远不会被写进配置文件**（`cx config set` / `cx login` / `cx logout` 只修改文件中对应的键）。`cx config list` 会标出每一项的来源（env / file / default）。
- `cx login` 先用新 PAT 校验，成功后才写盘；校验失败时原有配置保持不变。配置文件损坏或无法读取时拒绝写入，避免冲掉其中的令牌。
- baseUrl 必须是 http(s)，不能带凭据或查询串；非本机地址使用明文 `http://` 时会告警（PAT 将以明文传输）。
- MCP：`CX_MCP_TIMEOUT_MS` 设置单次请求超时（默认 120000）；`CX_MCP_MAX_BYTES` 设置单次工具结果上限。

CI / 脚本场景建议全程环境变量，不落盘：

```bash
CX_BASE_URL=http://localhost:3000 CX_PAT=cx_pat_xxx.yyy cx query KPI
```

## 能力边界（设计约束）

- **只读**：服务端 `readonlyMiddleware` 架构层拦截，CLI 无任何写操作
- **PAT 自助管理**：需要会话登录，请使用 Web 端（NL2SQL 已按 CX-ADR-020 冻结，见主仓 `docs/decisions/20260903-ai-native-os-mainline.md`）
- 路由能力由服务端 `route-catalog` 唯一事实源驱动，服务端新增查询路由后 CLI 自动可用：`cx query <新路由>` 在本地缓存未命中时会自动强制刷新缓存重试一次（无需手动 `cx routes --refresh`，缓存 TTL 24h）

详见主仓 `开发文档/PAT_GUIDE.md`（cx-cli 镜像中不包含）。

## 独立仓库镜像（alongor666/cx-cli）

本子目录是 SSOT，[`alongor666/cx-cli`](https://github.com/alongor666/cx-cli) 是从此自动同步的**只读镜像**。Windows 用户下载文档 / 截图脚本 / `index.html` 在 `manual/` 子目录。

**同步机制**：主仓 `.github/workflows/sync-cx-cli.yml` 监听 `main` 分支 `cli/**` 路径变更，自动 squash 同步到 `cx-cli` main。`manual/` 也走该流水线。

**不要直接改 cx-cli 仓库** — 任何改动会被下次同步覆盖。所有 PR 走 `alongor666/chexian-api`。

**镜像延迟**：PR 合并到 chexian-api main 后约 1-3 分钟出现在 cx-cli main（受 GitHub Actions 排队时间影响）。`gh run watch` 在 chexian-api 看 `Sync cli to cx-cli` workflow。

**首次设置**：需 user 创 PAT + 配 secret，见 workflow 文件顶部注释 step 1-2。
