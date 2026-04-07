# Shannon Lite 仓库分析与完整 Docker 部署方案（中文）

> 适用仓库：`KeygraphHQ/shannon`（当前仓库）
>
> 本文给出：架构分析、单机 Docker 部署、离线/内网优化、生产化建议、以及“国产 AI 兼容性”结论与改造路径。

## 1. 项目架构速览（先理解再部署）

Shannon Lite 采用“CLI + Temporal + Worker 容器”运行模型：

- `apps/cli`：控制面 CLI，负责校验凭据、拉镜像/构建镜像、拉起基础设施、启动扫描 worker。
- `docker-compose.yml`：仅包含基础设施（`temporal`，可选 `router`），**不直接常驻 worker**。
- `Dockerfile`：构建 `shannon-worker` 运行时镜像，内含 nmap/subfinder/whatweb/schemathesis/Playwright/Claude Code SDK 依赖。
- `apps/worker`：真正执行 pentest pipeline 的业务逻辑。

**核心运行流**：
1. `shannon start` 触发 CLI。
2. CLI 检查凭据模式（Anthropic API / OAuth / Bedrock / Vertex / Custom Base URL / Router）。
3. CLI 启动 `docker compose` 基础设施（Temporal，按需带 Router）。
4. CLI `docker run` 启动一个临时 worker 容器执行扫描。
5. 报告输出到工作区目录。

---

## 2. 先决条件

- Docker Engine 24+（推荐）
- Docker Compose v2
- Linux x86_64 / macOS（Windows 推荐 WSL2）
- 出网能力（若在线拉镜像与模型 API）
- Node.js 18+（只在你用 `npx` 或本地构建 CLI 时需要）

> 纯“镜像 + compose + docker run”方式下，不必在宿主装完整 Node 生态，但建议保留 CLI 以获得最小踩坑成本。

---

## 3. 完整 Docker 部署方案（推荐：源码本地构建模式）

以下是可复现、可落地的标准流程。

### 3.1 克隆与构建

```bash
git clone https://github.com/KeygraphHQ/shannon.git
cd shannon

pnpm install
pnpm build
```

### 3.2 凭据配置（6 选 1，只能启用一种）

创建 `.env`（本地构建模式会自动读取）：

```bash
# 方案 A（默认推荐）：Anthropic
ANTHROPIC_API_KEY=your_key

# 可选：控制 token 开销
CLAUDE_CODE_MAX_OUTPUT_TOKENS=64000
```

> 重要：不要同时配置多套 Provider 变量，否则 CLI 会拒绝启动。

### 3.3 启动一次扫描

```bash
./shannon start -u https://your-target-app.com -r /abs/path/to/target-repo
```

### 3.4 观察运行状态

```bash
./shannon status
./shannon logs <workspace_name>
```

Temporal UI：

```text
http://localhost:8233
```

### 3.5 停止与清理

```bash
./shannon stop
# 若要清卷：./shannon stop --clean
```

---

## 4. Docker 组件与端口说明

- `shannon-temporal`：
  - 7233（gRPC）
  - 8233（Web UI）
- `shannon-router`（可选 profile）：
  - 3456（路由网关）

默认都绑定 `127.0.0.1`，即仅本机访问，安全上是合理默认。

---

## 5. 生产/企业部署建议（完整方案）

### 5.1 镜像与供应链

- 在 CI 里构建并推送你自己的 `shannon-worker` 镜像到私有 Registry。
- 锁定镜像 digest，避免 `latest` 漂移。
- 定期重建镜像获取安全补丁（基础镜像是 Wolfi，更新频繁）。

### 5.2 网络与隔离

- 将 Temporal、Worker 放在独立安全网段。
- 对 worker 执行环境做 egress 白名单（目标系统 + 模型 API + 必要 DNS）。
- 如果目标是内网系统，建议在同 VPC/同网段部署 runner。

### 5.3 数据与审计

- 将 `workspaces` 与报告目录挂载到持久化卷。
- 将容器日志集中到 ELK/Loki/Splunk。
- 对扫描输入仓库做只读挂载（项目默认已是 `:ro`），保留结果目录可写。

### 5.4 并发与成本控制

- 通过配置中的 `pipeline.max_concurrent_pipelines` 调低并发（例如 2），减少速率限制与费用峰值。
- 统一设置 `CLAUDE_CODE_MAX_OUTPUT_TOKENS`，避免异常高 token 消耗。

### 5.5 可用性

- Temporal volume 做持久化备份。
- 扫描任务建议外层再包调度器（GitHub Actions Runner/Jenkins/K8s CronJob）。

---

## 6. 国产 AI 兼容性结论（重点）

## 结论一句话

**可以兼容，但分“原生兼容”和“改造兼容”两层：**

1. **原生最稳**：Anthropic 生态（直连/API、Bedrock、Vertex）。
2. **可改造兼容国产模型**：通过 Router 或自建兼容网关实现。

### 6.1 当前仓库已支持的 Provider 模式

- Anthropic API Key
- Claude OAuth
- AWS Bedrock
- Google Vertex AI
- Custom Base URL（要求 **Anthropic-compatible**）
- Router（实验性，默认示例支持 OpenAI/OpenRouter）

### 6.2 对“国产模型”的现实判断

#### 场景 A：你有 Anthropic 兼容网关（最容易）

若你的企业网关把国产模型封装成 Anthropic 兼容接口，可直接用：

```bash
ANTHROPIC_BASE_URL=https://your-gateway.example.com
ANTHROPIC_AUTH_TOKEN=xxx
ANTHROPIC_SMALL_MODEL=<gateway-model-small>
ANTHROPIC_MEDIUM_MODEL=<gateway-model-medium>
ANTHROPIC_LARGE_MODEL=<gateway-model-large>
```

这条路径改造最小。

#### 场景 B：国产平台主要提供 OpenAI 兼容接口

可走 Router 模式。当前仓库自带的 `router-config.json` 只有 OpenAI/OpenRouter 示例，你可以扩展 provider（例如指向企业内的 DeepSeek/通义/智谱兼容端点）。

> 注意：Router 在 README 中被标记为实验性（不保证稳定）。

#### 场景 C：完全不兼容 Anthropic/OpenAI 协议

需要二次开发一个协议转换层（Gateway），将 Shannon 的调用协议映射到目标模型 API。

---

## 7. 国产 AI 适配实施清单（可直接执行）

1. 先选路线：
   - 追求稳定：Anthropic 兼容网关（Custom Base URL）。
   - 快速 PoC：Router 扩展 provider。
2. 映射三层模型：small / medium / large（不要只配一个模型）。
3. 小流量验证：先对低风险靶场跑 3~5 次，比较：
   - Recon 是否完整
   - 漏洞复现实验成功率
   - 报告误报率
4. 再放量：逐步提高并发与任务规模。

---

## 8. 我对你问题的直接回答

- “给我完整 Docker 部署方案”：上面第 3~5 节就是可执行的完整方案（开发可用 + 企业可落地）。
- “想用国产 AI 能否兼容”：**能，但建议通过兼容层接入；若直接替换成非 Anthropic 语义模型，效果会波动，需 PoC 验证后再生产。**

如果你愿意，我下一步可以按你指定的国产模型（如 DeepSeek/通义/GLM）给出一份**可直接复制的 `.env + router-config.json` 样例**（含 small/medium/large 推荐映射）。
