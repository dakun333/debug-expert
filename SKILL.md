---
name: debug-expert
description: 全局错误经验库——记录本项目（及该 Claude Code 实例）历史上踩过的每一个坑。出现任何错误、异常、奇怪行为时，必须先查本 skill，避免重复排查已知问题。本 skill 由 CLAUDE.md 强制每个 session 预加载，优先级最高。
user-invocable: true
allowed-tools: []
---

# /debug-expert — 全局错误经验库（最高优先级）

**规则**：处理任何任务时，如果遇到报错、异常、网络不通、进程行为异常、工具调用失败等问题，**必须先检索本 skill**，看是否有匹配的已知坑，不要在已知问题上重复排查。

---

## 错误清单

### 1. asyncio.wait_for 超时后子进程变成孤儿，堆积不清理

- **标签**：`subprocess` `timeout` `orphan` `claude`
- **现象**：`claude.exe -p` 调用超时后，`asyncio.wait_for` 只取消 await 不杀子进程，`claude.exe` 及其派生的 `node.exe` 继续后台运行。多次超时 → 孤儿进程越积越多。如果有人用 `taskkill /IM claude.exe /F` 清理 → 会把用户正在用的其它 Claude Code 会话一起干掉。
- **根因**：`asyncio.wait_for(proc.communicate(), timeout=N)` 超时抛出 `TimeoutError`，但 `proc` 对象仍存活。如果异常分支没有显式 `proc.kill()` 或 `taskkill /PID`，子进程不会被终止。
- **修复**：在 `TimeoutError` 和 `Exception` 分支都调用 `_kill_proc_tree(proc)`，用 `taskkill /PID <pid> /T /F` 只杀本次任务的进程树（`/T` 包含它派生的 `node.exe` 等）。
- **红线**：**绝不**用 `taskkill /IM claude.exe` 或 `taskkill /IM node.exe` 按进程名群杀——这会把用户其它 Claude 会话一同干掉。永远只按 PID。
- **验证**：语法编译通过；端到端集成测试中正常超时后不再残留进程。

### 2. gh CLI 不在 Bash PATH 中

- **标签**：`gh` `PATH` `windows` `github`
- **现象**：在 Git Bash 中执行 `gh` 命令报 `command not found`。
- **根因**：`gh.exe` 安装在 `C:\Program Files\GitHub CLI\`，这个路径不在 Git Bash 的 `PATH` 里。
- **修复（两种方式）**：
  - PowerShell：`$env:Path = "C:\Program Files\GitHub CLI;" + $env:Path` 后直接执行
  - Bash：用绝对路径 `/c/Program Files/GitHub CLI/gh.exe` 或先 `export PATH="/c/Program Files/GitHub CLI:$PATH"`
- **推荐**：GitHub 操作优先在 PowerShell 中执行。

### 3. HTTPS / SSH 直连 GitHub 推送超时

- **标签**：`github` `push` `timeout` `network`
- **现象**：`git push`（SSH 端口 22）或 `gh repo create --push`（HTTPS）报 `Connection timed out after 300042 milliseconds`。
- **根因**：本机网络环境下，github.com SSH 22 端口和某些 HTTPS 路由可能不稳定。
- **修复（按优先顺序尝试）**：
  1. 用 `gh auth git-credential` 做 git credential helper，通过 HTTPS 443 推送（`git remote set-url origin https://github.com/...` 然后 `git config credential.helper "!gh auth git-credential"`）
  2. 用 oauth2 token URL 临时推送：获取 token `gh auth token`，设 remote `https://oauth2:<token>@github.com/<owner>/<repo>.git`，推送后**立即恢复**干净的 URL
- **安全注意**：token URL 方式推送后务必 `git remote set-url` 恢复干净地址，避免 token 留在配置文件里。

### 4. asyncio subprocess 大 stdout 行被缓冲区截断

- **标签**：`subprocess` `buffer` `stream-json` `claude`
- **现象**：Claude `stream-json` 输出中，某些事件行（如包含大段文本的工具结果）可能被 `asyncio.create_subprocess_exec` 的默认缓冲区截断，导致 JSON 解析失败或数据不完整。
- **根因**：`create_subprocess_exec` 的 `limit` 参数默认 **64KB**（`_winapi.PIPE_BUF`），一行超过此值会被截断。
- **修复**：创建子进程时显式设置 `limit=32 * 1024 * 1024`（32 MB），确保大事件行不被截断。
- **示例**：`await asyncio.create_subprocess_exec(*cmd, stdin=..., stdout=..., stderr=..., limit=32 * 1024 * 1024)`

### 5. PowerShell 5.1 中 `2>&1` 导致 NativeCommandError 误报

- **标签**：`powershell` `stderr` `error-handling`
- **现象**：在 PowerShell 5.1 中运行 `ssh -T git@github.com 2>&1`，即使功能正常（GitHub 返回 "Hi xxx! You've successfully authenticated"），PowerShell 仍报告 exit 1 + `NativeCommandError`。
- **根因**：PowerShell 5.1 中，将原生命令的 stderr 用 `2>&1` 重定向到 stdout 时，每一行 stderr 都会被封装为 `ErrorRecord`，导致 `$?` 被设为 `$false`。`ssh -T` 的成功信息正是写在 stderr 里的。
- **修复**：
  - 不要使用 `2>&1` 重定向原生命令的 stderr（stderr 已被工具自动捕获）
  - 判断原生命令成败用 `$LASTEXITCODE` 而非 `$?`
  - 或者在 PowerShell 7+ / pwsh 中执行（该问题在 pwsh 中已修复）

### 6. Claude Code CLI `--model` 传入不存在的模型名

- **标签**：`claude` `model` `api-error`
- **现象**：`claude -p --model claude-haiku-4-5-20251001` 返回 `API Error: 400 Invalid model name`。
- **根因**：模型 ID 硬编码了旧版本号，该项目所用的 API endpoint 不识该模型名。
- **修复**：
  - 不要硬编码模型名，始终通过环境变量 `CLAUDE_MODEL` 配置
  - 留空 `CLAUDE_MODEL` 即使用 CLI 默认模型
  - 如需指定，用 `claude --model` 查询或从 API `/v1/models` 确认可用模型名
- **原则**：模型名属于配置，不属于代码，不要在任何 `.py` 文件中硬编码。

### 7. Python 路径硬编码导致跨环境不可用

- **标签**：`python` `path` `cross-platform`
- **现象**：后台启动时用 `"C:\ProgramData\anaconda3\python.exe"` 硬编码路径，换一台机器（用 conda/miniconda/Python.org 不同安装路径）就失效。
- **根因**：Windows 各 Python 发行版安装路径不一：Anaconda `C:\ProgramData\anaconda3\`，Miniconda `%USERPROFILE%\miniconda3\`，Python.org `%LOCALAPPDATA%\Programs\Python\`。
- **修复（按优先级）**：
  1. 调试时用 `python -c "import sys; print(sys.executable)"` 确认当前 Python 路径
  2. 脚本中先 `$py = (Get-Command python -ErrorAction SilentlyContinue).Source` 动态获取
  3. 在 `.bat` 启动脚本里用 `python` 命令（依赖 PATH）而非绝对路径

### 8. Git Bash shell 与 PowerShell 的工具选择

- **标签**：`tool` `bash` `powershell` `跨环境`
- **现象**：在 Git Bash 环境中 `gh` 找不到、`ssh` 不通；切到 PowerShell 就正常。
- **根因**：Windows 上有两套 shell 环境（Git Bash / PowerShell），PATH、网络行为、环境变量各有差异。
- **原则**：
  - `gh` 操作 → 优先 **PowerShell**（`$env:Path = "...GitHub CLI;" + $env:Path`）
  - Git 操作（commit/push）→ 可在任一环境，但推送选 HTTPS+gh credential helper
  - Python → **不要**用 Bash 跑 Python（utf-8 编码可能在管道中乱码），用 PowerShell 并设 `$env:PYTHONIOENCODING='utf-8'`
  - 文件搜索 / 内容读写 → 优先用 Glob / Grep / Read / Write 工具，不要用 shell

### 9. 飞书回调 body 加密导致 JSON 解析失败

- **标签**：`feishu` `encryption` `callback`
- **现象**：飞书事件回调 POST 过来的 body 直接 `json.loads` 解析失败，或解析出的结构里找不到预期的 `event.message` 字段。
- **根因**：飞书在「事件订阅」里如果配置了 Encrypt Key，推送的 body 是加密的（`{"encrypt":"..."}`），需要先 AES 解密才能拿到真实事件。
- **修复**：
  - 检查 `encrypt` 字段是否存在 → 用 `AESCipher(ENCRYPT_KEY).decrypt_str(encrypt_str)` 解密
  - 纯文本 body 直接 `json.loads`
  - 已在 `main.py` 的 `decrypt_request()` 中实现

### 10. 飞书 callback 端点必须快速返回 200

- **标签**：`feishu` `callback` `timeout` `async`
- **现象**：飞书重复推送同一事件，日志里看到同一消息被处理多次。
- **根因**：飞书要求事件回调 endpoint 在 **1-3 秒**内返回 HTTP 200，否则认为失败并重试。如果在 callback handler 里同步做 LLM 调用（耗时几十秒），飞书会不断重试。
- **修复**：收到消息后立即 `asyncio.create_task()` 异步处理，回调端点马上返回 `{}` + 200。
- **原则**：飞书回调 handler **绝不**做同步耗时操作。

---

## 使用方式

### 遇到错误时
1. 先用本 skill 的标签和现象匹配已知坑
2. 命中 → 直接用已记录的修复方案，不要重新排查
3. 新坑 → 解决后追加到本文件末尾（含标签/现象/根因/修复/验证）

### Claude Code 调用
`/debug-expert` — 列出全部已知错误；或 `/debug-expert <关键词>` 搜索特定错误。

---

## ⚡ 自动化收录规则（给 Claude 自己看的）

每完成一个任务或一组操作后，**主动回顾**是否遇到新坑，满足以下任一条件立即追加：

1. 任何报错/异常/失败经过排查才解决
2. 工具/命令的行为与预期不符，导致走了弯路
3. 环境/平台的特定行为（Windows/网络/Python 版本差异等）
4. 某个配置或参数值设置不当导致的错误

追加后**必须**：
- `C:\Users\EDY\debug-expert` → git add index → commit → push 远端
- 同步 `C:\Users\EDY\.claude\skills\debug-expert\SKILL.md`（安装副本）
- 更新 `C:\Users\EDY\.claude\CLAUDE.md` 的速查列表（如果是高频坑）

**不需要收录**：纯业务逻辑 bug、一次性笔误、已在 skill 中记录的坑。

**绝对不要等用户提醒，自己判断、自己收录。**

---

### 11. Docker 容器内 MinIO URL 浏览器不可达

- **标签**：`docker` `minio` `url` `nginx` `proxy`
- **现象**：后端返回的图片 URL 是 `http://localhost:9000/bucket/key`，浏览器从 `10.60.0.26:5173` 访问时，`localhost` 指向用户本机而非服务器，图片加载失败。
- **根因**：MinIO 在 Docker 容器内，后端用内部 endpoint 生成 URL（`localhost:9000`），浏览器无法访问 Docker 内部网络。
- **修复**：
  1. 后端 `storage.py` 返回**相对路径** `/bucket/key`
  2. 前端 nginx 添加 MinIO 代理 location：
     ```
     location /canvas-assets/ { proxy_pass http://minio:9000/canvas-assets/; }
     location /canvas-artifacts/ { proxy_pass http://minio:9000/canvas-artifacts/; }
     ```
  3. 原理：浏览器请求 `http://10.60.0.26:5173/canvas-assets/xxx` → nginx 透明转发到 MinIO 容器
- **原则**：Docker 服务间用 service name 通信，但**面向浏览器的 URL 必须走 nginx 代理**或完整外部 IP/域名。

### 12. Konva React 图片坐标飘出 Frame 不可见

- **标签**：`konva` `canvas` `coordinates` `frontend` `react`
- **现象**：上传图片后端 200 OK，MinIO URL 可访问，但图片在前端画布上不显示（「上传了 3 张图没一张显示」）。
- **根因**：图片 transform 的 `cx/cy` 硬编码为 `{cx:600, cy:450}`，对于 width=1920 的大图，`imgX = cx - width/2 = 600-960 = -360`，图片被推到 Frame 可视范围之外。
- **修复**：
  1. 图片 `cx` 设为 Frame 中心：`cx = frameWidth / 2`
  2. 图片自适应缩放：`scale = Math.min(maxW / imgW, maxH / imgH, 1)`
  3. Frame Group **必须设置 x/y 定位**（Frame 左上角），子元素坐标相对 Group 内部
- **原则**：Canvas 中**子元素坐标始终相对于父容器左上角**，不要硬编码绝对像素值，大图必须先计算缩放因子。

### 13. nginx 默认 body 大小限制导致大图上传 413

- **标签**：`nginx` `upload` `413` `client_max_body_size`
- **现象**：用户上传较大图片（>1MB）时浏览器报 413 Request Entity Too Large。
- **根因**：nginx 默认 `client_max_body_size 1m`，超过 1MB 的图片直接拒绝。
- **修复**：nginx.conf 添加 `client_max_body_size 50m;`（server 级别 + `/api/` location 级别都加）。
- **原则**：任何走 nginx 代理的文件上传路径，必须在上线前调整 body 大小限制。

### 14. YAML 缩进错误导致 docker-compose 服务解析失败

- **标签**：`docker-compose` `yaml` `validation`
- **现象**：`docker-compose config --services` 报错 `Additional property environment is not allowed`，服务定义被错误解析到 `volumes` 顶级键下。
- **根因**：用 `cat >> file << 'EOF'` 追加 YAML 内容时，行首缩进与已有内容不一致，YAML 解析器把新服务的键值对绑到了错误的父级下。
- **修复**：不要用 shell heredoc 追加 YAML，用 Python `yaml.dump()` 来修改：
  ```python
  import yaml
  with open("docker-compose.yml") as f:
      d = yaml.safe_load(f)
  d["services"]["new-service"] = {...}
  with open("docker-compose.yml", "w") as f:
      yaml.dump(d, f, default_flow_style=False, sort_keys=False)
  ```
- **原则**：YAML 对缩进极度敏感，任何结构修改都通过 `yaml.safe_load` + `yaml.dump` 闭环，不要手写或 shell 拼接。修改后立即 `docker-compose config` 验证。

### 15. React Konva `onRef` 回调中调用 `setState` 导致 React #185 死循环

- **标签**：`react-konva` `onRef` `React185` `setState`
- **现象**：浏览器报 `Minified React error #185`，页面白屏。
- **根因**：Konva `onRef` 在 render 阶段调用，`onRef` 中 `setImageRefs((prev) => ({...}))` 触发渲染期间 setState → 无限重渲染崩溃。
- **修复**：State → useRef：`const imageRefs = useRef({})`，`onRef` 中直接赋值 `imageRefs.current[id] = node`。
- **原则**：Konva `onRef`/`ref` 回调禁止 `setState`，必须用 `useRef`。

### 16. Konva `getAbsoluteTransform().getScale()` 不存在

- **标签**：`konva` `api` `getAbsoluteScale`
- **现象**：`TypeError: getAbsoluteTransform(...).getScale is not a function`。
- **修复**：`node.getAbsoluteScale().x / node.getAbsoluteScale().y`
- **原则**：Konva scale 用 `node.scaleX()/scaleY()`（相对）或 `node.getAbsoluteScale()`（绝对）。

### 17. Docker 构建缓存导致旧文件持续部署

- **标签**：`docker` `build-cache` `vite` `frontend`
- **现象**：源码更新后 `docker-compose up -d --build` 仍使用旧 bundle，新功能不生效。
- **根因**：Docker `COPY package.json .` + `RUN npm install` 层被缓存，后面 `COPY . .` 和 `RUN vite build` 即使源码变了也复用旧层。
- **修复**：
  1. `docker-compose build --no-cache frontend` 强制重建
  2. 或先删除旧镜像 `docker rmi -f docker-frontend`
  3. 绝对不用 `docker cp` / `docker run --mount` 绕过构建流程
- **原则**：前端更新必须走 `docker-compose build --no-cache` 或先删镜像，不允许手动拷贝文件进容器。

### 18. MCP 服务器接入：完整操作流程与常见坑

- **标签**：`mcp` `plugin` `playwright` `.mcp.json` `.claude.json`
- **版本**：Claude Code v2.1.195（2026-06）

#### 配置文件优先级与位置

Claude Code v2.1.x 的 MCP 配置存在**两个位置**，会合并加载：

| 文件 | 路径 | 用途 |
|------|------|------|
| `.mcp.json` | `<工作目录>/.mcp.json`（如 `D:\.mcp.json`） | 项目级声明，**需用户批准** |
| `.claude.json` | `C:\Users\<用户名>\.claude.json` → `projects["<路径>"].mcpServers` | CLI `mcp add` 写入的实际生效位置 |

**关键坑**：`.mcp.json` 中的服务器必须经过用户批准才会连接。如果之前被拒绝过，会进入 `disabledMcpjsonServers` 列表，即使 `.mcp.json` 内容正确也不会生效。

#### 接入新 MCP 的正确流程

1. **用 CLI 添加**（推荐，一步到位）：
   ```
   claude mcp add <名称> -- <命令> [args...]
   ```
   示例：`claude mcp add playwright -- npx @playwright/mcp@latest`
   这会把配置写入 `.claude.json` 的 `projects["当前路径"].mcpServers`，**立即生效**。

2. **或手动编辑 `.mcp.json`**（需要额外批准步骤）：
   - 编辑 `<工作目录>/.mcp.json`
   - 重启 Claude Code → 会提示「New MCP server detected, approve?」
   - 如果看不到提示 → 可能之前被拒绝了，运行 `claude mcp reset-project-choices`

3. **从插件市场安装的 MCP**：
   - 插件只把 `.mcp.json` 写入 `~/.claude/plugins/marketplaces/.../` 插件目录
   - 不会自动合并到工作目录的 `.mcp.json` 或 `.claude.json`
   - **必须**手动执行步骤 1 或 2

#### 诊断命令

```
claude mcp list                        # 列出所有已连接的 MCP 服务器
claude mcp get <名称>                   # 查看某个服务器的详细状态
claude mcp reset-project-choices       # 重置项目的 .mcp.json 批准/拒绝状态
```

#### Playwright MCP 额外注意事项

- MCP 服务器（`npx @playwright/mcp@latest`）和 Playwright 浏览器是**分开的**
- 浏览器需要手动安装：`npx playwright install chromium`
- 浏览器安装可能因网络问题失败（`cdn.playwright.dev` TLS 连接被重置 → 多试几次）
- 安装后浏览器放在 `%LOCALAPPDATA%\ms-playwright\`

#### 验证 MCP 是否可用

在会话中调用 `ListMcpResourcesTool` 或直接尝试使用该 MCP 的工具。注意：**MCP 在 session 启动时加载**，修复配置后必须重启 Claude Code 才会生效。

### 19. 钉钉文档：keyboard.type() 无法创建 Markdown 表格，必须用 Ctrl+V 粘贴

- **标签**：`dingtalk` `钉钉` `markdown` `表格` `playwright`
- **现象**：用 Playwright `keyboard.type()` 逐字符输入 MD 内容到钉钉文档编辑器，`|...|` 表格分隔行被当作文本，所有后续内容挤进一个单元格。多行内容容易丢失。
- **根因**：
  1. 钉钉编辑器的 Markdown 表格解析器需要**整体内容**才能识别表格结构，`keyboard.type()` 逐字符输入不触发表格解析
  2. `keyboard.type()` 中的 `\n` 不是真正的 Enter 按键事件，编辑器不识别为换行
  3. 钉钉编辑器有约 40 行的实时输入缓冲区，超过会丢弃前面内容
  4. 钉钉编辑器使用虚拟滚动，Playwright 的 `locator()` 只能查到可见 DOM 元素（内容没丢只是不在视口）
- **修复**：
  1. **用 `Ctrl+V` 粘贴 MD 纯文本**（非 HTML！），钉钉编辑器会自动识别并转换 Markdown + 表格
  2. 流程：PowerShell 复制 MD 到剪贴板 → MCP Playwright 打开文档 → 编辑模式 → 全选清空 → Ctrl+V → 等 8 秒解析
  3. 验证时先 `Ctrl+Home` 回到顶部再检查标题
  4. 单次粘贴上限约 4000-5000 字符，超长文档需要分段
- **禁止操作**：
  - ❌ 用 `keyboard.type(md, delay=0)` 输入含表格的 MD
  - ❌ 把 `\n` 嵌入 `keyboard.type()` 字符串期望换行
  - ❌ 用 HTML 格式剪贴板（CF_HTML）粘贴
- **参考**：`D:\project\2026\dingtalk_md_sync_方法总结.md`、`C:\Users\EDY\.claude\projects\D--\memory\dingtalk-md-sync.md`

### 20. 🚫 禁止为解决一个问题删除/牺牲已有功能

- **标签**：`原则` `功能回退` `禁止` `最高优先级`
- **现象**：开发中遇到某个参数（如 Ollama 的 `options.num_predict`）导致空响应，直接把整个 options 功能删掉。
- **根因**：遇到问题时，条件反射式地"去掉导致问题的东西"，而不是找到既能保留功能又不触发问题的方案。
- **修复原则**：
  1. 先查文档、测试不同参数值，找到问题的精确根因
  2. 保留功能的完整性，只修改触发问题的具体参数值
  3. 如果不能直接解决，找替代方案（如 Ollama 用 `num_predict=512` 而非 256 或 0）
- **验证**：改动后确认所有原有功能仍可用，不是"功能少了但问题没了"。
- **红线**：任何改动不得以牺牲已有功能为代价。想不出保留功能的方案 → 停下、查文档、问用户。

### 20. ArXiv API HTTP → HTTPS 301 重定向

- **标签**：`arxiv` `api` `http` `301`
- **现象**：用 `http://export.arxiv.org/api/query` 请求返回 301 Moved Permanently，feedparser 解析为空。
- **根因**：ArXiv 已将所有 API 流量强制迁移到 HTTPS。
- **修复**：所有 ArXiv API 调用使用 `https://export.arxiv.org/api/query`。

### 21. Claude CLI 非交互模式子进程调用的坑

- **标签**：`claude` `subprocess` `non-interactive` `DEVNULL`
- **现象**：
  1. Claude CLI `--no-interactive-stdin` 标志在 v2.1.201 中**不存在**，传入会报 `error: unknown option`
  2. 不传 stdin 时 CLI 会等待 3 秒才继续（`Warning: no stdin data received in 3s`），但不影响输出
  3. 定时任务中 Claude CLI 使用 WebSearch/WebFetch 需要用户交互审批 → 阻塞
- **修复**：
  1. 使用 `stdin=subprocess.DEVNULL` 重定向 stdin（不是 `--no-interactive-stdin` 标志）
  2. 加 `--dangerously-skip-permissions` 跳过所有权限检查（仅限可信的定时脚本）
  3. stderr 中的 `Warning:` 不视为错误，正常处理 stdout 输出
- **示例**：
  ```python
  proc = await subprocess.create_subprocess_exec(
      claude_path, "-p", prompt, "--dangerously-skip-permissions",
      stdin=subprocess.DEVNULL,
      stdout=subprocess.PIPE, stderr=subprocess.PIPE,
      limit=32 * 1024 * 1024,
  )
  ```

### 22. 飞书文本消息 4000 字符限制

- **标签**：`feishu` `message` `limit` `split`
- **现象**：超长文本通过飞书 `im/v1/messages` 发送可能被截断或失败。
- **修复**：超过 3800 字符时分段发送，在 `\n` 处自然断开，段间间隔 1 秒。

### 23. LLM `max_tokens` 不足导致批量摘要 JSON 被截断 → digest 变成英文原文

- **标签**：`llm` `max_tokens` `truncation` `json` `日报`
- **现象**：AI 日报中，前 10 篇论文有规范的中文精炼摘要（📝做什么/💡创新点/📊效果/🔓开源），但后 10 篇的 digest 只有 `📝 ` 后面跟了截断的原始英文摘要前 100 字符，缺少结构化信息。同时日志中可能有 `摘要 JSON 解析失败` 的 warning。
- **根因**：`summarize_papers()` 每批 10 篇论文，`max_tokens=4096`。10 篇中文摘要（每篇约 120 字 + JSON 结构开销）输出量接近或超过 4096 tokens → LLM 输出被截断（`finish_reason=length`）→ JSON 数组不完整（缺少 `]` 或中间截断）→ 正则/JSON 解析失败 → 走了 fallback 逻辑，直接用 `p.get('summary', '暂无摘要')[:100]` 即英文原文前 100 字作为 digest。
- **为什么第一批 10 篇通常没问题**：不同论文的摘要长度有波动，第一批恰好没超过 4096 tokens，第二批加上累计的随机性可能超出。这是间歇性 bug，不是每次必现。
- **修复（3 层防护）**：
  1. **增大 `max_tokens`**：从 4096 → 16384（论文摘要），从 2048 → 8192（新闻摘要），确保批量输出不被截断
  2. **添加 `finish_reason` 检测**：当 `finish_reason == "length"` 时输出 warning，便于监控
  3. **添加逐条恢复 fallback**：当完整 JSON 数组解析失败时，用正则逐个匹配 `{"idx": N, "digest": "..."}` 对象单独提取，最大限度恢复数据
- **涉及文件**：`C:\Users\EDY\feishu-bot\ai_daily_report.py` — `summarize_papers()` 和 `summarize_news()` 函数
- **教训**：批处理调用 LLM 时，`max_tokens` 必须根据批量大小乘以单条输出预估来计算，不能只按「感觉够用」来设。10 篇 × 150 字中文 × 3 tokens/字 ≈ 4500 tokens，加上 JSON 格式开销和 prompt 说明，至少需要 6000-8000 tokens 才安全。

### 24. deploy.sh 在远程服务器失败：`docker compose`（无横杠）命令不存在 + 本地无 rsync

- **标签**：`deploy` `docker-compose` `rsync` `windows` `远程部署`
- **项目**：`D:\project\2026\hungry_arit\ollama_vlm_benchmark\deploy.sh` → 远程 `root@10.60.0.26:/opt/ollama_vlm_benchmark`
- **现象**：直接跑 `deploy.sh` 部署失败，两个独立问题：
  1. 本地 Git Bash 报 `rsync: command not found` —— Windows Git Bash 默认不带 rsync
  2. 远程 `docker compose version` 报 `docker: unknown command: docker compose` —— 远程 docker 老版本不认 v2 插件语法
- **根因**：
  1. `deploy.sh` 用 `rsync` 同步代码，但 Windows Git Bash 环境无 rsync（参见 #8 两套 shell 差异）
  2. `deploy.sh` 写的是 `docker compose`（v2 插件，无横杠），远程服务器只装了 `docker-compose`（v1 风格，带横杠）。注意：远程 `docker-compose` 实际版本可能是 v2.32.0（新版本号但旧命令名），**命令名必须带横杠**
- **修复**：
  1. **不用 rsync**，改用 `tar | ssh` 管道传文件（Git Bash 自带 tar）：
     ```bash
     cd 项目根目录
     tar --exclude='node_modules' --exclude='dist' -czf - -C frontend . \
       | ssh root@10.60.0.26 "mkdir -p /opt/xxx/frontend && cd /opt/xxx/frontend && tar -xzf -"
     ```
  2. **远程用 `docker-compose`（带横杠）**，不用 `docker compose`：
     ```bash
     ssh root@10.60.0.26 "cd /opt/xxx && docker-compose build --no-cache frontend && docker-compose up -d frontend"
     ```
- **只改前端时别用完整 deploy.sh**：`deploy.sh` 会 `docker compose build --no-cache`（无 `--no-cache` 只针对某服务时会重建全部）+ 重启所有服务，导致 backend 重新加载 vLLM 24GB 权重（几十秒~两分钟）。**只改前端时，只重建 frontend 服务**，backend/ollama 保持不动。
- **原则**：
  - 部署前先 `ssh` 探测远程：`docker-compose version`（带横杠）、`docker compose version`（无横杠）哪个能用
  - Windows 本地传文件优先 `tar | ssh`，不依赖 rsync
  - 增量部署：改哪个服务只重建哪个，避免无谓的 vLLM 重载
- **验证**：远程 `docker exec frontend容器 ls /usr/share/nginx/html/assets/` 看到 bundle hash 与本地 `npm run build` 产出的 hash 一致，`curl http://localhost/` 返回 200 且引用新 bundle。

### 25. 只重建 frontend 服务时不影响 backend（vLLM 不重载）

- **标签**：`deploy` `docker-compose` `vllm` `增量部署`
- **现象**：改前端 UI 后部署，担心 `docker-compose up -d` 会让 backend 容器重启 → 本地 vLLM 引擎重新加载 Qwen3.6-35B-A3B-AWQ（22GB 显存权重，加载耗时 30s~2min），期间识别接口不可用。
- **根因**：`docker-compose up -d <服务名>` 只会重建/重启**指定服务**及其依赖。frontend 不依赖 backend（docker-compose.yml 里 frontend `depends_on: backend`，但 backend 不依赖 frontend），所以单独 `up -d frontend` 不会动 backend。
- **验证**：部署前后 `docker ps` 看 backend 容器的 `Status` 的 `Up X days` 不变（没重启），`docker logs backend --tail 5` 无 `[vLLM] 开始加载` 日志。
- **原则**：docker-compose 增量部署时，`up -d <服务名>` 是安全的，只动该服务。但 `build --no-cache` 不带服务名会重建全部镜像（慢），**务必带服务名** `docker-compose build --no-cache frontend`。

### 27. nginx 不给 index.html 设 no-cache，浏览器缓存旧版导致部署"不生效"

- **标签**：`nginx` `cache` `index.html` `前端部署` `浏览器缓存`
- **现象**：远程容器里文件是最新的（`docker exec` 查 JS bundle hash 正确），`curl` 返回的 index.html 引用的也是新 bundle。但用户浏览器里**始终是旧版**——功能不生效、字体没变小。用户清缓存、开无痕窗口都不行（因为 nginx 没设 no-cache，浏览器默认缓存 index.html）。
- **根因**：nginx 默认不给 `index.html` 设 `Cache-Control` 头。虽然 Vite 给 assets 文件名带 hash（`index-Abc123.js`），但 `index.html` 本身没 hash——浏览器缓存了旧的 `index.html`，它引用的旧 bundle hash 已被 `rm -rf assets/*` 删除，浏览器加载的还是旧代码或 404 后 fallback。
- **修复**：nginx 配置加 `location = /index.html { add_header Cache-Control "no-cache, no-store, must-revalidate"; }`。assets 可保持长缓存（hash 变了自动失效）。
- **教训**：前端部署后只验证 `curl` 返回 200 +正确 hash 是**不够的**——还要确保浏览器不会缓存 `index.html`。这是部署验证的必要步骤，不是可选步骤。

### 28. contenteditable chip 的 ⌄ 按钮只在创建时添加，状态转换后丢失（状态转换遗漏 bug）

- **标签**：`contenteditable` `chip` `状态转换` `DOM 重建` `前端`
- **项目**：`D:\project\2026\hungry_arit\ollama_vlm_benchmark\frontend\src\App.tsx`
- **现象**：contenteditable 编辑器里的词条 chip 应该有 ⌄ 按钮点开下拉列表。但所有 chip 都**没有 ⌄ 按钮**，截图直接暴露了这个问题。
- **根因**：⌄ 按钮只在 chip **首次创建**时添加（`if (!el)` 分支），但 chip 创建时 marker 处于 `busy`（识别中）状态，`if (!m.busy && !m.error)` 为 false，跳过了添加 ⌄。等识别完成 marker 变成 ready，chip 已存在走 `else` 分支只更新文字内容，**永远不补 ⌄ 按钮**。
- **这是一个"状态转换遗漏"bug**：只考虑了创建时的静态状态，没有考虑 `busy → ready` 的动态转换。创建时 busy → 没 ⌄；转换后 ready → 也没人补 ⌄。
- **修复**：把 ⌄ 按钮的添加从"创建时一次性"改为"每次更新都检查"：
  ```js
  // 每次 renderEditorChips 都检查
  const hasArrow = el.querySelector('.chip-arrow')
  if (!m.busy && !m.error && !hasArrow) {
    // 补上 ⌄ 按钮
  }
  if ((m.busy || m.error) && hasArrow) {
    hasArrow.remove()  // busy/error 时移除
  }
  ```
- **教训**：
  1. 动态状态（busy→ready、loading→done）的 UI 元素，**不能只在创建时一次性决定渲染什么**，必须每次更新都检查"当前状态应该有什么、缺什么就补、多了就删"
  2. 用户说"没有下拉"时，应该**第一时间看实际渲染的 DOM**（截图/远程检查），而不是猜代码逻辑。我在这个问题上猜了 3 轮（先猜时序、再猜缓存、最后才看截图发现 ⌄ 根本不存在）

### 29. ⌄ 按钮 click + setTimeout mousedown 时序冲突，下拉"出现就消失"

- **标签**：`contenteditable` `事件时序` `mousedown` `click` `下拉列表`
- **现象**：点 ⌄ 按钮展开下拉列表，下拉"出现了一瞬间又消失"。第三个 chip 尤其明显。
- **根因**：⌄ 按钮用 `click` 事件打开下拉，同时 `setTimeout(() => { document.addEventListener('mousedown', onDown) }, 0)` 注册外部关闭监听器。但**点击 ⌄ 按钮的 mousedown 事件先于 click 触发**，冒泡到 document 时 `setTimeout` 里的监听器可能已注册（或时序接近），判定 `dd.contains(target)` 为 false（⌄ 按钮不在下拉容器里），**立即关闭了刚打开的下拉**。
- **修复**：
  1. ⌄ 按钮加 `mousedown` 事件 `e.stopPropagation()`，在 mousedown 阶段就拦住冒泡
  2. `setTimeout` → `requestAnimationFrame`，更可靠的延迟
  3. 外部关闭判断排除 `.chip-arrow`：`!(ev.target).closest('.chip-arrow')`
- **教训**：`click` + `setTimeout(mousedown)` 的组合有时序竞争。如果需要"点按钮打开浮层 + 点外部关闭"，按钮本身必须在 `mousedown` 阶段 `stopPropagation`，否则打开和关闭会打架。

### 30. 改造交互方案时丢旧功能（contenteditable 改造丢了下拉列表）

- **标签**：`改造` `功能丢失` `contenteditable` `红线`
- **现象**：把 textarea + 标签区改造成 contenteditable 富文本编辑器后，词条的**下拉列表功能整个丢了**（切换/编辑/添加/删除词条）。chip 变成了纯文本，没法操作词条。
- **根因**：改造时只关注新功能（contenteditable 整体删除），没列旧功能清单逐个确认新方案保留。EditableSelect 组件的代码虽然还在，但渲染位置从"独立标签区"移到了 contenteditable 内部，而 contenteditable 内部不能直接渲染 React 组件，导致功能丢失。
- **教训**：
  1. **改造前先列旧功能清单**，逐个确认新方案如何保留
  2. 改造后**逐个验证旧功能**，而不是只测新功能
  3. 这违反了 debug-expert 红线 #20（禁止为解决问题牺牲已有功能）的变体——不是主动牺牲，而是改造时遗漏

### 31. 部署后只验证 HTTP 200，没验证核心交互功能

- **标签**`部署验证` `功能验证` `前端`
- **现象**：多次部署后只 `curl` 验证 HTTP 200 + bundle hash 正确，就报告"部署完成"。但用户打开浏览器发现功能不生效。
- **根因**：部署验证只检查了"文件到位"，没检查"功能正常"。HTTP 200 只说明 nginx 在服务文件，不说明 JS 代码逻辑正确、DOM 渲染正确。
- **修复**：部署后验证清单应包括：
  1. ✅ HTTP 200 + bundle hash（文件到位）
  2. ✅ index.html 有 no-cache 头（浏览器不缓存旧版）
  3. ✅ 核心交互功能可用（如果有条件用 Playwright/curl 验证 DOM 结构）
- **教训**：部署验证 ≠ 文件验证。"部署完成"的判定标准必须是"功能可用"，不是"文件到位"。

### 26. docker cp 覆盖 nginx html 不删旧 assets，残留旧 bundle

- **标签**：`deploy` `docker-cp` `nginx` `vite` `前端增量`
- **项目**：`D:\project\2026\hungry_arit\ollama_vlm_benchmark\frontend` → 远程 `root@10.60.0.26` 容器 `ollama_vlm_benchmark-frontend-1`
- **现象**：纯前端 UI 改动，本地 `npm run build` 后用 `tar|ssh` 传 dist 到远程，再 `docker cp /tmp/fe_new/. <容器>:/usr/share/nginx/html/` + `nginx -s reload`。页面 200 OK、index.html 引用新 bundle，但容器 `assets/` 里**同时存在新旧两个 bundle**（如 `index-0DUtWkTw.js` 新 + `index-DL8nbbnM.js` 旧）。
- **根因**：`docker cp` 是**覆盖/新增**语义，不删除目标目录里源目录没有的文件。Vite 每次 build 生成 content-hash 文件名（`index-<hash>.js`），新 build 的 hash 与旧的不同 → 旧 bundle 永远不会被 cp 删除，逐次堆积。index.html 虽已指向新 hash，但旧文件残留占用空间、且易误导排查（以为还在用旧版）。
- **修复**：cp 后手动删旧 bundle，或先清空 assets 再 cp：
  ```bash
  # 方式 A：删旧 hash 文件（保留 index.html 已引用的）
  docker exec <容器> sh -c 'rm -f /usr/share/nginx/html/assets/index-*.js /usr/share/nginx/html/assets/index-*.css'
  docker cp /tmp/fe_new/. <容器>:/usr/share/nginx/html/
  # 方式 B：先清空整个 html 再 cp（更彻底）
  docker exec <容器> sh -c 'rm -rf /usr/share/nginx/html/*'
  docker cp /tmp/fe_new/. <容器>:/usr/share/nginx/html/
  docker exec <容器> nginx -s reload
  ```
- **验证**：`docker exec <容器> ls /usr/share/nginx/html/assets/` 只剩新 hash；`curl http://localhost/ | grep -o 'index-[A-Za-z0-9]*.js'` 与本地 `dist/assets/` 文件名一致。
- **原则**：用 `docker cp` 增量更新 hash 命名的静态资源时，**必须先清理旧 assets**，否则旧 bundle 永久残留。这条与 #17（docker build 缓存）互补：#17 讲 build 层缓存，本条讲 cp 不删除旧文件。

### 28. Windows 环境下 Bash 的 `/tmp` 路径可能被 Python 解释为 `\\tmp`

- **标签**：`windows` `bash` `tmp` `python` `路径`
- **现象**：通过 Bash 工具执行 `curl -o /tmp/file` 后，后续 Windows Python 读取 `Path('/tmp/file')` 报 `FileNotFoundError`，实际 Python 将 `/tmp/file` 解析成了 `\\tmp\\file`。
- **根因**：当前 Bash 调用链实际使用 Windows Python/文件系统语义，POSIX `/tmp` 不一定对应 Bash 的临时目录。
- **修复**：跨工具传递临时文件时使用 Windows 可访问的绝对路径，或避免落盘，直接通过管道传给 Python；验证路径时先检查 `python -c "import tempfile; print(tempfile.gettempdir())"`。
- **验证**：远程部署和 API 验证改用管道/HTTP 响应，不再依赖 `/tmp` 文件读取。

### 29. Docker backend 的公网 VLM 出站网络可能与本地电脑不同

- **标签**：`docker` `httpx` `ConnectError` `remote-vlm` `network`
- **现象**：本地电脑请求 `http://212.64.83.107:8686/v1/models` 成功，但 `10.60.0.26` 上的 backend 容器请求同一地址失败，日志出现 `httpx.ConnectError: All connection attempts failed`，前端切换远程模型后识别接口返回 500。
- **根因**：远程 VLM 的网络可达性是分环境的；部署服务器到目标公网 IP/端口可能没有出站路由、防火墙或安全组放行。不是模型名、图片格式或前端下拉框问题。
- **修复**：必须在部署服务器宿主机和 backend 容器内分别测试目标地址；若不可达，放行出站 TCP 8686 或配置路由。业务层应将连接异常转换为明确的 502。
- **验证**：本次 `10.60.0.26` backend 日志确认异常发生在 `RemoteVLMClient._chat_completion()` HTTP 连接阶段；服务器请求 `http://212.64.83.107:8686/v1/models` 超时，而本地请求成功。

### 30. 远程模型 ready 不能仅由静态配置决定

- **标签**：`remote-vlm` `health` `ready` `model-list`
- **现象**：模型列表中远程模型显示 ready，但实际点击请求因远程服务不可达返回 500。
- **根因**：模型列表把远程模型存在配置中直接当成已就绪，没有使用 `/v1/models` 健康探测结果。
- **修复**：ready 应来自远程健康探测；健康失败时显示不可用，warmup 返回 503，业务调用把底层连接异常转换为明确的 502。
- **验证**：本次 `/api/health` 返回 `remote_vlm=disconnected`，点击请求日志为 `httpx.ConnectError`。

### 31. vLLM 重启后的首次请求包含 lazy JIT 编译延迟，不能当稳定性能

- **标签**：`vllm` `JIT` `Triton` `冷启动` `性能`
- **现象**：增加 API 模型或修改 backend 后重启服务，用户感觉本地 Qwen3.6 速度明显变慢；服务日志出现 Triton kernel JIT compilation during inference。首次请求可能明显慢于后续请求。
- **根因**：backend 重启会重新加载 24GB 权重、torch.compile、CUDA graph，并且部分视觉/MoE/采样 kernel 按首次输入形状延迟编译。部署后的前几次请求包含模型冷启动和 lazy JIT 成本。
- **修复**：部署后等待本地 vLLM `ready=true`，再执行与真实图片/输入形状一致的预热请求；性能对比必须区分冷启动、首次 JIT 和稳定态，不要为解决冷启动删除已有 vLLM 功能。
- **验证**：本次日志记录 `init engine ... took 101.20 s`，随后出现 `_bilinear_pos_embed_kernel`、`fused_moe_kernel`、`rotary_kernel` 等首次推理 JIT；稳定单请求复测 `server_vlm=845.9ms`。

### 32. vLLM offline LLM.chat 的串行锁造成并发请求排队

- **标签**：`vllm` `LLM.chat` `threading.Lock` `并发` `排队`
- **现象**：单请求本地 VLM 约 846ms，但 10 并发时平均约 5738ms、P95 约 9150ms，用户会感知点击结果变慢。
- **根因**：为避免历史 vLLM offline `LLM.chat` 并发死锁，代码使用 `threading.Lock` 包住 `self._llm.chat()`；多个点击请求虽然并发进入 FastAPI，但实际推理串行排队。
- **修复**：保留锁直到有经过验证的 vLLM batch/AsyncLLMEngine 替代方案；不要直接删除锁。优化应单独设计并发调度和批处理，并做稳定性回归。
- **验证**：本地模型路由仍是 `qwen3.6:35b -> local_vllm -> QuantTrio/Qwen3.6-35B-A3B-AWQ`，没有切到 Ollama 或远程 API；单请求 845.9ms，10 并发整体约 10.7s。

### 33. React 异步回调用闭包捕获的旧序号，导致标记点序号与 UI 显示错位

- **标签**：`react` `闭包` `时序` `marker` `序号` `多图`
- **项目**：`D:\project\2026\hungry_arit_remote_tagging_service\local_app\frontend\src\MultiImageWorkspace.tsx`
- **现象**：多图场景快速连续添加标记点后，某标记点（如图片2的5号）识别结果与点击位置不对应；之前无论多少张图序号都正常。
- **根因**：`finishPointer()` 里 `setImages(renumberImages(...))` 是异步更新 state，随后 `await requestMarkerRecognition(image, marker, ...)` 用的是**闭包捕获的旧 marker**，其 `marker.index` 是添加前算的旧值。`renumberImages` 在 state 更新时重新全局编号；若中间有 marker 增删/图片移动，闭包旧 index 与新 UI 序号不一致。A 收到的 `marker_index` 是旧值，导致识别与位置错位。
- **加重因素**：基线有 `image.taggingStatus !== 'ready'` 守卫（等 A asset ready 才允许打标，天然序列化）；本次改为前端开关 `taggingEnabled` 后移除了 ready 等待，快速连点更容易触发。
- **修复**：在 `requestMarkerRecognition` 函数内**从最新 state 读取该 marker 的最新 index**（`images.flatMap(...).find(id)`），而不是用闭包旧 `marker.index`，再传给 A 的 `marker_index`。
- **验证**：快速连续添加多个标记点，A 返回的 marker_index 与 UI 显示序号一致。
- **教训**：异步回调（setState + await）中，凡是要传给下游/后端的数据，必须从最新 state 读取，不能用闭包捕获的旧对象字段。

### 34. 改动一个功能时，除非明确相关功能需要修改，否则禁止改动其他已确定功能

- **标签**：`原则` `功能边界` `最小改动` `回归`
- **现象**：为「直连 A 打标」改造时，移除了既有功能中的 `taggingStatus !== 'ready'` 守卫（改成前端开关），导致标记点序号时序 bug 被触发；该守卫属于「打标就绪等待」这一既有确定功能，本不需要为本次任务修改。
- **根因**：完成任务时条件反射式地修改了「看起来相关」的既有逻辑，没有先判断该逻辑是否属于本次需求范围。序号/就绪等待是已确定功能，改动它超出了任务边界。
- **修复原则**：
  1. 改功能前**列出现有功能清单**，明确本次要改哪些、哪些不动。
  2. 除非本次需求明确要求修改某既有功能，否则**禁止改动**它。
  3. 若觉得既有设计不合理，**先提出来和用户讨论**，不擅自改。
  4. 改动后**回归验证所有既有功能**，不只测新功能。
- **验证**：本次序号 bug 修复后，多图序号、打标、详情全部回归正常。
- **红线**：任何改动不得以牺牲既有功能为代价；想保留功能又想改 → 先讨论再动手。

### 35. FastAPI TestClient 多个会话复用模块级 asyncio.Queue/Event → "bound to a different event loop"

- **标签**：`fastapi` `testclient` `asyncio` `event-loop` `queue` `pytest`
- **现象**：在 Server A（FastAPI + pytest）里给模块级单例增加 asyncio 后台 worker（asyncio.Queue + worker task + asyncio.Event 监控循环）。多个测试函数各开 `with TestClient(app)` 会话，第二个会话起报 `RuntimeError: <Queue at 0x..> is bound to a different event loop` / `<asyncio.locks.Event object ...> is bound to a different event loop`，后台 task 报 `Task exception was never retrieved`。
- **根因**：asyncio.Queue / asyncio.Event / asyncio.Lock 在 Python 3.10+ 是"首次在某个事件循环中被 await 时绑定"；TestClient 每个会话都跑独立的 portal 事件循环。模块级单例的 Queue/Event 一旦被第一个会话绑定，第二个会话复用时跨 loop 崩溃。
- **修复**：单例的 `start()` 必须**每次重建** Queue/Event（并取消旧 task、关闭旧连接），再绑定当前运行循环：
  ```python
  def start(self):
      old = self._worker_task
      self._worker_task = None
      if old and not old.done():
          old.cancel()
      # 关闭旧 sqlite/redis 连接
      self._queue = asyncio.Queue(maxsize=self.max_queue)   # 重建！
      self._stop = asyncio.Event()                          # 重建！
      self._worker_task = asyncio.create_task(self._run_worker())
  ```
- **验证**：整库 23 个测试（含多个 TestClient 会话）全部通过，无 bound-to-loop 报错。
- **教训**：模块级单例承载 asyncio 原语 + 多 TestClient/pytest 场景，生命周期必须支持跨循环重建；不要假设 Queue/Event 可跨事件循环复用。

### 36. FastAPI `request.form()` 返回 starlette 的 UploadFile，不是 fastapi.UploadFile

- **标签**：`fastapi` `uploadfile` `request.form` `isinstance` `multipart`
- **现象**：在 FastAPI 端点里 `form = await request.form()` 后遍历 `form.keys()`，用 `isinstance(value, UploadFile)`（从 `fastapi` import）判断文件字段，结果**永远为 False**，multipart 里的图片文件全部被当成普通字段漏掉 → 后续报「缺少文件」。
- **根因**：`fastapi.UploadFile` 是 `starlette.datastructures.UploadFile` 的**子类**（`issubclass(FU, SU)=True`），但 `request.form()` 返回的是 **starlette** 的实例，`isinstance(starlette实例, fastapi.UploadFile)` 为 False（反向不成立）。这是继承方向问题：用子类去 isinstance 基类实例永远不通过。
- **修复**：不要依赖 `isinstance(value, fastapi.UploadFile)`，用鸭子类型判断（`hasattr(value, "filename") and hasattr(value, "read")`）或对 `starlette.datastructures.UploadFile` 做 isinstance。
- **验证**：改成鸭子类型后，multipart 中 `payload` JSON + `marked_1` 图片都能被正确识别；Server A 的 `/api/v1/multi/workflow` 端点测试通过。
- **教训**：`request.form()` 返回的 UploadFile 用 `from fastapi import UploadFile` 做 isinstance 是常见误判；文件字段识别用鸭子类型最稳。

### 37. pnpm 11 `ERR_PNPM_IGNORED_BUILDS`：`pnpm dev` 启动失败，且自动注入 allowBuilds 污染 pnpm-workspace.yaml

- **标签**：`pnpm` `ignored-builds` `vite` `git污染` `pnpm-workspace.yaml`
- **项目**：`D:\project\2026\gitlab\arti`（Vite + React 19，TuCool）
- **现象**：
  1. `pnpm install` 正常完成后报 `[ERR_PNPM_IGNORED_BUILDS] Ignored build scripts: @parcel/watcher, @sentry/cli, esbuild, unrs-resolver`
  2. 直接 `pnpm dev --port 3012` 启动失败：pnpm 在运行前做 deps status check，因 ignored builds 再次调用 `pnpm install` 返回 exit 1，整个命令失败
  3. 更隐蔽的是：pnpm 11 会自动向 `pnpm-workspace.yaml` **注入**一个 `allowBuilds:` 块，内容是占位符 `set this to true or false`，导致 `git status` 出现该文件被修改——污染工作区，若顺手 commit 就会把垃圾配置带进 gitlab
- **根因**：pnpm 11 默认拒绝未批准依赖的 postinstall 脚本（安全策略），但会提示并自动写入占位配置；`pnpm dev` 前的 `verify-deps-before-run` 检查把 "ignored builds 状态" 视为依赖未就绪而失败。
- **修复（不污染 git 的方案）**：绕过 pnpm 直接运行 vite：
  ```
  node node_modules/vite/bin/vite.js --port 3012 --open false
  ```
  esbuild 二进制在 `.pnpm/@esbuild+win32-x64@0.25.12/node_modules/@esbuild/win32-x64/esbuild.exe`（optionalDeps），即使 postinstall 被忽略也能被 esbuild 主包 fallback 找到，vite 正常工作。
  若要恢复 `pnpm dev`：先 `pnpm approve-builds` 批准脚本（或手动把 `pnpm-workspace.yaml` 的 `allowBuilds` 改成 `true/false`）。
  补充（2026-09-11 验证）：`pnpm exec eslint` / `pnpm exec <任何命令>` 同样会在执行前跑 deps status check 而失败，绕过方式相同——直接 `node node_modules/<pkg>/bin/<cli>.js <args>`（如 `node node_modules/eslint/bin/eslint.js <file>`）。
  补充 2（2026-09-11 aigc_design_canvas 实证）：**`onlyBuiltDependencies` 即使已列全所有包也无效**——pnpm 11.11 只认新的 `allowBuilds` 字段；husky pre-commit（`pnpm exec lint-staged`）因此必然失败、`git commit` 被钩子拒绝；`npm_config_verify_deps_before_run=false` 环境变量也无效。唯一修复：`pnpm-workspace.yaml` 添加 `allowBuilds: { '<pkg>': true, ... }`（每个报错的包设 true）。修复后 `pnpm install` 会真正执行这些包的 postinstall（esbuild/@parcel/watcher/unrs-resolver 构建成功），lint-staged 正常跑通。allowBuilds 配置是否提交仓库由团队决定（提交可修复全员同坑）。
- **验证**：vite 以 612ms 启动，`http://localhost:3012/` 返回 200；`git status` 干净。
- **教训**：Windows 上 git 克隆 + pnpm 项目，"只装依赖不动代码"也会产生工作区改动（pnpm-workspace.yaml 被注入）。跑完 install 后必须 `git status` 检查并还原，或用 node 直接跑 vite 绕开 pnpm 的 build 检查。

### 38. 系统 DNS(1.1.1.1/4.2.2.1) 无法解析公司内网 GitLab 域名，git clone 报 Could not resolve host

- **标签**：`dns` `hosts` `gitlab` `内网域名` `网络`
- **现象**：`git clone https://git-new.7k7k.com/data/arti.git` 报 `fatal: unable to access ... Could not resolve host: git-new.7k7k.com`。`nslookup` 显示 DNS request timed out（DNS 服务器是 1.1.1.1/4.2.2.1）。但 `ping 223.5.5.5`（阿里 DNS）正常——外网通，只是 DNS 服务器不可用/被墙。
- **根因**：本机网卡手动配置了 1.1.1.1/4.2.2.1 作 DNS，这两个国外 DNS 在本网络不可达；且 7k7k 是公司域名，公网 DNS（223.5.5.5/114.114.114.114）可解析出 `106.75.6.140`，内网子域名 `git-new-inner.7k7k.com` → `10.9.133.53`。
- **修复**：
  1. 用国内 DNS 显式解析：`nslookup git-new.7k7k.com 223.5.5.5`
  2. 把解析结果写入 hosts：`Add-Content $env:WINDIR\System32\drivers\etc\hosts "106.75.6.140 git-new.7k7k.com"`（需管理员权限；`git-new-inner.7k7k.com` 是 pnpm 依赖 `@fe/auth-tool` 的 git 源，也要一并写入）
  3. 或永久方案：把网卡 DNS 改成 223.5.5.5
- **验证**：写 hosts 后 `git clone git@git-new.7k7k.com:data/arti.git` 成功；`ssh -T git@git-new.7k7k.com` 返回 `Welcome to GitLab, @zhangshikun!`
- **教训**：本机 DNS 配置（1.1.1.1/4.2.2.1）不可靠，凡是遇到 git/curl/npm 报 DNS 解析失败，先用 `nslookup <域名> 223.5.5.5` 确认公网/内网可达性再决定是否改 hosts，不要直接在不能解析的 DNS 上反复重试。hosts 修改是持久性系统改动，完成后应提醒用户考虑换 DNS。

### 39. Vite dev server 模块转换缓存损坏 → lazy 路由页面白屏崩溃 `TypeError: Cannot convert object to primitive value`

- **标签**：`vite` `react` `lazy` `缓存` `crash` `前端`
- **项目**：`D:\project\2026\gitlab\arti`（TuCool，Vite 7 + React 19 + pnpm）
- **现象**：某个懒加载路由页面（如 `/share`）崩溃，浏览器 console 报 `TypeError: Cannot convert object to primitive value`，component stack 最内层是 `at Lazy (<anonymous>)` / `at Suspense`，Vite 服务端日志却**没有编译错误**。直接 `curl http://localhost:3012/src/views/create/share/page.tsx` 返回只有 `"use strict";` 的**空模块（14 字节）**，而同项目其他模块正常（几 KB~几百 KB）。
- **根因**：长时间运行的 vite dev server 在频繁 HMR 后，其模块图缓存里某个模块的 transform 结果被损坏成空；浏览器 `import()` 拿到空模块 → `React.lazy` 解析不到 `default` export → 抛错白屏。
- **排查关键线索**：新起一个 vite server 实例（`createServer().transformRequest(url)`）转换同一文件时，抛 `Cannot find package 'babel-plugin-react-compiler' imported from D:\project\2026\gitlab\babel-virtual-resolve-base.js`。注意 babel 解析插件的 base 是 **process.cwd()**：在项目目录（`arti`）下运行转换正常，在上级目录（`gitlab`）运行就失败（上级目录没有 `node_modules`）。这是 cwd 假象，真实 server 的根因是**缓存损坏**而非 cwd。
- **修复**：重启 dev server。`Get-NetTCPConnection -LocalPort 3012 -State Listen` 找占用 PID → `Stop-Process` → 在项目目录后台重启 `node node_modules/vite/bin/vite.js --port 3012 --open false`（见 #37 绕开 pnpm 的方式）。重启后再 `curl` 该模块 URL，确认返回完整 JS（本例恢复 73KB）。
- **验证**：`curl` 模块 URL 由 14 字节恢复到完整代码；页面正常渲染。
- **教训**：dev server 长期运行 + 反复 HMR 后页面莫名白屏崩溃、且服务端日志无报错时，**先 curl 该模块 URL 看返回内容是否异常/为空**，比猜代码快得多；再考虑重启 server。
- **变体（2026-09-11 aigc_design_canvas 实证）**：SCSS 模块 HMR 丢失——tsx 的 HMR 生效（新文案可见）但 `.module.scss` 第二次变更未进入 vite 模块图，`styles.新类名` 为 `undefined`，`classNames={{ container: styles.新类名 }}` 静默落空（antd Popover 弹层保持默认白色，"改了样式不生效"）。排查：`curl http://localhost:PORT/src/.../index.module.scss` 用 `$c.Contains('新类名')` 验证 CSS 是否含新增类（注意用 Contains，PowerShell `-match` 对 vite 响应内容有误报）。修复同样是重启 dev server，重启后 curl 复验类名出现即可。教训：**tsx 生效 ≠ scss 生效**，改样式类名后用户报"没变化"时先 curl scss 模块确认类名，再重启。

### 40. antd Input 的 className 直接落在最外层元素上，SCSS Module 却写"后代选择器"，导致描边/圆角覆盖不生效

- **标签**：`antd` `input` `css-modules` `scss` `选择器` `border` `样式不生效`
- **项目**：`D:\project\2026\gitlab\arti`（TuCool，Vite 7 + React 19 + antd v6）
- **现象**：给 `/share` 页面搜索框改胶囊圆角 + 去掉灰白描边，在 SCSS Module 里写 `.promptFilter :global(.ant-input-affix-wrapper) { border: 0; border-radius: 999px; }`，浏览器里外框样式完全没生效，只有背景变了，一度怀疑改错了页面。
- **根因**：`className={styles.promptFilter}` 是直接加在 antd Input **最外层元素**上的——而这个最外层元素**就是** `.ant-input-affix-wrapper`（带 prefix/suffix 时 antd 把该 className 渲染到根节点上）。SCSS 写成 `.promptFilter :global(.ant-input-affix-wrapper)`（后代选择器）要求 `.promptFilter` 是 `.ant-input-affix-wrapper` 的**祖先**，但两者是**同一个元素**，规则永不命中；背景生效是因为 `.promptFilter` 自身的 background 声明碰巧命中。
- **修复**：
  1. 直接在根元素上写样式，不要后代选择器：`.promptFilter { border: 0 !important; border-radius: 999px !important; }`（className 与 `.ant-input-affix-wrapper` 同元素，直接写根类即可覆盖）
  2. 要彻底去掉 antd 描边，优先用组件官方属性 `variant='borderless'`（antd v5/v6），比硬抗 CSS-in-JS 干净
  3. 覆盖 hover/focus 态补 `&:hover, &:focus, &:focus-within`，必要时 `!important`（antd CSS-in-JS 动态注入，普通优先级可能被反超）
- **验证**：`.promptFilter` 直接设 `border-radius: 999px !important; border: 0 !important; background: #1a1c20 !important;` + `variant='borderless'`，搜索框变胶囊且无描边；`curl http://localhost:3012/src/views/create/share/page.module.scss` 可见编译后的 `._promptFilter_xxx` 规则直接作用于自身。
- **教训**：给 antd 组件传 `className` 前，先确认该 className 落在哪个 DOM 节点——antd 很多组件（Input/Select 等）会把 className 直接给根节点。SCSS Module 里"同名类 + 全局类"的后代选择器不命中时，改成直接写根类本身，并优先用组件官方 variant 属性。

### 41. Windows 下 SQLite 连接未关闭导致 pytest `TemporaryDirectory` 清理报 `PermissionError`

- **标签**：`sqlite` `windows` `pytest` `临时目录` `文件锁` `PermissionError`
- **项目**：`D:\project\2026\canvas-agent-unified`（Canvas Agent Unified，FastAPI）
- **现象**：`PYTHONPATH=. pytest -q` 在 Windows 上 4 个用例全挂，报 `PermissionError: [WinError 32] 另一个程序正在使用此文件`，路径指向 pytest `TemporaryDirectory` 里的 `test.db`。README 写「4 passed」是 Linux 沙箱的结果，本机 Windows 却失败——但 HTTP smoke 全过，说明不是业务逻辑问题。
- **根因**：`Database` 类（`apps/api/app/db.py`）在 `__init__` 里 `sqlite3.connect(...)` 后**从不 close 连接**。Windows 对已打开的文件加锁，`TemporaryDirectory` 上下文退出时删不掉仍被连接的 `test.db`（及其 WAL/shm 文件），报 WinError 32。Linux 允许删除已打开文件，所以 Linux 上不报错——这是纯平台差异。
- **修复**：
  1. `Database` 增加 `close()` 方法：`with self._lock: self._conn.close()`（套 try/except 兜底）
  2. 测试里在 `with TemporaryDirectory() as tmp:` 块内用 `try/finally: db.close()`，确保连接在临时目录清理前释放
- **教训**：测试里创建了持有文件句柄/连接的对象（sqlite3、打开的文件等）必须显式 close，不能依赖对象被 GC——`__del__` 在 `TemporaryDirectory` 清理前不触发（局部变量仍在栈上，引用计数 >0）。跨平台跑 pytest 时，Windows 的文件锁会让「Linux 能过、Windows 挂」的用例暴露出来。
- **验证**：`PYTHONPATH=. pytest -q` → `4 passed`；`/api/health` 返回 `{"ok":true,"version":"0.2.0"}`。

### 42. Canvas Agent 本地 `.env` 仍是 mock provider，前端功能完成但远程标记接口不会被调用

- **标签**：`canvas-agent` `marker` `provider` `.env` `mock` `remote` `配置`
- **项目**：`D:\project\2026\canvas-agent-unified`
- **现象**：前端 marker UI 已发送 `/api/capabilities/run`，后端 Job 也成功完成，但返回 `provider=mock` 和本地固定文案，用户认为「标记点接口没通」。
- **根因**：项目的本地 `apps/api/.env` 明确配置 `MARKER_PROVIDER=mock`；README/.env.example 中虽然提供了远程地址 `http://117.50.195.214:8100/api/v1`，但示例配置不会自动覆盖已有本地 `.env`。重启前进程也不会重新读取环境变量。
- **修复**：
  1. 将 `apps/api/.env` 设置为：`MARKER_PROVIDER=remote`、`MARKER_BASE_URL=http://117.50.195.214:8100/api/v1`。
  2. 完整重启 API 进程，让 `Settings` 和 capability registry 按新配置重建。
  3. 用真实图执行 `POST /api/capabilities/run`，检查 Job `output.provider == "remote-marker"`；区域标记还应保留 `marker_id`、`bbox` 与 `geometry_support`。
- **远程协议校准**：该服务的 `/marker/upload` 接受 `file`，同时支持 `original_width`、`original_height`；`/marker/recognize-by-id` 接受 JSON `image_id`、`point_x`、`point_y`、`marker_index`、`instruction` 和可选 `bbox`。
- **验证**：实际接口探测中 `POST http://117.50.195.214:8100/api/v1/marker/upload` 返回 `image_id`；经 Canvas Agent Job 调用后返回 `status=succeeded provider=remote-marker marker_id=remote-verify-marker bbox_x1=8 geometry=point_with_bbox_context`。

### 43. 删除全局 CSS 类规则时把它"顺带"提供的定位声明也删了 → 后代绝对定位元素失去包含块撑满祖先

- **标签**：`css` `position:absolute` `回归` `marker` `canvas-agent`
- **项目**：`D:\project\2026\canvas-agent-unified`
- **现象**：为去掉画布标记点的红色背景，删除了 `styles.css` 里的旧规则 `.tag-pin{position:absolute;...;width:25px;height:25px;...}`。刷新后水滴标记变成巨大的蓝色水滴撑满整张图片节点。
- **根因**：被删的旧规则恰好是 `.tag-pin` 唯一的 `position:absolute` 声明来源。水滴内部的 svg 是 `.tag-pin svg{position:absolute;inset:0;width:100%;height:100%}`——删除后 `.tag-pin` 变回 static，svg 的绝对定位包含块回退到最近的 positioned 祖先（图片节点），于是撑满整个节点。
- **修复**：在模块级样式（`marker.css`）补 `.tag-pin{position:absolute;display:block}`，并在审计脚本中加入 `.tag-pin{position:absolute` 静态检查防回退。
- **教训**：删除"看起来是遗留/错误"的 CSS 类规则前，先检查该类自身的子元素样式（`inset:0`、`absolute` 后代）是否依赖这个类的定位声明；删除后必须在目标模块补回必要定位，并加审计规则。

### 44. overflow:auto 容器内的绝对定位下拉菜单被裁剪不可见 → 改 position:fixed + getBoundingClientRect

- **标签**：`css` `dropdown` `overflow` `clipping` `position:fixed` `canvas-agent`
- **项目**：`D:\project\2026\canvas-agent-unified`
- **现象**：共享词条下拉（`.marker-menu`，`position:absolute;bottom:calc(100%+4px)` 向上弹出）在 Agent 面板里看不见/点不到。
- **根因**：菜单定位参考 `.marker-card`（`position:relative`），但祖先 `.marker-context{max-height:112px;overflow:auto}` 是滚动容器，向上弹出的菜单被 `overflow` 裁剪。absolute 后代只要包含块在滚动容器内部就会被裁剪。
- **修复**：
  1. `.marker-menu{position:fixed}`（祖先无 transform/filter 时 fixed 脱离所有 overflow 裁剪）
  2. 打开时用 `event.currentTarget.closest('.marker-card').getBoundingClientRect()` 计算视口坐标写入内联 style；向上弹用 `transform:translateY(-100%)`
  3. 防溢出：`rect.top < 262` 时改为向下弹（`top=rect.bottom+4`、无 transform）
  4. 补外部点击关闭：document `pointerdown` 监听，`closest('.marker-menu')/.marker-menu-trigger` 之外即关闭（触发器自身 `onPointerDown stopPropagation`）
- **教训**：在 `overflow:auto/hidden` 的容器内做弹出层（下拉、tooltip、popover），不要用 absolute 贴父元素；直接用 fixed + 矩形坐标，或 portal 到 body。注意祖先若有 `transform`/`filter`/`will-change` 会成为 fixed 的包含块使 fixed 失效。

### 45. Canvas Agent `Database` 有表名白名单，新增持久化桶必须同步建表+放行

- **标签**：`canvas-agent` `sqlite` `database` `白名单` `unsupported table`
- **项目**：`D:\project\2026\canvas-agent-unified`
- **现象**：新增 workflow 目录缓存（`WorkflowService` 用 `db.put_json('workflow_catalog', ...)`）后，`GET /api/workflows/catalog` 报 500，traceback 末尾 `ValueError: unsupported table`。
- **根因**：`app/db.py` 的 `Database._check` 只放行 `{'canvases','artifacts','jobs'}`；`_init` 也只建这三张表 + trajectories。任何新的 `put_json` 桶名都会先被白名单拦下。
- **修复**：`_init` 的 executescript 里 `CREATE TABLE IF NOT EXISTS <新桶> (id TEXT PRIMARY KEY, data_json TEXT NOT NULL, updated_at ...)`，并把桶名加进 `_check` 白名单，两处都要改。
- **教训**：在该项目用 `db.put_json/get_json` 引入新数据桶时，永远同时改 `_init` 建表与 `_check` 白名单，缺一即运行时 500。

### 46. Bash 工具内 `Start-Process` 后台服务会被 `ChildProcess.kill` 回收

- **标签**：`powershell` `start-process` `后台进程` `uvicorn` `工具行为`
- **项目**：`D:\project\2026\canvas-agent-unified`（重启 8000 端口 API）
- **现象**：在 bash 工具命令里 `Start-Process python -m uvicorn ... -RedirectStandardOutput/-Error`，命令返回 `Unknown: ChildProcess.kill`，看似启动失败。
- **根因**：工具会追踪命令派生的子进程并在命令结束时尝试清理，`Start-Process` 拉起的 uvicorn 被当作子进程回收（但有时实际存活）。
- **正确做法**：不要以返回码判断成败；启动后单独执行 `Get-NetTCPConnection -LocalPort 8000 -State Listen` 确认监听 PID，再 `Invoke-WebRequest` 打健康/业务接口验证。进程确实在跑就忽略 kill 报信息。
- **追加**：`Start-Process -FilePath` 用相对路径（如 `.\.venv\Scripts\python.exe`）会直接报"找不到指定的文件"，即使给了 `-WorkingDirectory`；`-FilePath` 与重定向路径都必须用绝对路径。
- **追加（彻底避免 kill 报错）**：改用 WMI 创建进程，完全脱离当前 shell 进程树，工具不再追踪/杀掉：
  ```powershell
  $cmd = 'cmd.exe /c node "D:\abs\path\vite.js" --port 3013 > "%TEMP%\app.log" 2>&1'
  Invoke-CimMethod -ClassName Win32_Process -MethodName Create -Arguments @{CommandLine=$cmd; CurrentDirectory='D:\abs\path'}
  # ReturnValue=0 即成功；稍后查端口 + 读日志验证
  ```
  （2026-08-27 于 arti 项目 vite 3013 启动验证：返回 0、无 ChildProcess.kill、端口监听、HTTP 200。）

### 47. Vite dev 服务器会吐出过时的模块（改了源码但浏览器/HTTP 拿到的还是旧代码）

- **标签**：`vite` `hmr` `stale-module` `dev-server` `白屏` `空白页面`
- **项目**：`D:\project\2026\canvas-agent-unified`
- **现象**：编辑 `apps/web/src/*.ts(x)` 后，浏览器白屏/报错 `The requested module '/src/api.ts' does not provide an export named 'X'`；直接 HTTP 请求 `http://localhost:5174/src/<file>` 返回的内容也不含新增导出——vite 的 transform 缓存/watcher 漏掉了该次文件变更。
- **排查口径**：不要只看进程在不在、`npm run build` 过不过（build 是新起进程，永远是新代码）；必须 `Invoke-WebRequest http://localhost:5174/src/<改动文件>` 后 `$Content.Contains('新增标识符')` 验证 dev 服务器真实吐出的内容。
- **修复**：杀掉 5174 端口进程重启 vite dev（清空 transform 缓存），再让用户 Ctrl+F5 强刷浏览器（浏览器侧 HMR 模块图也可能残留）。
- **教训**：canvas-agent 项目里只要改完前端就顺手 curl 验证 dev server 输出；出现白屏/缺导出先怀疑 vite 缓存而不是自己代码。

### 48. httpx 默认走 Windows 系统代理，本地 Clash 会劫持公司域名（getaddrinfo failed / 502）

- **标签**：`httpx` `trust_env` `代理` `clash` `dns` `getaddrinfo` `canvas-agent`
- **项目**：`D:\project\2026\canvas-agent-unified`（工作流网关 `aigc-test.youxi123.com` + OSS 上传/产物下载）
- **现象**：工作流 job 失败报 `ConnectError: [Errno 11001] getaddrinfo failed`，或 `502 Bad Gateway`；同一请求时好时坏，而 PowerShell `Resolve-DnsName` 与直连 httpx 测试都正常。
- **根因**：机器开了 Windows 系统代理（HKCU Internet Settings `ProxyServer=127.0.0.1:7897`，Clash）。httpx `trust_env=True`（默认）读系统代理把公司域名流量转发给本地代理；代理状态不稳/DNS 被其 hook 时，报 getaddrinfo failed（DNS 挂）或 502（上游挂）。
- **修复**：
  1. 所有出站公司请求用 `httpx.AsyncClient(..., trust_env=False)` 绕过系统代理直连。
  2. 对 `httpx.ConnectError` 加有限重试（3 次、1s/2s 退避）抗瞬时 DNS 抖动；写接口只在"连接从未建立"（ConnectError）时重试才安全，避免重复建任务。
  3. 诊断口径：先 `Get-ItemProperty HKCU:\...\Internet Settings` 看 `ProxyEnable/ProxyServer`；同一 URL 分别 `trust_env=True/False` 各打一遍，差异即坐实代理劫持。
- **教训**：Windows 上 httpx/aiohttp 报 getaddrinfo/502 而命令行解析正常，第一怀疑系统代理劫持而非 DNS 本身；对内网/公司固定域名永远 `trust_env=False` + ConnectError 重试。

### 49. PowerShell 读写含中文文件不带 `-Encoding UTF8` 时字符串匹配全假阴性

- **标签**：`powershell` `编码` `utf-8` `get-content` `中文匹配`
- **项目**：`D:\project\2026\canvas-agent-unified`
- **现象**：用 `Get-Content -Raw` + `.Contains('中文')` 验证源码改动，全部返回 False，甚至对确定存在的字符串也 False，误以为改动丢失。
- **根因**：Windows PowerShell 5.1 的 `Get-Content` 默认用系统 ANSI 代码页（GBK）读文件，UTF-8 中文被读成乱码；命令里的中文字面量是 UTF-8，两边不匹配。同理 `Set-Content`/`Add-Content` 不带 `-Encoding UTF8` 会以 ANSI/UTF16 写回破坏文件。
- **修复/口径**：凡读写含中文的文件一律显式 `-Encoding UTF8`；或改用 ASCII 锚点（标识符、类名）做 Contains 验证；注意 vite/esbuild 交付内容可能把中文转义成 `\uXXXX`，验证 dev server 输出优先用 ASCII 锚点。

### 50. TuCool 网关偶发 `cannot complete comfyui task <id> from status running` —— 瞬时竞态，重跑即过

- **标签**：`comfyui` `workflow` `网关` `瞬时故障` `outpaint`
- **项目**：`D:\project6\canvas-agent-unified`
- **现象**：e2e 提交 `outpaint` 工作流任务，后端 Job 轮询到终态 `failed`，fail_reason 为 `cannot complete comfyui task 787 from status running`；**同样输入立刻重跑即成功**。
- **原因**：aigc 网关内部状态机竞态——任务实际已跑完，但网关在状态仍为 running 时尝试 complete 而失败。与我方代码、图片格式、代理设置均无关。
- **修复/约定**：不要为它改代码/换图片格式；把它当瞬时故障——重新执行同一任务通常成功。本项目不自动重试 Job（避免重复生成/计费），失败消息进聊天由用户手动重跑。e2e 脚本（`scripts/e2e_outpaint.py`）遇此错直接再跑一遍。
- **教训**：网关类服务的 failed 终态要先看 fail_reason 判断是「输入错误」还是「服务端竞态」；偶发的 `from status running` 属于后者，先重跑验证再怀疑自己的参数。

### 51. useEffect 放在 App.tsx 早返回之后导致 React 白屏崩溃 —— hooks 顺序规则

- **标签**：`react` `hooks` `前端` `白屏` `vite` `canvas-agent`
- **项目**：`D:\project\2026\canvas-agent-unified`
- **现象**：在 App.tsx 函数体中部新增一个 `useEffect` 后整页白屏（登录前后都白），`vite.err.log` 报 `Rendered more hooks than during the previous render`。
- **原因**：新 effect 被放在 `if(authState!=='auth')return <div .../>` / `if(!canvas)return` 早返回之后。未登录渲染走早返回不执行该 hook，登录后执行，hook 数量前后不一致 → App 渲染抛错 → 白屏。
- **修复/约定**：App.tsx 所有 hook 必须位于组件顶部、任何 JSX 早返回之前；新增 hook 先确认早返回位置。`scripts/audit.py` 新增 `check_app_hooks_order`：`if(authState!=='auth')return <div` 之后出现任何 hook 即审计失败。
- **教训**：审计 needle 要用带 JSX 特征的字符串（`return <div`）——只写 `if(authState!=='auth')return` 会误命中 effect 回调内部的 `return;` 语句导致误报。

### 52. 多用户存储 P1 两个环境坑 —— Starlette 挂载顺序 & settings lru_cache 污染

- **标签**：`fastapi` `starlette` `mount` `pydantic-settings` `测试` `canvas-agent`
- **项目**：`D:\project\2026\canvas-agent-unified`
- **现象1**：给 per-user 产物加 `/media/users` 静态挂载时，若写在 `/media` 挂载之后，`/media/users/<uid>/x.png` 会被先注册的 `/media` 前缀匹配截走（去 artifacts 目录找 `users/...`）→ 404。
- **修复1**：Starlette/FastAPI 的 `app.mount` 按注册顺序前缀匹配，**更具体的前缀必须先注册**：先 `/media/users` 后 `/media`。
- **现象2**：测试里用 `os.environ['DATA_DIR']=tmp` 想隔离容器数据库，但 pytest 按字母序先 import 了别的测试模块，`get_settings()`（`@lru_cache`）已被真实 `.env` 的 DATA_DIR 缓存 → 容器仍指向开发 `./data`，测试污染真实库。
- **修复2**：测试模块顶部设完 env 后、import `app.main` 前，必须 `from app.config import get_settings; get_settings.cache_clear()`。
- **教训**：前缀类路由/挂载永远先具体后宽泛；凡是用 lru_cache 单例读 env 的配置，测试覆盖 env 时要同时清缓存并控制 import 顺序。

### 53. 前端 marks 保存与服务器广播构成无限回环（PUT 风暴）& uv venv 的 python 父子进程对是正常 shim

- **标签**：`react` `websocket` `canvas-agent` `回环` `uv` `windows进程`
- **项目**：`D:\project\2026\canvas-agent-unified`
- **现象1**：API 控制台被请求日志刷满；WS 上 `canvas.marks`+`canvas.updated` 每秒成对循环广播；任务面板状态更新被风暴淹没，观感"只有排队中"。
- **原因1**：前端保存 effect 依赖 `[marks, canvas]`——收到 WS 广播 `setCanvas(新对象)` 又触发保存 PUT；服务端每次 PUT 都广播 → 无限回环。
- **修复1**：服务端 `set_marks` 幂等（`c.marks==marks` 直接 return 不广播）；前端依赖改 `[marks, canvas?.id]` 并用 `marksPushRef` 做 JSON 内容比对，收到广播不再回 PUT。
- **现象2**：进程列表里 uvicorn 出现"父子两条相同命令行"，误以为 reload 残留或重复启动。
- **原因2**：uv 创建的 venv 在 Windows 上 `Scripts\python.exe` 是 shim，会再拉起 base python（uv 缓存里的解释器）执行原参数 → 父子对即一个服务，属正常。
- **教训**：「保存本地状态」effect 依赖服务器广播的对象引用必成回环；依赖用 id、内容做比对；服务端广播 API 必须幂等（无变化不广播）。排查 Windows 进程先看父子 exe 路径是否不同（uv shim 特征）。

### 54. 连续多轮 HMR 后 vite 页面白屏/行为陈旧 — 先重启 dev server（--force）再硬刷新

- **标签**：`vite` `HMR` `前端` `白屏` `canvas-agent`
- **项目**：`D:\project\2026\canvas-agent-unified`
- **现象**：连续多轮改 App.tsx/组件后，页面白屏或功能表现像旧 bundle（如筛选不联动）；`tsc --noEmit`、`npm run build`、模块 transform（`GET /src/App.tsx`）全部正常，文件编码完好（UTF-8 BOM、无 U+FFFD）。
- **原因**：vite HMR/fast-refresh 在 hooks 数量/模块结构频繁变化后进入损坏状态，浏览器拿到的运行时模块图陈旧。
- **修复/约定**：先 `Stop-Process` 掉 vite 再用 `vite.js --host 0.0.0.0 --port 5174 --force` 重启（清依赖缓存），浏览器 Ctrl+Shift+R 硬刷新；仍白屏才去查控制台运行时错误。排查顺序：build/transform/文件编码 → 重启 dev server → 最后才怀疑代码。

### 55. pnpm 11 pre-commit 钩子（pnpm exec lint-staged）因 ERR_PNPM_IGNORED_BUILDS 硬失败 — 填 allowBuilds 占位符即修复

- **标签**：`pnpm11` `husky` `lint-staged` `pre-commit` `ERR_PNPM_IGNORED_BUILDS` `allowBuilds` `arti`
- **项目**：`D:\project\2026\gitlab\arti`（husky pre-commit → `pnpm exec lint-staged`）
- **现象**：`git commit` 被钩子拦截，报 `[ERR_PNPM_IGNORED_BUILDS] Ignored build scripts: @parcel/watcher, esbuild, unrs-resolver`（exit 1）；同时 pnpm 自动往 `pnpm-workspace.yaml` 写入 `allowBuilds: {'@parcel/watcher': set this to true or false, ...}` 占位符并弄脏工作区。错误外层显示 "eslint --fix failed / husky pre-commit script failed"，容易误判成 lint 问题——实际是钩子触发的隐式 `pnpm install`（deps-status-check）先挂了。
- **根因**：pnpm 11 要求对每个带构建脚本的依赖显式表态（新 `allowBuilds` map 格式）；旧的 `onlyBuiltDependencies` 列表不再阻拦报错。隐式 install 遇到未表态状态直接 exit 1。
- **修复**：把 `pnpm-workspace.yaml` 里 `allowBuilds` 占位符填成显式 `true/false`（仓库原 `onlyBuiltDependencies` 已列这三个包 → 填 `true` 保持原意；这三个包的 install 脚本只是校验/回退预编译二进制，安全）。填完后钩子内 install 正常执行（顺带把新依赖也装好）。
- **教训**：husky/pnpm 钩子失败先读完整日志区分「pnpm install 失败」还是「lint 任务失败」；pnpm 11 升级后 `onlyBuiltDependencies` 不再够用，必须补 `allowBuilds` map。另：lint-staged 任一任务失败会整体回滚（stash 备份+还原），不会留下半改状态——所以提交前手动按相同顺序预跑（prettier → eslint --fix → stylelint）最稳。

### 56. pnpm 布局下 stylelint 用 `node node_modules/stylelint/bin/...` 直跑报 ConfigurationError — 必须走 .bin shim

- **标签**：`stylelint` `pnpm` `模块解析` `ConfigurationError` `shim` `arti`
- **项目**：`D:\project\2026\gitlab\arti`（ESLint 可直跑 node，stylelint 不行）
- **现象**：`node node_modules/stylelint/bin/stylelint.mjs --fix <file>` 报 `ConfigurationError: Could not find "stylelint-config-recommended"`；同一命令在 lint-staged（pnpm exec）里却能正常加载配置。ESLint 直跑 `node node_modules/eslint/bin/eslint.js` 无此问题。
- **根因**：stylelint 解析 `extends`（含传递依赖 stylelint-config-recommended，未提升到根 node_modules）时的模块解析上下文依赖入口路径；pnpm 隔离布局 + symlink 下直跑 node 入口解析失败，而 `.bin` shim 的解析上下文正确。
- **修复**：PowerShell 里用 `& node_modules\.bin\stylelint.CMD --fix <file>`（与 lint-staged 同路径）。
- **教训**：pnpm 项目直跑 node_modules 里的 bin，eslint 用 `node node_modules/eslint/bin/eslint.js` 没问题不代表 stylelint/prettier 系工具也行；报 "Could not find <config 包>" 先换 `.bin\*.CMD` shim 试一次。另外：迁移类 SCSS（基础段+后部覆盖段、有意重复选择器）过 stylelint 用文件级 `/* stylelint-disable no-duplicate-selectors */`，与迁移 JS 文件头部 `/* eslint-disable */` 惯例一致；`declaration-block-single-line-max-declarations` 则先跑一遍 prettier --write 展开单行声明即消。

### 57. git 自动合并产生"语义重复"（重复声明/重复路由/重复菜单项）— eslint no-redeclare 兜底 + 按符号 grep 排查

- **标签**：`git` `merge` `自动合并` `no-redeclare` `重复路由` `arti`
- **项目**：`D:\project\2026\gitlab\arti`（HSAI 分支合并 origin/test）
- **现象**：合并无冲突（app-config.ts、Sidebar/index.tsx 均"Auto-merging ... 成功"），但提交时 eslint 报 `'CanvasPage' is already defined`（no-redeclare）；进一步 grep 发现 `/canvas` 路由块出现两次、Sidebar 菜单入口两份、getOpenKeys 的 OR 条件里 `/canvas` 重复两行。
- **根因**：两边分支各自在相近位置新增了同符号内容，git 文本级三方合并把两份都保留了——语法上无冲突标记，语义上是坏的。
- **修复**：保留上游（test）版本、删除我方重复块（对齐上游减少后续冲突）；tsc --noEmit 全量跑一遍兜底类型层重复/断链。
- **教训**：auto-merge 成功 ≠ 语义正确。合并后必须：① 跑 tsc（抓重复声明/断链导入）；② 对本次合并的关键符号（路由 path、菜单 key、lazy 组件名）grep 一遍看出现次数；③ 依赖 pre-commit 的 eslint no-redeclare 做最后一道网。菜单/路由类重复用户侧表现为"菜单里出现两个相同入口"，很晚才暴露。

### 58. Windows core.autocrlf=true 时本地 eslint/stylelint 的 prettier 全文件报 `Delete ␍` — 环境性噪音，验证必须过滤

- **标签**：`eslint` `stylelint` `prettier` `crlf` `autocrlf` `arti` `windows`
- **项目**：`D:\project\2026\gitlab\arti`
- **现象**：改完文件本地跑 eslint/stylelint 报几百上千条 `prettier/prettier Delete ␍`，看似 lint 全崩；对**未改动**文件（如 src/views/workflow/page.tsx）同样全行报 ␍（2061 条），证明与本次改动无关。
- **根因**：仓库 prettier 默认要 LF，而本机 `git config core.autocrlf=true` 工作区检出为 CRLF；CI 在 Linux 以 LF 运行所以能过。本地 lint 的 ␍ 报错是环境性噪音。
- **修复/口径**：
  1. 不要慌、不要手动改行 endings（会产生海量 diff）；
  2. eslint 用 `--format json` 后过滤 `!m.message.startsWith('Delete')`，只看剩余错误数；
  3. stylelint 走 `& node_modules\.bin\stylelint.CMD <file>`（见 #56），同样只看非 ␍ 错误；
  4. 或用 vite dev server 请求模块 URL 验证编译（见 #39）。
- **验证**：过滤后改动文件非 ␍ 错误 0 条；`tsc --noEmit --skipLibCheck` 通过。
- **教训**：arti 仓库在本机 lint 验证的基线是「除 ␍ 外无错误」，不是「零错误」；判断改动是否破坏 lint 必须先过滤行结尾噪音。
- **变体（2026-09-11 aigc_design_canvas 实证）**：`git merge` 合入对方分支的 7 个文件后 eslint 爆 3314 条 `Delete ␍`。先用 `git ls-files --eol <file>` 确认 `i/lf`（仓库 blob 本来就是 LF），此时对这批文件跑 `node node_modules/prettier/bin/prettier.cjs --write` 是**零风险**的（写回 LF 与 blob 一致，不产生 diff），eslint 直接归零，比"过滤噪音"更干净。⚠️ 但 prettier --write 后会出现**幻影 M**：`git status` 显示这些文件 M、`git diff` 为空、`git hash-object` 与 index hash 相同、`git update-index --refresh/--really-refresh` 仍报 `needs update`——这是 stat 缓存幻象，**`git add <files>` 即可清除**（实际 staged 为空，不产生新提交）。判断流程：ls-files --eol 看 i/lf → prettier --write → eslint 复验 → git add 清幻象。
- **变体 2（2026-09-11 实证）**：在 Windows 上过滤 eslint 大 JSON 报告时，**不要用** PowerShell 5.1 中转：`Out-File -Encoding utf8` 会损坏 JSON（BOM/重编码，node 解析报 `Expected ',' or '}'`），`Get-Content -Raw | ConvertFrom-Json` 对 4MB 级 JSON 会卡死超时。正确做法：`eslint --format json --output-file <path>` 让 eslint 自己写文件，再用 `node -e "JSON.parse(fs.readFileSync(...))"` 过滤统计（秒级）。

### 59. `axios.create()` 继承全局 `axios.defaults.baseURL='/api'` — OSS 同源代理路径被拼成 `/api/oss-upload/...` 404

- **标签**：`axios` `baseURL` `oss` `proxy` `arti` `upload` `cors`
- **项目**：`D:\project\2026\gitlab\arti`（canvas / ai-design-agent 上传 PUT）
- **现象**：上传 PUT 改用 vite 同源代理 `/oss-upload/<host>/...`（`file-utils.ts` 的 `getOssUploadUrl`）后浏览器仍失败；console 里请求 URL 是 `http://localhost:3013/api/oss-upload/...`，多了 `/api` 前缀 404。此前直连 OSS 签名 URL 则被 CORS 拦（shell 直连/走代理均 200，证明签名有效、纯 CORS 问题）。
- **根因**：`src/api/interceptor.ts` 全局 `axios.defaults.baseURL = '/api'`；无参 `axios.create()` 会**继承**全局 defaults，相对路径被加前缀。仓库其他上传流（file-utils 各 upload*）都显式 `axios.default.create({ baseURL: '' })`。
- **修复**：OSS PUT 统一 `axios.create({ baseURL: '' })` + `getOssUploadUrl(upload_url)`；canvas page.tsx 与 ai-design-agent page.tsx 两处同修。
- **验证**：改后请求发往 `/oss-upload/...` 200，上传成功。
- **教训**：本仓库新建临时 axios 实例打非 `/api` 地址（OSS 同源代理、第三方 URL）必须显式 `baseURL: ''`，`axios.create()` 不等于干净实例。排查浏览器请求失败时先看请求头 Referer/端口确认是哪个 dev 实例/旧标签页（本次 3012/3013 双实例并存，旧 tab 跑旧 bundle 造成「修了还报错」的假象，硬刷新即解）。
### 60. tldraw ����ָ�벶���̵���״�ϰ�ť�� click + antd Popover ����������״�����ڲ˵����ȫʧЧ

- **��ǩ**��`tldraw` `antd` `popover` `pointer-capture` `click��ʧ` `arti` `canvas`
- **��Ŀ**��`D:\project\2026\gitlab\arti`��canvas ��Ƭģ�ͣ�tldraw 5.3.1 + antd 6��
- **����**���� ���� tldraw ��״ HTMLContainer �ϡ������� stopPropagation �ı�����֮��İ�ť���� antd `Popover trigger='click'` ��ס�����޷�Ӧ�����㲻�������� ��Ϊ pointerdown �ֶ� open �󵯲�"��һ�¾͹�"���� ����򿪺��˵�����޷�Ӧ�����"�ϴ�ͼƬ"�����ļ�ѡ��������
- **����**�����������ӡ���
  1. tldraw �������Լ��� pointerdown �������� `setPointerCapture`����ť pointerdown ð�ݵ������󣬺��� click �䵽����Ԫ���ϣ�antd �ղ���������
  2. �� pointerdown ���ֶ� toggle �ܿ� open ��ԭ�� click �ִ��� antd trigger �� toggle �� ͬһ�ε��������˫���л� = ���أ�
  3. antd Popover Ĭ�� `getPopupContainer = triggerNode.parentNode`��������Ⱦ�� tldraw ��״�����ڣ��˵���� pointerdown ͬ�������������̵� click���������ڵ� Popover ��������Ϊ�䵯�����������ڵ��� stopPropagation �������ڣ���
- **�޸�**����ť `onPointerDown` ֻ�� `event.stopPropagation()`��**��Ҫ preventDefault**���������� click��**��Ҫ�ֶ� toggle**�������� antd�������� content ���ڵ��һ�� `onPointerDown={e => e.stopPropagation()}`���� `getPopupContainer={() => document.body}` ��ʡ���Ҳ����� antd �汾 API����hover ������ `trigger='hover'` + `mouseEnterDelay={0}` + `mouseLeaveDelay={0.15}` �ܿ� open ���ɡ�
- **��֤**��Ӳˢ�º�㰴ť�����ȶ����ϣ��˵��� click �����ɷ����ļ�ѡ������������
- **��ѵ**��tldraw ��״�ϷŽ���Ԫ�أ�������� pointerdown ð��·������û�� stopPropagation��������һ��"click ������/pointer �¼�����"���Ȼ��� `setPointerCapture`�������������������ģ����� trigger ���յ� click�����õ����������յ� click�����㶼���ܱ������̡�

### 61. tldraw ճ�������ļ�����Դ���������ƣ��޷�Ӧ����`navigator.clipboard.read()` ��֧���ļ��б�

- **��ǩ**��`tldraw` `paste` `clipboard` `navigator.clipboard.read` `�����ļ�ճ��` `arti` `canvas`
- **��Ŀ**��`D:\project\2026\gitlab\arti`��canvas��tldraw 5.3.1��
- **����**����ͼ��������ͼ�����ݣ�Ctrl+V / Ctrl+Shift+V ճ��������������Դ�������� Ctrl+C ����ͼƬ�ļ���ճ����ȫ�޷�Ӧ���޿�Ƭ������ʾ����
- **����**��tldraw ��ԭ�� paste ��������`useNativeClipboardEvents`�����ȵ��� `navigator.clipboard.read()`���ɹ�ʱֻ���䷵�ص� ClipboardItems��`e.clipboardData.files` ���� fallback ���� things Ϊ�ջ��ı�ʱ��׷�ӣ���Chrome ���첽 Clipboard API **��֧����Դ���������Ƶ��ļ��б�**��CF_HDROP����read() �ɹ����ص�ȡ�����ļ� �� fallback ���������� �� ��Ĭ��������ͼ�ߵ���ͼ�����ݣ�image/png����read() ���õ�������������
- **�޸�**���� window **����׶�**�� paste ������ֱ�Ӵ��� `event.clipboardData.files`����ͼ�뱾���ļ�ͳһ���Խ����ߣ������ `preventDefault + stopPropagation` ��� tldraw �ĺ�������tldraw �� `registerExternalContentHandler('files')` ��������ק��drop ������ paste �¼���������� `editor.user.getIsPasteAtCursorMode() ? editor.inputs.getCurrentPagePoint() : undefined` �� tldraw ԭ��Ϊ���롣
- **��֤**��Ӳˢ�º���Դ���������� jpg �� Ctrl+Shift+V �������زĿ�+�����������ߣ���ͼճ����Ϊ���䡣
- **��ѵ**���Ų�"������ X ���� Y ������"ʱ����ȷ�Ͽ���ߵ���ͬ�� `event.clipboardData` �����첽 `navigator.clipboard.read()`����������������ͬ�������ò����ļ��б�����ҪȨ�ޡ���ʽ֧���٣������������ + stopPropagation ���ƹ���ܼ��������ĸɾ�������

### 62. Ctrl+Shift+V��ճ��Ϊ���ı���paste �¼����ݱ� Chrome Ԥ���ˡ���ͼ��/�ļ��õ��� DataTransfer

- **��ǩ**��`chrome` `paste` `ctrl+shift+v` `clipboardDataΪ��` `navigator.clipboard.read` `arti` `canvas`
- **��Ŀ**��`D:\project\2026\gitlab\arti`��canvas ճ����
- **����**��Ctrl+V ճ��ͼƬ������ͬһ������������ Ctrl+Shift+V ����ȫ�޷�Ӧ�������־��paste �¼��ճ��ɷ����� `clipboardData.types=[]��files=0��items=0`�����ּ������� `types=['text/plain']` ������
- **����**��Chrome �� Ctrl+Shift+V ʵ��Ϊ"ճ��Ϊ���ı�"��paste-and-match-style�����ɷ� paste �¼�ǰ��� DataTransfer **Ԥ���˵�ֻʣ text/plain ��ʾ**��ͼ��/�ļ��б�û���ı���ʾ �� �¼�������ȫΪ�գ�ҳ���κη�֧���ò������ݡ��ⲻ�� tldraw ���⣬���������Ϊ��
- **�޸�**��paste �¼�����Ϊ���� tracked �� shift ʱ������ `navigator.clipboard.read()` ��ԭʼ�����壨�����¼�����Ӱ�죩������ ClipboardItems �� `image/*|video/*` ���� getType �� Blob ת File ��ͳһý����ߣ�������������Դ�������ļ��б� CF_HDROP���첽 API ������֧�֣�����ʾ"��ʹ�� Ctrl+V"��
- **��֤**��Ӳˢ�º󶤶���ͼ/��ͼ����ͼ�� Ctrl+Shift+V ��������+���ߣ����� Ctrl+Shift+V ��������Դ�������ļ� Ctrl+Shift+V ��ʾ���� Ctrl+V��ƽ̨���ƣ��޷��ƹ�����
- **��ѵ**���Ų�"��ݼ� A ��������ݼ� B ������"���ȴ���־�� paste �¼��� `types/files/items`�����¼��ɷ�������Ϊ�� = �����Ԥ���ˣ����Ǵ��� bug��sync `event.clipboardData` �� async `navigator.clipboard.read()` ����������ǰ�������ļ��б����� Ctrl+V�����������ƹ����ı�������ͼ�����ݣ��� Ctrl+Shift+V ���¼�ʱ�������� API ��ϲ��ܸ���ȫ���������� #61����

### 63. tldraw `editor.getShape(undefined)` ֱ���� TypeError����ѡ id �����пպ��ٴ�

- **��ǩ**��`tldraw` `getShape` `undefined` `TypeError` `��ѡprops` `arti` `canvas`
- **��Ŀ**��`D:\project\2026\gitlab\arti`��canvas �鿨���л��
- **����**��`TypeError: Cannot read properties of undefined (reading 'id') at Editor.getShape`��React ����߽������
- **����**��tldraw `getShape(shape: TLShapeId | TLShape)` �ڲ�ֱ�Ӷ� `shape.id`���� undefined �����쳣�����Ƿ��� undefined���������� `group.props.sourceShapeId as TLShapeId` ǿת��ֱ�Ӵ��룬����ѡ����/���"����"��������Դ�㿨û�� sourceShapeId��һ���о�ը��
- **�޸�**��`const sourceId = props.sourceShapeId as TLShapeId | undefined; const source = sourceId ? editor.getShape(sourceId) : undefined;`��������"��ѡ shape id"��sourceShapeId��generatedByGroupId �ȣ�ȡֵ�����п��� getShape/getShapePageBounds��`getShapePageBounds(��Чid)` �Բ����ڵ� id ���� null ���ף��� `getShape(undefined)` ���ף�������Ϊ��һ�¡�
- **��ѵ**��tldraw �� `as TLShapeId` ǿת��ѡ props �Ǹ�Σ������ͬһ�������εķ���������`sourceShapeId || isGenerationCard`���ſ�ʱ���������н����õ㶼Ҫ�����пա�

### 64. ChatGPT share 页面对话在 `__reactRouterContext.streamController.enqueue()` 的 turbo-stream 扁平数组里，朴素递归解码爆栈

- **标签**：`chatgpt` `share-page` `turbo-stream` `react-router` `解码` `RecursionError` `提取对话`
- **现象**：从 ChatGPT 分享页 HTML（约 550KB、全文仅 10 余行超长行）提取对话数据，搜不到 `__remixContext` / `mapping` / `content_type` / `parts` 等旧版关键字；真实数据在 `<script>window.__reactRouterContext.streamController.enqueue("...")` 内，是 JS 转义字符串包裹的 turbo-stream 扁平 JSON 数组（对象写作 `{"_N":M}` 索引对、数组元素为索引、`-5`=null 等负数特殊常量）。写朴素递归还原对象图时 `RecursionError: maximum recursion depth exceeded`。
- **根因**：扁平数组对重复值去重（同一索引被大量引用）且存在循环/深层引用（如 `["P",1159]` promise 包装），无备忘录的递归无限深入。
- **修复**：
  1. 反转义一步到位：`json.loads('"' + raw + '"')` 解 JS 字符串，再 `json.loads` 得扁平数组
  2. 解码器带 `memo = {}`：遇 dict/list 先 `memo[idx] = out` 再填充子项，循环引用自然闭环；`sys.setrecursionlimit(100000)` 兜底
  3. 负数常量表：-1 hole / -2 NaN / -3 -Inf / -4 -0 / -5 null / -6 +Inf / -7 undefined
  4. 取值路径：`root → loaderData → routes/share.$shareId.($action) → serverResponse → data → linear_conversation`，节点结构 `{id, message:{author.role, content:{content_type, parts|text|thoughts}}, parent, children}`
- **验证**：15 个消息节点全部还原，用户提问与 6737 字符回答完整提取。
- **教训**：① React Router v7 / Remix single-fetch 的 turbo-stream 扁平格式解码必须备忘录 + 循环引用安全，不能朴素递归；② Grep 工具搜超长单行文件会报 `Ripgrep JSON record exceeded 65536 bytes`，改用 PowerShell `IndexOf` 定位；③ PowerShell 输出 UTF-8 中文前必须 `[Console]::OutputEncoding = [Text.Encoding]::UTF8`，否则 pageTitle 等显示为问号乱码。
### 65. Chromium "Paste and Match Style" 走独立链路 `PasteMode::kPlainTextOnly`，Ctrl+Shift+V 必须在 keydown 阶段截断为自定义命令

- **标签**：`chrome` `chromium` `ctrl+shift+v` `paste` `kPlainTextOnly` `clipboard` `画布` `arti` `智能粘贴`
- **现象**：画布需要"Ctrl+V 普通粘贴 / Ctrl+Shift+V 粘贴+附加动作"。实测（#62）Ctrl+Shift+V 的 paste 事件数据全空，最初的"paste 事件里读 clipboardData"方案在该快捷键下必然失败。
- **根因**：Chromium 源码层确认——普通 Paste 与 "Paste and Match Style"（Ctrl+Shift+V）是两条不同路径，后者明确使用 `PasteMode::kPlainTextOnly`，在构造 DataTransfer **之前**就完成格式裁剪。不是页面代码拿晚了，是事件数据天生没有。
- **修复**：Ctrl+Shift+V 不再当 paste 处理，而是画布自定义命令（Smart Paste）：① window keydown **capture 阶段**判定组合键（`ctrl/meta+shift+!alt+v`、守卫 `isEditableElement` + 画布区域），命中即 `preventDefault + stopPropagation + stopImmediatePropagation` 吃掉快捷键；② 在用户手势上下文里直接 `navigator.clipboard.read()` 读图像 → 素材卡 + 生成器卡连线；③ 纯文本剪贴板退化为普通文本卡；④ Explorer 文件列表（CF_HDROP）Web 平台不可达，提示改用 Ctrl+V。Ctrl+V 保持走 paste 事件 `clipboardData.files`（成本最低的天然路径）。不需要任何设置开关。
- **验证**：tsc + ESLint 通过；钉钉/微信截图、浏览器 Copy Image 走 `clipboard.read()` 通道（与 #62 已验证通道相同）；Explorer 文件 + Ctrl+Shift+V 明确标记为 Web Platform Unsupported，彻底解决需 Chrome Extension + Native Messaging + Windows helper（`GetClipboardData(CF_HDROP)` / `DragQueryFileW`），且 Native Messaging 单条消息上限 1MB，大文件应由 native host 直接传 OSS 只回传 assetId/URL。
- **教训**：① 快捷键增强类需求，先查清浏览器对该组合键的**默认行为链路**（源码常量如 `PasteMode::kPlainTextOnly`），再决定是"扩展 paste 事件"还是"keydown 截断为命令"；② keydown 里 `preventDefault` 后 `navigator.clipboard.read()` 仍可用（transient user activation 足够）；③ 网页能力边界（CF_HDROP 文件列表）不要硬绕，明确标 unsupported 或走 native bridge，避免无效 hack。

### 66. 画布切换不取消防抖保存定时器 → 旧 canvas_uid 闭包把新画布内容写进旧画布（跨画布数据污染）

- **标签**：`arti` `canvas` `数据污染` `防抖` `useCallback 闭包` `activeCanvasId` `document/save` `竞态`
- **现象**：部分用户画布出现"莫名其妙的数据"（其他画布的内容混入/内容被清空），基于污染快照跑生成结果离谱；开发者本地（少切换、常硬刷新）无法复现。
- **根因**：`scheduleCanvasSave` 300ms 防抖定时器闭包绑定切换前的 `activeCanvasId`；`openCanvas`/`handleCreateCanvas` 切换画布时**不清理保存定时器与在途/排队标记**（只有组件卸载和 409 冲突路径清理）。切换后定时器触发，`persistCanvasSnapshot` 用旧 `canvas_uid` + 已被 restore 覆盖的 `canvasVersionRef`（新画布版本号）把**新画布内容（或新建画布的空文档）** POST 到 `/canvas/document/save` → 版本号恰好通过校验时静默覆盖。同链路 `.then` 还会把旧画布 version 写进当前 `canvasVersionRef`，污染新画布后续保存。
- **修复**：三层防御——① `persistCanvasSnapshot` 入口加 `activeCanvasId !== activeCanvasIdRef.current` 过期闭包守卫（作废旧定时器/保存链回调）；② 保存 `.then` 仅在 `activeCanvasIdRef.current === activeCanvasId` 时更新 `canvasVersionRef`；③ `openCanvas` 与 `handleCreateCanvas` 入口重置保存状态（clearTimeout + `saveQueuedRef/saveInFlightRef/savePromiseRef` 清空）。
- **验证**：tsc + ESLint 通过；对照佐证——运行轮询 `watchCanvasRuns` 早有同款守卫（回调里 `canvasId !== activeCanvasIdRef.current` 即丢弃），唯独保存链路漏了。
- **教训**：① SPA 内多文档切换场景，**所有按文档 id 闭包绑定的异步回调（防抖/轮询/保存链）在切换点必须显式失效**，不能只靠 useCallback deps 更新（已挂起的定时器仍持旧闭包）；② 写操作回调用"闭包 id vs ref 当前 id"做双重校验是兜底模式；③ "A 用户正常 B 用户异常"类问题优先怀疑**操作路径差异**（切换频率/刷新习惯）触发的竞态，而非数据本身。

### 67. `pnpm dev -- --port 3013` 的 `--` 被原样透传给 vite，端口参数失效（退回配置默认端口）

- **标签**：`pnpm` `vite` `port` `参数透传` `windows` `arti` `dev-server`
- **现象**：要重启 arti 画布 dev 到 3013，执行 `pnpm dev -- --port 3013` 后 vite 日志显示命令行为 `vite "--" "--port" "3013"`，服务器起在 `vite.config.ts` 配置的默认 3011 上，3013 无监听。
- **根因**：pnpm run 不需要 npm 风格的 `--` 分隔符；多写的 `--` 被当作字面参数传给 vite，vite 无法解析 `"--"` 后续参数，静默回退配置文件端口（且 `strictPort` 未开时不报错）。
- **修复**：直接 `pnpm dev --port 3013`（pnpm 会把脚本名后的参数原样转发给脚本）。另外 Windows 上 `Start-Process -FilePath "pnpm"` 起不来（pnpm 是 .cmd shim），要用 `Start-Process cmd.exe -ArgumentList '/c','pnpm dev --port 3013 > log 2>&1' -WorkingDirectory <proj> -WindowStyle Hidden`。
- **验证**：`Get-NetTCPConnection -LocalPort 3013 -State Listen` 确认监听 PID；日志 `vite-dev.log` 显示 `Local: http://localhost:3013/`。
- **教训**：① pnpm 传参不需要 `--`，npm 习惯带过来会踩坑；② vite 起在"错误的默认端口"时先看命令行参数是否真的生效（日志第一行 `$ vite ...` 会原样回显参数）；③ Windows 启后台 dev 一律走 `cmd /c + 重定向日志`，既能读启动日志又避免 shim 解析失败。

### 68. 画布尺寸类改动被误判"没生效"：屏幕像素 = 画布单位 × 缩放，先反推缩放再排查代码

- **标签**：`arti` `canvas` `tldraw` `zoom` `尺寸` `误判` `验证方法`
- **现象**：把生成器卡结果区展示尺寸改为基准换算（16:9 → 683×384 画布单位）后，用户截图反馈"修改没生效，16:9 结果区明显过大"——截图中结果区约 990×555 屏幕像素，看似远大于 683×384。
- **根因**：tldraw 画布内容随相机缩放渲染，**屏幕像素 = 画布单位 × 缩放比例**。用户当时在 ~145% 缩放下查看：683×384 × 1.45 ≈ 990×557，与截图完全吻合——修改其实已经生效，是缩放造成的视觉误判。
- **修复/排查方法**：遇到"尺寸改动没生效/过大"反馈，先别怀疑代码，用截图反推：① 量结果区/卡片的屏幕像素，除以预期画布单位得缩放（宽、高两个方向算出的缩放一致即可确认是缩放显示问题）；② 用已知字号做锚点佐证（如工具栏 13px、提示词 16px 的字宽反推缩放）；③ 让用户把右下角缩放重置到 100% 再验证，100% 下 1 画布单位 = 1 屏幕像素。
- **验证**：用户确认 100% 缩放下 16:9=683×384、1:1=512×512 尺寸正确，无需改代码。
- **教训**：① 画布（tldraw/Konva 类）尺寸需求的提出与验收都必须带上缩放比例，以 100% 为准；② 截图里缩放指示器常被裁掉/截不到，用"字号锚点"反推最可靠；③ 等面积换算出的 683×384 这类尺寸，在 1.45 缩放下≈990×557，视觉上和"没生效的大尺寸"几乎一样，极易误判。

### 69. 改了代码里的默认值但行为没变：per-canvas localStorage 设置（canvas-settings:<id>）覆盖代码默认值

- **标签**：`arti` `canvas` `localStorage` `设置持久化` `默认值覆盖` `canvas-settings` `误判`
- **现象**：把画布默认节点尺寸常量 160→350 后，用户通过底部工具栏新建的素材卡/生成占位卡仍是 ~240，疑似改动没生效。
- **根因**：画布设置按画布持久化在 localStorage（`canvas-settings:<canvasId>`），加载时 `{...DEFAULT_CANVAS_SETTINGS, ...saved}` 合并——saved 里任何字段都覆盖代码默认值，新常量只在"无持久化设置"时生效。该画布此前在设置弹窗保存过 defaultNodeWidth/Height=240。**关键推理**：素材卡创建直接取 `settings.defaultNodeWidth`（page.tsx:8093，无 max(240,...) 下限），卡片是 240 即可反推生效设置值就是 240——而非 bundle 未更新（旧 bundle 会是 160）；生成占位卡 `max(240, 240)=240` 同样吻合。
- **修复**：① 画布设置弹窗把默认节点宽/高改回目标值（推荐，只影响该画布）；② 或 F12 控制台 `[...Object.keys(localStorage)].filter(k=>k.startsWith('canvas-settings:')).forEach(k=>localStorage.removeItem(k))` 后硬刷新。
- **验证**：改设置后新建卡片即为新默认尺寸（素材卡 350×350、生成占位卡 max(240,350)=350×350）。
- **教训**：① 凡"改了代码里的默认值但行为没变"，先查**持久化层**（localStorage / 服务端配置 / 文档内已存数据）是否覆盖：代码默认值只影响"无覆盖"的场景；② 排查时找一条"无下限/无兜底"的路径做反推锚点（素材卡 = 纯 defaultNodeWidth），能立刻区分"bundle 旧"与"设置覆盖"；③ 画布文档本身也持久化 shape 尺寸——旧卡永远保持创建时尺寸，验证默认尺寸必须**新建**卡片。

### 70. 画布 100% 缩放下截图量尺寸仍偏大：Windows 显示缩放（devicePixelRatio）让截图像素 = CSS 像素 × DPR

- **标签**：`windows` `devicePixelRatio` `截图测量` `显示缩放` `尺寸误判` `arti` `canvas`
- **项目**：`D:\project\2026\gitlab\arti`（canvas 卡片尺寸验收）
- **现象**：画布缩放已确认 100%，新建的待生成组（逻辑尺寸 350×350）在用户截图中量出约 517~520px，反馈"默认尺寸还是没生效、大于 500"。
- **根因**：Windows 显示缩放 150%（`window.devicePixelRatio = 1.5`）下，截图（Win+Shift+S）捕获的是**物理像素**：截图像素 = 画布单位 × 画布缩放 × devicePixelRatio。350 × 1.0 × 1.5 = 525 ≈ 量测值；截图中 13px 占位文字量出约 19.5px 高同样吻合。画布 100% 缩放只保证 1 画布单位 = 1 CSS 像素，不保证 1 CSS 像素 = 1 物理（截图）像素。
- **修复/排查方法**：不改代码。验收尺寸前先在页面 Console 查 `window.devicePixelRatio`，>1 时截图量测值必须除以 DPR 再和逻辑尺寸对比；或用屏幕对照法（同屏并排放两张已知逻辑尺寸的卡直接比大小）。
- **验证**：用户确认 `devicePixelRatio` 返回 1.5，350×1.5=525 与截图 517~520 完全吻合，350 设置实际已全链路生效。
- **教训**：① "尺寸没生效"类反馈的完整换算链是 **画布单位 × 画布缩放（#68）× devicePixelRatio（本条）**，两层缩放都排除后才轮到怀疑代码；② 让用户报尺寸时一律同时要求 `window.devicePixelRatio` 和画布缩放两个数；③ 字号锚点反推法对 DPR 同样有效（13px 文字量出 ~19.5px 即 DPR=1.5）；④ 设置类钳制联动也要留意——minNodeSize=512 会把 defaultNodeWidth 输入的 350 静默钳回 512（`getBoundedNumber(350, minNodeSize, 2000)`），排查设置问题时先把设置面板所有联动项一起看。

### 71. PowerShell 5.1 导出 git 文件内容：`git show > file` 双重破坏（UTF-16LE + GBK 解码乱码）

- **标签**：`powershell` `git` `encoding` `utf-8` `gbk` `乱码` `windows`
- **现象**：在 PowerShell 5.1 中执行 `git show branch:path > file.tsx` 导出文件后，Read 工具报 "Cannot read binary file"；改用 `Out-File -Encoding utf8` 后文件能读，但中文全部变成 `鍒嗙粍` 这类乱码（mojibake）。
- **根因**：两层破坏叠加：① PS 5.1 的 `>` 重定向默认写 UTF-16LE，被 Read 工具判为二进制；② 更隐蔽的是原生命令（git）的 stdout 进入 PowerShell 管道时按 `[Console]::OutputEncoding`（中文 Windows 默认 GBK/936）解码，git 输出的 UTF-8 字节被 GBK 误解码成乱码字符串，之后无论用什么编码写文件都无法挽回。
- **修复**：用 `cmd /c "git show branch:path > \"file\" 2>nul"` —— cmd 的重定向不做编码转换，git 原始字节（UTF-8）原样落盘。或在 PowerShell 中先 `[Console]::OutputEncoding = [Text.Encoding]::UTF8` 再管道导出。
- **验证**：cmd 导出后 Read 工具正常显示中文；文件字节数与 git blob 原始大小一致（UTF-8 无 BOM）。
- **教训**：① Windows 中文系统上 PowerShell 管道接原生命令输出 = 默认 GBK 解码，凡涉及非 ASCII 内容（中文注释、i18n 字符串）必须用 cmd /c 直通或先改 OutputEncoding；② `Get-Content`/`Select-String` 读 UTF-8 无 BOM 文件同样按 GBK 解码，行数统计都可能失真，校验文件用 `[IO.File]::ReadAllLines` + 显式 UTF8；③ 纯 ASCII 文件不受此坑影响；④ 就地修改含中文文件同样中招——`(Get-Content -Raw) -replace ... | Set-Content -Encoding UTF8` 会把中文注释替换成乱码并吞掉换行（2026-09-09 在 arti CanvasImageWorkflowActions.tsx 实操翻车），文件内容修改一律用专用 edit/write 工具，禁用 PowerShell 文本处理管线。
### 72. arti 重启 3013 dev server 后“修改没生效”：`pnpm dev` 默认起在 3011，3013 必须显式 `--port 3013`

- **标签**：`arti` `vite` `dev-server` `port` `3013` `restart` `windows`
- **项目**：`D:\project\2026\gitlab\arti`
- **现象**：杀掉旧的 3013 vite 进程后用 `pnpm dev` 重启，3013 一直无监听，用户硬刷新 3013 看到的还是旧页面（“修改没生效”）。
- **根因**：arti 的 `pnpm dev` 脚本不带端口参数，vite 默认起在 **3011**；用户日常的 3013 是当初用 `pnpm dev --port 3013` 显式指定的（旧进程 CommandLine 可见 `--port 3013`）。误起在 3011 时 3013 无服务，浏览器可能命中旧缓存/旧 tab。
- **修复**：重启 3013 的正确命令是 `pnpm dev --port 3013`（或用户自己的启动方式）；后台拉起：`Start-Process cmd -ArgumentList '/c','pnpm dev --port 3013 > log 2>&1' -WindowStyle Hidden`，再用 `Get-NetTCPConnection -LocalPort 3013 -State Listen` 验证。
- **验证**：PID 4668 监听 3013，日志确认 VITE ready。
- **教训**：① 替用户重启 dev server 前先查旧进程 CommandLine 的完整参数（`Get-CimInstance Win32_Process`），端口/模式参数一个都不能丢；② “修改没生效”先确认浏览器连的端口确实跑着新进程（端口无监听时浏览器可能静默用缓存）；③ Start-Process 直接调 `pnpm`（无 .cmd 后缀）会静默失败，一律走 `cmd /c`。

### 73. arti 本地代理 OSS 上传偶发 500：dev server（Node 进程）间歇性 DNS 解析失败，查 vite 日志定位

- **标签**：`arti` `vite` `proxy` `oss-upload` `dns` `ENOTFOUND` `500` `windows` `network`
- **项目**：`D:\project\2026\gitlab\arti`
- **现象**：画布编辑保存时浏览器控制台报 `PUT http://localhost:3013/oss-upload/<host>/<path>?Expires=...&Signature=... 500 (Internal Server Error)`，图片保存失败；同一签名 URL 用 PowerShell 直连 OSS 正常（403/200 都有响应），浏览器加载图片也正常。
- **根因**：`/oss-upload` 是 vite http-proxy 转发到 OSS 的本地代理。**dev server 的 Node 进程间歇性 `getaddrinfo ENOTFOUND caikuai-tucool.oss-cn-beijing.aliyuncs.com`**（VPN/DNS 波动），http-proxy 上游连接失败一律回 500。vite 日志（后台启动时重定向的 log 文件）里有明确记录：`[vite] http proxy error: <path>` + `Error: getaddrinfo ENOTFOUND ...`。与请求体大小、签名是否过期无关（DNS 失败发生在发字节之前）；浏览器/PowerShell 走的是系统 DNS，所以其它途径访问同域名完全正常，容易误判成代码 bug。
- **修复**：应用层对 OSS PUT 做有限重试（网络错误/5xx 重试 2 次、400ms 递增退避，签名类 4xx 不重试，重试总时长远小于签名有效期）——已在 `page.tsx uploadCanvasMedia` 落地。环境侧若频繁复现：查 VPN/代理切换或换 DNS。
- **排查方法**：① 先翻 dev server 日志找 `http proxy error` 的真实 Error（500 只是代理的表象）；② `node -e "require('dns').lookup('<host>',(e,a)=>console.log(e||a))"` 多次验证 Node 侧 DNS；③ 无签名探针 PUT（小 body）拿到 OSS 真实 403 = 代理链路本身正常。
- **教训**：① 本地代理链路的 5xx 不要只盯浏览器控制台，dev server 日志才有上游真实错误；② "Node 进程 DNS 失败但系统其它程序正常" 在 Windows + VPN 环境下很常见，别把环境锅当代码 bug 排；③ 经代理的上传/下载类调用，凡是网络错误/5xx 都应默认带有限重试。

### 74. opencode bash 工具中 Start-Process 后台启动进程：报 "Unknown: ChildProcess.kill" 但进程实际存活

- **标签**：`opencode` `start-process` `后台进程` `childprocess-kill` `windows` `vite`
- **现象**：在 opencode bash 工具（PowerShell 5.1）里用 `Start-Process node ... -WindowStyle Hidden -RedirectStandardOutput/Error` 后台拉起 vite dev server，工具调用返回 `Unknown: ChildProcess.kill (...)`，看似启动失败；但随后单独查询端口，进程实际在监听、日志正常（VITE ready）。
- **根因**：bash 工具在命令结束时尝试清理其子进程树并把清理动作报告为错误；Start-Process 启动的独立进程已脱离调用方，实际幸存。该报错不等于启动失败。
- **修复**：启动与验证分两次工具调用——第一次只做 Start-Process（无视 ChildProcess.kill 报错），第二次用 `Get-NetTCPConnection -LocalPort <port> -State Listen` + `Invoke-WebRequest` 验证。避免在同一条命令里 Start-Process 后紧跟长 Start-Sleep 再读日志。
- **验证**：2026-09-10 aigc_design_canvas 项目 3013 端口 vite HTTP 200，进程独立于 shell 存活。
- **教训**：① 该工具环境下"报错文本"和"实际失败"要分开确认，以端口/HTTP 探测为准；② 后台启动一律 `Start-Process ... -WindowStyle Hidden` + 日志重定向，验证放下一轮调用。

### 75. tldraw 画布 HTMLContainer 内 video controls 点不动 + shape util 修改后 HMR"不生效"假象

- **标签**：`tldraw` `canvas` `video` `controls` `setPointerCapture` `pointer-events` `hmr` `fast-refresh` `arti-aigc`
- **项目**：`D:\project\2026\gitlab\aigc_design_canvas`（TuCool 画布，tldraw v5.3.1，React 19）
- **现象**：生成器卡（CanvasGroupShapeUtil）结果区的 `<video controls>` 播放/进度/音量/全屏按钮全部点不动；但上传的视频素材卡（CanvasNodeShapeUtil）的 video controls 可以正常播放。加了 React `stopPropagation` 修复后用户测试"仍然不动"。
- **根因（两层）**：
  1. **事件层**：tldraw 容器的 `onPointerDown`（React 合成事件）会 `setPointerCapture` 到容器并进入选择/拖拽手势；HTMLContainer 内裸 video 的 click 序列被夺走，controls 永不响应。仅 `stopPropagation` 不够，必须把指针捕获到 video 自身。
  2. **HMR 假象层**：shape util 文件含 class 导出（Fast Refresh 不兼容），vite 只推 `hmr update`（局部替换）而**没有 `page reload`**——tldraw editor 实例持有旧 ShapeUtil 类，修复代码根本没在跑，造成"修了也没用"的假象。vite 日志里找 `page reload` 才能确认整页刷新。
- **修复（复刻素材卡已验证配方，缺一不可）**：
  ```tsx
  onPointerDown={(e) => {
    editor.markEventAsHandled(e);          // tldraw 容器处理器首行检查此标记
    e.stopPropagation();
    e.currentTarget.setPointerCapture(e.pointerId);  // 关键：click 稳定派发到 video
    editor.run(() => editor.setSelectedShapes([shape.id]), { history: 'ignore' });  // 保持点选卡片行为
  }}
  onClick/onPointerUp/onPointerMove/onPointerCancel={(e) => e.stopPropagation()}
  ```
  SCSS 给媒体元素显式 `pointer-events: auto`。
- **HMR 假象排查法**：① 看 vite 日志是 `hmr update` 还是 `page reload`——class ShapeUtil 变更必须硬刷新（Ctrl+Shift+R）才会重建 editor；② 验证 dev server 模块是否含新代码时，搜**本次新增的独特字符串**（如注释文字），别搜文件里本来就有的标记（曾用 `markEventAsHandled` 计数验证，原文件已有 9 处，白高兴一场）；③ 改 canvas 交互先确认浏览器跑新代码，再怀疑事件模型；④ 临时加 `data-xxx` 属性让用户在 devtools 确认新代码已加载，验证后再删掉。
- **验证**：`data-video-fix` 标记确认新代码加载后，controls 全部可点；提交 `eacccff`。

### 75. dsh（DeepSeek Harness）升级后无法创建新对话：用户层 settings.yaml 引用的 app 目录 ID 被改名/删除，且校验是延迟的

- **标签**：`dsh` `deepseek-harness` `升级` `settings.yaml` `agent-presets` `兼容性` `延迟校验` `配置迁移`
- **现象**：`npm install -g @deepseek-ai/dsh@latest` 从 0.1.1-rc.2 升到 0.1.5-rc.1 后，Web UI 无法创建新对话。启动**无任何报错**、端口正常、页面 200、stderr 干净；只有实际创建会话时才失败。
- **根因**（三层叠加）：
  1. **升级不迁移用户层配置**：app 代码在 npm 全局目录，用户配置在 `$DSH_HOME/settings.yaml`（`C:\Users\EDY\.dsh\settings.yaml`），npm 升级只换代码、永不触碰用户配置。用户配置里引用的是 app 随附目录的 ID（preset id、permission preset id、协议名、模型 id 等），app 侧改名/删除后引用即断。
  2. **预设目录变更**：0.1.1 随附 presets 为 `code/cordis/minimal/standard`，0.1.5 变为 `cordis/minimal/ptc/standard`——`code` 被删。旧 `code/preset.yml` 的显示名是「PTC 模式」，其真正继任者是 **`ptc`**（不是名字更像的 `standard`）。用户 settings.yaml 里 `agent-presets.default: code` 因此失效。
  3. **延迟校验（lazy validation）**：settings 加载时只做 schema 形状校验（`default: code` 是合法字符串，照常通过），目录 ID 的解析推迟到**首次使用**（创建会话时 `presets.resolve()` 才报 `agent-preset/not-found`）。这是 dsh 的既定设计（模型配置同理："无法解析的模型保留在可编辑配置中，直接请求时才失败"）。所以启动日志干净 ≠ 配置有效。
- **修复**：`settings.yaml` 中 `agent-presets.default: code` → `ptc`。settings 经 settings seam 每次操作热读取，改完**无需重启**即生效。
- **排查方法（可复用，无浏览器自动化也能全链路验证 dsh）**：
  1. 新版 Web UI 有 process-token 认证：从启动 stdout 拿 `http://127.0.0.1:3080/?token=xxx`（token 每次重启都变）；`curl -c cookies.txt "…/?token=xxx"`（303 + set-cookie）换 cookie，之后 `curl -b cookies.txt` 访问 API。不带 cookie 的 API 请求一律 401。
  2. RPC 协议：`POST /api/<namespace>/<method>`，body 为 `{"type":"client-request","rpcId":"t1","method":"<ns>/<method>","payload":{"args":{…}}}`；session 类方法的参数还要再包一层 `{"args":{"request":{…}}}`。
  3. 复现 UI 报错：`session/create`（参数名是 `agentPreset` 不是 `presetId`，传错会静默走配置默认值）；验证模型配置：`session/modelCatalog`（列出全部 provider/模型/effort）、`session/selectModel`（实测某个 provider+model+effort 能否解析）。
  4. 比对新旧版本的目录内容：`npm view @deepseek-ai/dsh@<旧版本> dist.tarball` 下载旧 tarball 解开对比（旧版随附目录在 `package/config/agent-presets/`，新版移到了依赖包 `dsh-agent-presets/presets/`）。
- **dsh 升级后核对清单（每次升级必做）**：
  1. `agent-presets.default` 的 id 在新版 presets 目录里存在（看显示名找继任者，别按 id 字面猜）
  2. `permission.defaultPreset` 仍是合法 preset（当前：`danger-full-access` 等）
  3. `agent-default-model` 的 provider/model/reasoningEffort 用 `session/selectModel` 实测能解析
  4. `llm-pi-ai` 各字段仍合法：`api`（`openai-completions` 等）、`compat.thinkingFormat`（openai/deepseek/openrouter/together/baseten/zai/qwen/chat-template）、`input: [text, image]`、`apiKeyEnv` 对应凭据存在
  5. `ui-theme.preference`（light/dark/system）、`ui-conversation.busyEnter`（queue/steer）等枚举值未变
  6. 最后用 `session/create` 实测一次创建会话（这是 UI"新建对话"的真实路径）
- **验证**：2026-09-10 修为 `ptc` 后，`session/create` 返回 `agentPreset: "ptc"` 成功；`session/selectModel` 对 `hungry/glm-5.3-flash/max`（配置默认）和 `hungry/gpt-5.6-luna/max` 均解析成功；modelCatalog 列出 hungry 全部 11 个模型无错误。
- **教训**：① **升级 ≠ 迁移**：凡是"用户配置引用 app 内置目录 ID"的架构（dsh、Claude Code 等），app 升级改名/删除目录项都会静默破坏用户配置，升级后必须逐项核对引用；② **启动无报错不代表配置有效**——dsh 是延迟校验，关键路径（创建会话、选模型）必须实测；③ 找改名继任者要看**显示名/描述**（`code` 显示名「PTC 模式」→ 新 `ptc`），按 id 字面相似度猜（code→standard）会改错用户意图；④ 官方 README 明示 developer preview 阶段 "THERE WILL BE COMPATIBILITY-BREAKING CHANGES"，每次升级都按清单过一遍。

### 76. Vitest 动态 import 重组件（拉 tldraw 运行时）导致测试超时 30s+，改用「静态 import + 全量 vi.mock」或 readFileSync 源码契约

- **标签**：`vitest` `tldraw` `动态import` `超时` `vi.mock` `readFileSync` `源码契约` `jsdom`
- **现象**：在 vitest 测试里 `await import('@/views/canvas/_components/CanvasImageEditCard/CanvasImageEditCard')` 想拿一个常量，单个用例跑到 17974ms 超时（默认 15s）；同一文件多个用例各自 `await import` 同一模块，前几个用例全部超时、后面的反而秒过（模块缓存生效后）。整个文件耗时 80s+。
- **根因**：目标组件 import 链拉起 tldraw 真实模块（加载需 30s+）+ 整个页面运行时。vitest 每个 `await import` 在没有 mock 时都会走真实解析，首个用例承担全部加载成本就超时；后续用例命中模块缓存才快。另外 jsdom 未实现 `CSS.supports`，真实 tldraw 模块加载期直接调用会抛错。
- **修复（按被测目标二选一）**：
  1. **只测常量/字符串/正则锚点** → 不 import 组件，用 `readFileSync(resolve(process.cwd(), path), 'utf8')` 读源码做契约断言（先例 `src/components/WorkflowImageEditor/__test__/native-contract.test.ts` 的 `readSource` 模式）。注意 Windows 下 `.replace(/\r\n/g, '\n')` 归一化换行。
  2. **要测导出的函数行为** → 文件顶部**静态 import** + `vi.mock('tldraw', () => ({...}))` 全量桩（不用 `importOriginal`，那还是会加载真实模块 30s+）。桩清单按被测组件实际用到的导出给：`BaseBoxShapeUtil`/`HTMLContainer`/`Rectangle2d`/`Geometry2d`/`T`（Proxy 链式 validator）/`useEditor`/`useValue`，行为桩（如 `getArrowBindings`）用 `vi.hoisted` 的表驱动。jsdom 缺 `CSS.supports` 时在 mock 工厂里先补 `globalScope.CSS.supports = () => false`。静态 import 在 collect 阶段加载一次，25 个用例总共 7ms。
- **RTL 查询配套坑（同一次回归套件踩的）**：① antd 图标自带 `aria-label`（如 `edit`）会并入宿主按钮可访问名（`getByRole('button', { name: '图像编辑' })` 找不到，真实名是 `edit 图像编辑`）→ 用 `{ name: /图像编辑/ }` 正则匹配；② 自定义 Select 的 toggle 按钮和 listbox 容器常共享同一 `aria-label`，`getByLabelText` 命中多元素 → 用 `getByRole('button', { name: ... })` 锁定 toggle；③ 组件有「选中才显示」的 chrome 隐藏逻辑（如画布生成器卡 `isGenerationChromeHidden`）时，mock editor 的 `getSelectedShapeIds` 必须包含该卡片 id，否则渲染返回 null。
- **教训**：vitest 里**禁止对拉 tldraw 运行时的组件做动态 import**；能 readFileSync 锚定的就不加载组件，必须加载的就静态 import + 全量 mock，不要 `importOriginal`。
- **验证**：aigc_design_canvas 画布回归套件（`src/views/canvas/__test__/canvas-regression/`）70 用例总耗时 4.4s（改造前单文件 80s+ 且 3 个超时）。

### 77. 防抖自动保存被打成秒级高频风暴：「store 监听→防抖→POST」链路必须加拖尾节流 + 序列化内容去重双保险

- **标签**：`debounce` `autosave` `save-storm` `高频请求` `tldraw` `store-listen` `aigc_design_canvas` `防御性设计`
- **项目**：`D:\project\2026\gitlab\aigc_design_canvas`（画布 `/canvas/document/save`）
- **现象**：Network 面板 1088/1107 个请求全是 document/save，连续无间隔；用户未做任何编辑也照刷。
- **根因（架构层）**：保存链路是「tldraw store 监听（任何 document 变更）→ 300ms 防抖 → 无条件 POST」。画布内写入方极多（运行轮询回填、面板字段回写、尺寸 ResizeObserver 回写、连线克隆、编辑卡 autosave），**只要任一写入方产生非幂等/周期性变更**（如轮询里 `JSON.stringify(outputs)` 每次不同、卡住的 run 永远轮询），防抖就只能整形不能限量，保存被打成连发。逐个写入方排查「是否幂等」不可维护——必须假设写入方会异常。
- **修复（两层防御，写入方异常也能止血）**：
  1. **拖尾节流**：`scheduleCanvasSave` 调度延迟 = `Math.max(300, MIN_INTERVAL - (now - lastPostStartedAt))`（MIN_INTERVAL=3000ms）。正常编辑距上次保存远超阈值 → 行为与纯 300ms 防抖一致；异常循环下保存频率封顶 1 次/3s。
  2. **内容去重**：`persistCanvasSnapshot` 发 POST 前 `JSON.stringify({document, viewport})` 与上次成功持久化的快照比较，一致直接跳过并返回当前版本（运行前钉快照语义不受影响——版本对应的正是相同内容）。
  3. **去重基线是单画布状态**：切换/新建画布必须重置（否则新画布内容与旧画布序列化恰好一致时首次真实保存被误跳过）。
- **教训**：① 「防抖」只整形不限量，凡是「监听→防抖→网络请求」链路都要问一句：源头发疯了怎么办？答案=拖尾节流（限频）+ 内容指纹去重（免发）；② 内容指纹跳过的返回值要想清楚调用方语义（此处钉快照需要的是「包含该内容的版本号」，指纹一致时当前版本即答案）；③ 回归锚点用源码契约：常量名/比较表达式/重置点三件套，防后续重构把防御删掉。
- **验证**：回归 102/102（新增 3 条契约断言）；tsc/eslint 全绿；dev server 重启后模块已含新代码。

### 78. curl/探针验证 vite dev server 模块内容时：esbuild transform 会把单引号字符串改写成双引号，锚点必须兼容两种引号

- **标签**：`vite` `esbuild` `transform` `探针` `引号` `假阴性` `aigc_design_canvas`
- **现象**：源码刚改完（如 `editorLayout.editor.mode === 'outpaint' ? 'crop' : ...`），用 `Invoke-WebRequest .../page.tsx` + `-match "outpaint'\s*\?\s*'crop'"` 验证 dev server 是否吐新代码，返回 False，疑似「模块没更新/缓存损坏」；实际模块已是新代码——esbuild transform 把字符串字面量统一转成了**双引号**（`"outpaint" ? "crop"`）。
- **修复/口径**：验证 dev server 输出的锚点遵守 #49「ASCII 锚点」原则之外，还要**引号中立**：匹配标识符/注释/结构（如 `maskSessionProps`、`getCanvasImageEditToolbarTools`），或正则里用 `['"]` 兼容两种引号；不要直接把源码里的单引号片段当锚点。
- **教训**：「dev server 没吐新代码」下结论前，先把响应里目标附近的实际文本打出来看一眼（引号、换行、标识符 rename 都可能与源码不同）；另：PowerShell 里 `node -e` 嵌套引号必坏，复杂探针写临时 `.mjs` 文件再 `node file.mjs`。
- **验证**：改用 `maskSessionProps` 标识符锚点后立刻确认新代码已上线（ternary 确实以双引号形式存在）。

### 79. 「hover 无效果」先分辨「hover 未触发」还是「触发但色号不可感知」：setTimeout 延迟探针 + matches(':hover') + getComputedStyle 一锤定音

- **标签**：`hover` `css` `portal` `探针` `控制台` `matches` `aigc_design_canvas`
- **现象**：画布标记卡词条下拉（body portal、position:fixed），用户报告「鼠标悬到第二项，高亮不跟随、停留在第一项」。第一项保持选中色 `#1e3a5f` 偏亮，第二项看似无任何反应。
- **排查手法**：控制台运行延迟探针（回车后 N 秒内把鼠标悬到目标项上保持不动，避免点击控制台导致鼠标离开）：
  `setTimeout(() => { const opts=[...document.querySelectorAll('[class*=markerTermOption]')]; console.log(JSON.stringify(opts.map(o=>({text:o.textContent.slice(0,6),hover:o.matches(':hover'),bg:getComputedStyle(o).backgroundColor})))) }, 3000)`
  `matches(':hover')` 给出 hit-test 结论，`getComputedStyle` 给出实际生效色——两个维度一次拿全。
- **结论**：第二项 `hover:true` 且 bg=`rgb(21,29,49)`（即设计 hover 色 `#151d31`）——hover 完全正常，只是该色号与下拉底色 `#0f172a` 每通道差仅 6-7，肉眼不可辨；选中色 `#1e3a5f` 明显更亮，视觉上就像「高亮停在第一项」。
- **修复**：提亮 hover 色号（`#151d31`→`#1a2742`，仍弱于选中色），只改 `.markerTermOption:hover` 一处。
- **教训**：① 「样式没生效」下结论前必须区分 **hit-test 失败**（透明层遮挡/事件被吞 → `hover:false`）与 **样式生效但不可感知**（色差太小 → `hover:true` + bg 恰为设计色），两者修复路径完全不同；② 共享 SCSS 里「存在但 Δ<10/通道」的 hover 色等于没有；改色号前先 grep 全仓库该色号，确认其它引用都是静态底色再动（本次其余 3 处 `#151d31` 均为静态底色，未动）；③ 探针需要鼠标留在目标上，点击控制台会移走鼠标——必须用 setTimeout 延迟执行。
- **验证**：画布回归 127/127；git diff 确认仅 2 行实质变更（整文件 CRLF 误报为 #58 幻影，git 已归一化）。

### 80. aigc_design_canvas commitlint：footer/body 每行上限 100 字符，超长整笔提交被拒（lint-staged 全过也没用）

- **标签**：`commitlint` `husky` `commit-msg` `footer-max-line-length` `aigc_design_canvas` `git`
- **现象**：`git commit` 时 lint-staged（prettier/eslint/stylelint）全部通过，但 commit-msg 钩子报 `footer's lines must not be longer than 100 characters [footer-max-line-length]`，整笔提交失败，文件仍留在暂存区。
- **根因**：仓库 commitlint 配置每个 `-m` 段落展开后每行 ≤100 字符（中文每字算 1 字符）；此前笔记写成「body 每行 ≤200」是错的，实测上限 100。
- **修复**：把长 bullet 拆成多条 `-m`，每条控制在 60 字左右，重跑 `git commit` 即可（暂存区不丢，无需重新 add）。
- **教训**：① 写提交信息按「每行 ≤100 字符」预算，中文长句宁多拆一条 `-m`；② commit 失败先分辨是 lint-staged 阶段还是 commit-msg 阶段——前者是代码格式问题，后者是信息格式问题，修法完全不同；③ commit-msg 失败不会动暂存区，直接重写信息重试。
- **验证**：拆行后同批文件提交成功（aigc_design_canvas `8480600`）。

### 81. edit 工具写入后整文件变 CRLF → eslint 全量 `␍` 幻影误报（core.autocrlf=true 掩盖，git diff 看不出来）

- **标签**：`edit工具` `CRLF` `prettier` `␍` `autocrlf` `幻影报错` `Windows`
- **现象**：用 edit 工具改完某文件后，`eslint <file>` 报**从第 1 行起全文件** `Delete ␍`（与 #58 存量 CRLF 文件症状相同），但该文件此前 lint 是干净的、不在 #58 清单里。
- **根因**：edit 工具在本机写回文件时把行尾统一成 CRLF；仓库 `core.autocrlf=true`，`git diff`/`git add` 时 git 自动归一化为 LF，**diff 行数完全正常**，肉眼和 git 都察觉不到；但 prettier 按工作区字节校验，CRLF 即全量幻影报错。
- **判定**（区分「我引入的」vs「#58 存量」）：
  1. `git show HEAD:<file> | 前 N 行` 无 `` `r ``（blob 为 LF）+ 工作区文件含 CRLF + 该文件刚被自己 edit 过 → **自己引入，必须转回 LF**；
  2. blob 本身就是 CRLF → 存量（#58），勿动、勿 `--fix`。
- **修复**：`$t=[IO.File]::ReadAllText($p); $t=$t -replace "`r`n","`n"; [IO.File]::WriteAllText($p,$t,(New-Object System.Text.UTF8Encoding $false))`（无 BOM），再跑 eslint 验证；`warning: LF will be replaced by CRLF` 是 autocrlf 正常提示，blob 仍是 LF，忽略。
- **教训**：本机每次 edit 工具改文件后，若接下来要跑 eslint，先检查行尾；全文件 `␍` 报错且文件不在 #58 清单 → 99% 是本次 edit 引入，转 LF 即可，**绝不** `--fix`（会把整个文件行尾翻动写进暂存，污染 diff）。
- **验证**：2026-09-17 aigc_design_canvas 粘贴透明图修复，edit 后 page.tsx/canvas-source-contract.test.ts 双双全量幻影，转 LF 后 eslint 0、回归 200/200。

### 82. PowerShell 5.1 `Set-Content -Encoding UTF8` 带 BOM → 读取方 `json.loads(utf-8)` 静默失败

- **标签**：`powershell` `utf8` `BOM` `json` `config` `windows`
- **现象**：用 PS 5.1 `Set-Content -Encoding UTF8` 写 JSON 配置文件（如 `%LOCALAPPDATA%\Web2PS\config.json`），读取方 Python `json.loads(path.read_text(encoding="utf-8"))` 报 `Unexpected UTF-8 BOM (decode using utf-8-sig)`；若读取方 try/except 吞异常，配置会被**静默忽略**，表现为「配置写了但不生效」，无任何用户可见报错。
- **根因**：Windows PowerShell 5.1 的 `-Encoding UTF8` 恒写 BOM（PS 7+ 才有 utf8NoBOM）；Python 严格 utf-8 解码拒绝 BOM。
- **修复**：读取方一律用 `utf-8-sig`（有无 BOM 通吃）；或写入方用 `[IO.File]::WriteAllText($p, $text, (New-Object System.Text.UTF8Encoding $false))` 写无 BOM。
- **验证**：web2ps launcher 的 config 读取改 `utf-8-sig` 后，带 BOM 的 config.json 解析正常（launcher.log 无 Config read failed）。

### 83. 本机无 `py` 启动器：依赖 `py -3` 的 .bat 启动脚本直接失败

- **标签**：`python` `py-launcher` `windows` `bat` `venv`
- **现象**：项目 run.bat/test.bat 里 `py -3 -m venv .venv` 报「无法将 py 项识别为 cmdlet」，脚本中断。
- **根因**：本机 Python 3.11.15 非 python.org 安装器装入（无 py.exe 启动器），PATH 里只有 python/pythonw。
- **修复**：手动 `python -m venv .venv` + `.venv\Scripts\python.exe -m pip install -r requirements.txt` 替代；或脚本改用 `python`。跑 pytest 直接 `.venv\Scripts\python.exe -m pytest`。
- **验证**：web2ps-auto-demo 用该方式建环境、起 uvicorn、pytest 2 passed。

### 84. pip 直连 PyPI `getaddrinfo failed`（DNS 解析失败）→ 换清华镜像源立即恢复

- **标签**：`pip` `dns` `network` `mirror` `pypi`
- **现象**：`pip install -r requirements.txt` 报 `NewConnectionError ... Failed to establish a new connection: [Errno 11001] getaddrinfo failed`（pypi.org 解析失败），重试无效；同机其它时段 pip 又正常——间歇性 DNS 故障（与 #38 同一台机器的 DNS 不可靠问题）。
- **修复**：直接换国内镜像源，不要反复重试直连：`python -m pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple`（清华源）。长期方案：`pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple`。
- **验证**：换源后 exit=0，依赖装全，uvicorn 正常起服。
- **关联**：#38（系统 DNS 1.1.1.1/4.2.2.1 不可靠）；凡 DNS 类失败（git/curl/npm/pip）先怀疑本机 DNS，再考虑镜像/hosts 两条路。

### 85. tldraw 5.x 选中状态在 `instance_page_state` record，不在 `instance`（sideEffect 注册错 scope 编译报错）

- **标签**：`tldraw` `sideEffects` `instance_page_state` `selectedShapeIds` `arti-aigc` `canvas`
- **项目**：`D:\project\2026\gitlab\aigc_design_canvas`（tldraw 5.3.1）
- **现象**：`editor.sideEffects.registerAfterChangeHandler('instance', (_prev, next) => next.selectedShapeIds)` 编译报 `Property 'selectedShapeIds' does not exist on type 'TLInstance'`，回调参数退化为 `never`。
- **根因**：tldraw v2+ 起 `selectedShapeIds`/`editingShapeId`/`focusedGroupId`/`brush` 都挂在**每页一条**的 `TLInstancePageState` record 上（scope 名 `'instance_page_state'`）；`TLInstance` 只剩相机/画笔等全局字段。多页场景下选中状态天然按页隔离。
- **修复**：监听选中变化用 `registerAfterChangeHandler('instance_page_state', (prev, next) => ...)`；回调里先 `next.id !== editor.getCurrentPageState().id` 跳过非当前页，再读 `next.selectedShapeIds`。
- **配套用法（连线不参与选中）**：afterChange 里发现 selectedShapeIds 含 arrow 时 `editor.run(() => editor.setSelectedShapes(filtered), { history: 'ignore' })` 二次修正（幂等终止，不死循环）；删除连线由业务侧按 binding 级联，不依赖连线在选区内。
- **验证**：2026-09-21 画布框选修复，tsc 通过；回归 290/290。

### 86. vite/esbuild 探针锚点假阴性（变体）：事件参数被重命名 `event` → `event_0` / `event_1`

- **标签**：`vite` `esbuild` `transform` `探针` `锚点` `参数重命名` `假阴性` `aigc_design_canvas`
- **现象**：源码刚加的 `event.ctrlKey || event.metaKey` 逻辑，用 `Invoke-WebRequest .../XxxShapeUtil.tsx` + `Contains('ctrlKey || event.metaKey')` 验证 dev server 是否吐新代码，返回 False；实际模块已是新代码——esbuild 把函数参数 `event` 重命名为 `event_0`（模块内多处 `event` 参数遮蔽时依次编号 `event_0/event_1`），产物里是 `event_0.ctrlKey || event_0.metaKey`。
- **修复/口径**：dev server 探针锚点遵守 #78（引号中立）之外，还要**参数名中立**——锚点只用属性名/结构片段（如 `ctrlKey`、`metaKey`、`shiftKey ||`），或先 `IndexOf('ctrlKey')` 打印上下文人工确认；不要把源码里 `event.xxx` 字面量当锚点。
- **验证**：改用 `Contains('ctrlKey')` + 上下文打印后确认两个 ShapeUtil 的 Ctrl 加选逻辑均已上线。
- **关联**：#78（引号改写）；同属「esbuild transform 产物 ≠ 源码字面量」家族，探针前先看实际产物文本。

### 87. tldraw 无头 Editor 集成测试三件套：`initialState: 'select'` 必传、pointer_move 攒批、探针要 Box 实例

- **标签**：`tldraw` `headless` `Editor` `initialState` `dispatch` `vitest` `aigc_design_canvas` `canvas`
- **项目**：`D:\project\2026\gitlab\aigc_design_canvas`（tldraw 5.3.1，无头 editor 模拟框选/点击交互）
- **现象**：vitest 无头 `new Editor({store, shapeUtils, bindingUtils, tools: defaultTools, getContainer})` + `editor.dispatch({type:'pointer', target:'canvas', name:'pointer_down'/'pointer_move'/'pointer_up', ...})` 模拟框选，结果 selectedShapeIds 恒为 `[]`，spatial index 查询也空。
- **根因（三层叠加）**：
  1. **`initialState` 缺省**：无头 Editor 构造后 `getCurrentToolId()` 是**空字符串**——pointer 事件根本没进 select 状态机（idle → pointing_canvas → brushing 链不工作）。必须显式 `initialState: 'select'`。
  2. **pointer_move 攒批**：`Editor.dispatch` 对 `pointer_move`/`wheel`/`pinch` 只入队不立即 flush（`_pendingEventsForNextTick`），由下一个非 move 事件（如 pointer_up）或 rAF tick 触发 `_flushEventsForTick` 才处理。测试里 dispatch(move) 后立即断言永远拿到旧状态；dispatch(up) 时会按序 flush [move, move, up]，最终状态正确。
  3. **`getShapeIdsInsideBounds` 需要 Box 实例**：内部 `rbush.search(bounds)` 读 `bounds.minX/maxX`，传字面量 `{x,y,w,h}` 静默返回空集；探针必须 `new Box(x,y,w,h)`。另外空间索引走响应式 computed，createShapes 后首次查询即触发 rebuild，无需手动刷新。
- **修复**：`new Editor({..., initialState: 'select'})`；模拟拖拽按 [down, move, move, up] 序列 dispatch，以 up 后的状态为准；探针用 Box 实例。
- **验证**：2026-09-21 画布框选过滤端到端用例（`canvas-arrow-selection-filter.test.ts`）4/4 通过：brushing 后 `selected=[card-a]`、连线被 sideEffect 剔除。
- **教训**：无头模拟 tldraw 交互前，先 `console.log(editor.getCurrentToolId())` 确认状态机就位；事件序列以「up 后状态」为准，不打中间态。

### 88. vite 多轮 HMR 后画布交互"半生效"：shape util class 不被 Fast Refresh 替换 + editor 构造参数不重建，必须 --force 重启 + 硬刷新再验证

- **标签**：`vite` `hmr` `fast-refresh` `shape-util` `混合态` `arti-aigc` `canvas` `重启`
- **现象**：画布交互改动（shape util 的 pointer 逻辑、page.tsx 的 editor onMount 注册、overlayUtils/components props）后，用户反馈"功能没生效/行为更怪"——实际是**新旧代码混合态**：① ShapeUtil 文件含 class 导出，Fast Refresh 只推 hmr update 替换模块导出，**已创建的 editor 实例仍持旧 class**（#75 同类）；② page.tsx 即使 HMR 重渲染，`onMount` 回调不会重跑、`overlayUtils` 等 editor 构造参数不会重建 editor——除非整个路由页面 remount。混合态下行为不可预测，无法据此判断代码对错。
- **根因**：tldraw editor 是「构造时固化」的重对象（shapeUtils/bindingUtils/overlayUtils/onMount 副作用全部一次性注册），React 层任何 HMR 增量都不会渗入已存 editor。
- **修复/口径**：改动画布 editor 相关代码后，**验证前必做**：① vite dev server `--force` 重启（清 transform 缓存）；② 浏览器 Ctrl+Shift+R 硬刷新（重建 editor 实例）；③ 探针确认模块内容（#78/#86 锚点口径）；④ 交互回归优先用无头 editor 测试闭环（#87），浏览器端只做最终人工验收。
- **验证**：2026-09-21 框选/Ctrl 加选改动，无头 editor 端到端 4/4 + 回归 307/307 全绿，--force 重启 + 探针全 True 后交付用户硬刷新验证。
- **关联**：#75（shape util HMR 假象）、#54（多轮 HMR 后白屏/行为陈旧）、#39（vite 模块缓存损坏）。

### 89. jsdom 测试「原生事件监听里的 setState」必须包 act()，否则 React 19 批处理不同步刷新 → getByRole 找不到

- **标签**：`jsdom` `vitest` `act` `setState` `原生事件` `React19` `testing-library` `aigc_design_canvas`
- **现象**：组件用 `window.addEventListener('pointermove', ...)` + `useState` 记录悬停；测试里 `window.dispatchEvent(new MouseEvent('pointermove'))` 后 `screen.getByRole('button')` 报 Unable to find，渲染输出仍是空 div。同一文件里「断言不渲染」的反向用例全部通过（状态本来就没变），只有正向用例挂，极具迷惑性。
- **根因**：React 18/19 对 React 事件系统之外的更新（原生 listener 里的 setState）走并发批处理，不保证同步 flush；`window.dispatchEvent` 不是 testing-library 的 fireEvent，不进 act()，断言跑在 flush 之前。对比：CanvasPlusButton 测试同款 dispatch 能通过，因为该组件直接 `button.style.transform = ...` 操作 DOM，不经过 React 状态。
- **修复**：dispatch 包 act()：
  ```ts
  import { act } from '@testing-library/react';
  act(() => { window.dispatchEvent(event); });
  ```
- **判定口诀**：被测组件是「事件 → setState → 渲染」链路 → dispatch 必须 act；「事件 → 直接改 DOM」链路 → 不用。
- **验证**：2026-09-22 CanvasConnectionScissors 测试，3 个正向用例加 act 后 7/7 通过。

### 90. tldraw getArrowInfo 返回箭头「局部坐标」，且内部 arc 几何与自定义渲染路径不重合——悬停命中必须按渲染路径自命中

- **标签**：`tldraw` `getArrowInfo` `坐标系` `getShapePageTransform` `arc` `bend` `悬停命中` `aigc_design_canvas`
- **项目**：`D:\project\2026\gitlab\aigc_design_canvas`（tldraw 5.3.1，连线悬停剪刀）
- **现象**：悬停连线显示删除按钮，按 `getArrowInfo(editor, arrow).start/end.point` 取中点直接 `editor.pageToViewport()`，用户实测悬停后按钮根本不可见。
- **根因（两层叠加）**：
  1. **坐标系错**：`getArrowInfo` 返回的 start/end 点是**箭头局部坐标**（getCurvedArrowInfo 返回的 a/b 在 arrow space），直接喂给 `pageToViewport` 会把按钮定位到「箭头局部原点」附近——离悬停点几百上千 px，常在视口外。必须 `editor.getShapePageTransform(arrow.id).applyToPoint(localPoint)` 先还原到页面坐标。
  2. **命中区错**：tldraw 悬停（updateHoveredShapeId → getShapeAtPoint）用的是内部 arc 几何，bend 固定 ±48px；本画布渲染用自定义 cubic/直线（getCanvasConnectionPath）。水平直线场景渲染线在 y=150，arc 上凸到 y≈102——悬停渲染线中点距 tldraw 命中区 48px，**hoveredShapeId 永远拿不到**。
- **修复**：放弃 tldraw hoveredShapeId，window pointermove + `editor.screenToPage()` 转页面坐标，按渲染路径几何（与 getCanvasConnectionPath 同参数的直线/cubic 采样折线距离 `getCanvasConnectionDistance`）自命中；阈值用 `屏幕px / zoom` 保证缩放手感一致。
- **教训**：① tldraw 的 arrow「信息/几何」和「自定义渲染」是两套东西，凡自定义 component 渲染的 shape，交互命中都必须对齐**自己画的那套几何**；② 单元测试 mock 了 getArrowInfo 导致坐标系 bug 漏网——坐标换算类逻辑，测试里 mock 的 transform 要带**非零偏移**（如 +300/+150），少了变换立刻断言失败。
- **验证**：2026-09-22 无头 editor 诊断确认 hover 链路本身可达（arc 顶点处 hoveredShapeId=arrow），但命中区与渲染线不重合；改自命中后 7/7 + 回归全绿，用户实测通过。

### 91. TS 闭包收窄陷阱：forEach 回调里给外层 `let x: T | null` 赋值后，循环外读取被 narrow 成 never（TS2339）

- **标签**：`typescript` `闭包` `narrowing` `forEach` `never` `TS2339`
- **现象**：
  ```ts
  let nearest: { id: X; distance: number } | null = null;
  arr.forEach(item => { if (...) nearest = {...}; });
  setState(nearest ? nearest.id : null); // TS2339: Property 'id' does not exist on type 'never'
  ```
  vitest（esbuild 不查类型）全绿，`tsc --noEmit` 才报。
- **根因**：TS 控制流分析不跟踪「闭包内的赋值」对声明点的反作用——它认为循环后 `nearest` 仍是初始值 `null`，`nearest ? ...` 的 true 分支收窄为 never。
- **修复**：forEach 改 `for...of`（赋值在同作用域，narrowing 正常），读取用 `nearest?.id ?? null`。
- **教训**：「聚合变量 + 回调赋值」组合一律用 for...of；改动后 tsc 必须跑一次（vitest 绿 ≠ 类型对）。
- **验证**：2026-09-22 CanvasConnectionScissors 命中聚合逻辑改 for...of 后 tsc 0 error。

### 92. tldraw 画布根节点「原生 wheel 监听」先于 React onWheel 处理——表单内滚轮拦截必须用原生监听 stopPropagation

- **标签**：`tldraw` `wheel` `滚轮` `stopPropagation` `原生事件` `React onWheel` `aigc_design_canvas` `canvas`
- **项目**：`D:\project\2026\gitlab\aigc_design_canvas`（tldraw 5.3.1，画布卡片表单）
- **现象**：生成器卡提示词编辑区（textarea，内容超长可滚动）已获得焦点进入编辑态，用户滑滚轮想滚动文本，结果画布在平移/缩放——宿主 div 上明明写了 React `onWheel={e => e.stopPropagation()}`，完全不生效。
- **根因**：tldraw 在画布根节点用**原生** `wheel` 监听驱动相机；事件冒泡路径是 textarea → … → tldraw 容器（原生监听在此触发，画布已缩放）→ … → React 根（此时才派发合成 onWheel，stopPropagation 为时已晚）。React 合成事件的拦截点在 tldraw 原生监听**之后**，所以对画布滚轮永远慢一步。
- **修复**：在实际滚动容器上以**原生监听**阻断冒泡（只 stopPropagation、不 preventDefault，保留默认滚动）：
  ```ts
  useEffect(() => {
    const el = hostRef.current;
    if (!el) return;
    const stopCanvasWheel = (event: WheelEvent) => { event.stopPropagation(); };
    el.addEventListener('wheel', stopCanvasWheel, { passive: false });
    return () => { el.removeEventListener('wheel', stopCanvasWheel); };
  }, []);
  ```
  同仓库先例：CanvasGroupShapeUtil 文本结果区 `textResultElement.addEventListener('wheel', ...)`（源码契约已锚定同款正则）。
- **教训**：画布内任何「可滚动区域」（文本框、面板、下拉列表）要挡画布滚轮，一律用原生 wheel 监听，不要指望 React onWheel；写完顺手在 canvas-source-contract 加正则锚点防回退。
- **验证**：2026-09-23 CanvasGenerationWorkflowPanel 面板宿主加原生 wheel 监听，契约锚点 1 例、回归 353/353 全绿，用户实测文本框内滚轮滚动正常。

### 93. React 19 根节点 wheel/touch 监听「捕获+冒泡双向都是 passive」——onWheel/onWheelCapture 的 preventDefault 静默失效，stopPropagation 却能截断原生捕获守卫

- **标签**：`React19` `wheel` `passive` `preventDefault` `onWheelCapture` `stopPropagation` `浏览器缩放` `aigc_design_canvas`
- **项目**：`D:\project\2026\gitlab\aigc_design_canvas`（React 19.1.2，画布 ctrl+滚轮）
- **现象**：已有「stage 捕获阶段拦截 ctrl+wheel 交给 tldraw 缩放」的原生守卫（capture+passive:false），但用户在生成器卡表单区域 ctrl+滚轮仍触发**浏览器整页缩放**——守卫根本没收到事件。
- **根因**：React 19 在根容器注册 wheel/touchstart/touchmove 监听时，**捕获和冒泡两相都是 `passive: true`**（react-dom-client 源码：`"wheel" !== domEventName || (listenerWrapper = !0)` → `{ capture: !0, passive: listenerWrapper }`）。后果：① 组件里 `onWheel`/`onWheelCapture` 的 `event.preventDefault()` **被浏览器静默忽略**（console 有 Unable to preventDefault 警告）；② 但 `event.stopPropagation()` **仍然生效**——合成捕获在 React 根容器触发，先于下方一切原生捕获监听。生成器卡媒体行的 `onWheelCapture`（preventDefault 失效 + stopPropagation 生效）把 ctrl+wheel 截停在根容器，stage 守卫永远收不到 → 无人 preventDefault → 浏览器缩放。
- **修复**：把这类「不可被组件绕过的全局守卫」挂到 **window 捕获** + 显式 `passive: false` + 目标包含性判断（Chrome 对 window/document 的 passive 默认只是默认值，显式 passive:false 可覆盖）：
  ```ts
  const handle = (event: WheelEvent) => {
    const stage = stageRef.current;
    if (!stage || !(event.target instanceof Node) || !stage.contains(event.target)) return;
    routeCanvasModifierWheel(event, info => editorRef.current?.dispatch(info));
  };
  window.addEventListener('wheel', handle, { capture: true, passive: false });
  ```
- **教训**：① React 19 下**任何** onWheel/onWheelCapture 的 preventDefault 都是空话，要拦默认行为必须用原生非 passive 监听（同族坑 #92）；② 原生捕获守卫挂在 React 根容器**内部**的节点上，可能被上层 React 合成捕获的 stopPropagation 截停——全局守卫一律挂 window 捕获 + contains 判断；③ 探针锚点注意 esbuild 会把 `event`/`stage` 这类高频参数名重命名成 `event_38`/`stage_0`（#86），别拿源码字面量当锚点。
- **验证**：2026-09-23 守卫从 stage 捕获改挂 window 捕获后，契约锚点更新、回归 353/353 + canvas-wheel-zoom 3/3 全绿，探针确认新代码上线。
- **关联**：#92（tldraw 原生 wheel 先于 React onWheel）；#86（esbuild 参数重命名探针假阴性）。

### 94. jsdom 共享环境测试污染：canvas-feature-layout 里渲染生成器卡工作流面板会让后续图像编辑卡用例抛 `SyntaxError: unknown pseudo-class selector '':A *''`——集成类用例放独立文件

- **标签**：`vitest` `jsdom` `测试污染` `nwsapi` `canvas-feature-layout` `测试隔离` `aigc_design_canvas`
- **项目**：`D:\project\2026\gitlab\aigc_design_canvas`
- **现象**：在 `canvas-feature-layout.test.tsx` 新增一个渲染 `CanvasGroupContent`（生成器卡 + 工作流面板，预置 React Query 缓存）的用例后，同文件后续的 9 个「图像编辑卡属性条」用例全部抛 `SyntaxError: unknown pseudo-class selector ':A *'`（nwsapi 解析失败）；单跑任何一边都全绿。
- **根因（未完全定位，已确认边界）**：① 二分确认污染来自**渲染的组件树**（把 render 替换为空断言后 33/33 全绿；仅保留 queryClient 缓存 + mockEditor 预置不触发）；② 失败用例的 shape id 是 `shape:A`，报错 selector `:A *` 疑似某处把 `#shape:A *` 这类未转义 id 拼进选择器；③ 真实应用中生成器卡面板与图像编辑卡长期共存无此问题，判定为 **jsdom 单文件共享 document + 共享 mockEditor 的测试设施工件**，非应用 bug。
- **修复**：集成类渲染用例放**独立测试文件**（独立 jsdom 环境天然隔离），既有文件恢复原样。落地：新建 `canvas-model-params-paste.test.tsx`（自带 tldraw mock 脚手架 + PointerEvent polyfill + makeGroupShape/setupEditor），feature-layout 全绿、全套件 356/356。
- **教训**：① 在重度共享 mock（`vi.hoisted` mockEditor + 模块级 `vi.mock('tldraw')`）的 jsdom 测试文件里新增「渲染真实业务面板」的用例前，先评估跨用例污染风险；拿不准就直接放独立文件，别等批量爆红再排查；② 排污染用二分：先拿掉 render 留环境预置→区分模块态 vs DOM 树污染，再决定隔离粒度；③ 报错归属判定时，「新测试导致既有用例失败」算改动方责任，隔离新测试=修代码，不算动既有测试。
- **验证**：2026-09-24 二分定位 + 独立文件隔离后全套件 356/356 全绿。
### 95. dev server 探针正则命中不了新代码：Vite 转译后 JSX 属性语法变了（`attr={x}` → `attr: x`），探针锚点必须按转译产物写

- **标签**：`vite` `dev-server` `探针` `jsxDEV` `假阴性` `aigc_design_canvas`
- **项目**：`D:\project\2026\gitlab\aigc_design_canvas`
- **现象**：改动验证完后用 `Invoke-WebRequest` 打 dev server 模块 URL 做探针，正则 `getPopupContainer=\{?resolvePopupContainer\}?` 命中不了 → 误判「probe MISS / 未生效」，但模块其实已是新代码。
- **根因**：Vite dev 把 JSX 转成 `jsxDEV(Component, { getPopupContainer: resolvePopupContainer, ... })` 对象属性形式，源码里的 `attr={x}` 写法在产物里不存在；#86 已要求锚点「引号中立、不带 TS 注解」，JSX 属性同样必须按对象属性写法匹配。
- **修法**：探针正则优先锚**不受转译影响的标识符/字符串字面量**（如函数名、注释被剥离别用、data 属性值），或直接搜转译后的 key（`getPopupContainer: resolvePopupContainer`）；拿不准时先把响应里目标关键字附近 500 字符打出来看真实产物再写正则。
- **验证**：2026-09-29 打印 `IndexOf('addPopoverColor')` 附近内容确认 `getPopupContainer: resolvePopupContainer` 已生效，假阴性排除。

### 96. Photoshop COM 导入损坏 PNG 会弹 IDAT 错误并阻塞调用，不能只验证 HTTP 上传成功

- **标签**：`photoshop` `COM` `PNG` `IDAT` `timeout` `web2ps` `PyInstaller`
- **项目**：`D:\project\2026\web2ps-auto-demo`
- **现象**：测试 PNG 可上传、下载，但 Photoshop `app.open()` 弹 `IDAT: incorrect data check`；COM `DoJavaScript` 长期不返回，网页停在 importing。此时其他 COM 调用可能报 `RPC_E_SERVERCALL_RETRYLATER (0x8001010A)`。原始用户图片实际正常，故不能把新测试工件失败归咎于用户文件。
- **根因**：手写/base64 PNG 的 IDAT 压缩数据损坏，HTTP 测试只检查字节流没解码图片；Photoshop 模态错误弹窗阻塞自动化调用。
- **修复**：① 测试图用 Pillow 实际编码生成；② Launcher 下载后 `Image.verify()` + 重新打开 `load()` 校验，失败先回传网页；③ JSX 临时设置 `app.displayDialogs = DialogModes.NO`，finally 恢复；④ COM 在独立子进程执行，90 秒超时仅按本次 PID 用 `taskkill /PID /T /F` 清理，不终止 Photoshop；⑤ PyInstaller 打包 Pillow、pywin32、pythoncom 及 Python 运行时，协议指向冻结 EXE 而非开发 pythonw。
- **验证**：2026-10-08 冻结安装版 Launcher 使用用户原始 PNG 实测 open/place 均 done；损坏文件返回 exit 8 + 网页 failed/明确图片损坏原因；原有文档保留。

### 97. Demo 打包 Python 环境不包含 Marker 集成测试依赖

- **标签**：`web2ps` `pytest` `venv` `pydantic_settings` `windows`
- **现象**：使用 `web2ps-auto-demo/.venv` 跑 `aigc-marker/web2ps/test_marker_integration.py`，收集阶段报 `ModuleNotFoundError: No module named 'pydantic_settings'`。
- **根因**：Demo 环境用于 Launcher 打包，不能据此前曾打包成功推断其安装了 Marker 的服务端依赖。
- **修复**：先对拟使用的解释器执行 `python -c "import sys,pytest,pydantic_settings,fastapi; print(sys.executable)"`，选择依赖齐备的现有环境；不要往只读 Demo 环境补装依赖。本次 PATH 中 python 已具备依赖，改用 `python -m pytest`。
- **验证**：2026-10-09 Marker 37 项与 Web2PS 20 项测试全部通过。

### 98. jsdom 用例导入 Vite loadEnv 触发 esbuild 跨 realm 类型断言

- **标签**：`vitest` `jsdom` `vite` `loadEnv` `TextEncoder` `esbuild`
- **现象**：jsdom 测试直接 import Vite 报 `TextEncoder().encode() instanceof Uint8Array` invariant；改 node 环境后全局 DOM setup 又报 `CSSStyleDeclaration is not defined`。
- **根因**：Vite 间接加载 esbuild，jsdom 与 Node 类型 realm 不同；项目公共 setup 依赖 DOM，不能仅切换单文件环境。
- **修复**：环境文件契约测试使用 node:fs 检查唯一配置行；实际 `loadEnv` 验证独立执行 `node --input-type=module`，不改公共测试配置。
- **验证**：2026-10-09 三环境契约测试通过，独立 Vite loadEnv 验证 development/test/production 地址一致。

### 99. 修改 .env.test 后，组件测试硬编码默认服务地址导致 CI 失败

- **标签**：`vitest` `vite` `env` `gitlab` `CI` `stubEnv`
- **现象**：下载已正常触发，但 toHaveBeenCalledWith 等待超时；实际 URL 为正式域名，断言仍为 localhost。
- **根因**：Vitest 会加载 test 模式环境配置，组件测试未隔离 VITE_WEB2PS_BASE_URL；安装记录按服务地址存储，旧地址还可能让历史记录测试失去意义。
- **修复**：beforeEach 显式 vi.stubEnv，afterEach vi.unstubAllEnvs；下载用例参数化覆盖本地 HTTP 与正式 HTTPS 前缀，保持 URL、文件名、取消信号精确断言。
- **验证**：2026-10-09 画布回归与协调器 463 项、全量 154 文件 1812 项全部通过。

### 100. Windows 同一缓存路径并发 os.replace 报 WinError 5

- **标签**：`windows` `web2ps` `cache` `threading` `os.replace` `PermissionError`
- **现象**：20 个工作线程使用各自临时文件，同时向同一稳定缓存文件执行 Path.replace，仍出现 PermissionError: [WinError 5] 拒绝访问。
- **根因**：独立临时文件只消除临时名冲突，不能消除 Windows 同一目标路径的并发替换冲突。
- **修复**：不可变内容键使用固定数量的分片写锁；临时文件写完后在锁内检查目标是否已存在，仅首个写者 replace，后续复用已完成文件；finally 删除各自临时文件，不用覆盖正在被 Photoshop 读取的同键文件。不同键仍可并发写入。
- **验证**：2026-10-10 20 路同键写入结果路径一致、原始字节一致且无临时文件残留，相关 Web2PS 32 项测试全绿。

### 101. PowerShell 调用 pnpm 包装命令时文件数组合并成单一参数

- **标签**：`powershell` `pnpm` `数组` `prettier` `参数透传` `windows`
- **现象**：`pnpm exec prettier --write $files` 报 No files matching，错误里的 pattern 是全部文件路径拼成的一个字符串。
- **根因**：本机 pnpm 包装入口的参数透传将数组合并，未按独立文件参数交给下游 CLI。
- **修复**：直接调用项目 CMD shim 并显式展开数组：`& "node_modules\.bin\prettier.CMD" --write @files`；ESLint 同理使用 `eslint.CMD @files`。换行修复仍按 #58 检查，避免无关格式改动。
- **验证**：2026-10-13 合并后逐文件格式化成功，受影响文件 ESLint/Stylelint 通过，git diff 确认无新增代码格式差异。

### 102. Windows Hermes 完整卸载报告成功但仍残留安装与数据

- **标签**：`hermes` `uninstall` `windows` `shutil.rmtree` `只读` `yaml` `PATH`
- **现象**：安装目录外 Python 执行 `-m hermes_cli.uninstall --mode full`，网关检测缺少 yaml，删除 `.git/objects` 报 WinError 5，最终仍打印成功并返回 0；User PATH 的 hermes/bin、安装器缓存和配置备份未清理。
- **根因**：卸载模块延迟导入网关依赖，裸解释器不具备 PyYAML；shutil.rmtree 未处理 Git 对象只读属性；PATH 标记遗漏 bin；第三方管理器备份不属于卸载器扫描范围。
- **修复**：先按精确计划任务和 PID 停止网关及其子进程，从安装目录外解释器卸载；用 PowerShell `Remove-Item -LiteralPath <已确认专属目录> -Recurse -Force` 补删。清理专属 PATH、环境变量、快捷方式、协议注册、安装器缓存、uv editable 缓存以及 CC Switch 中 app_type=hermes 的记录和备份；SQLite secure_delete、checkpoint 和 VACUUM 清理删除记录。
- **验证**：2026-10-14 主程序和用户数据目录、进程、计划任务、命令入口及 CC Switch Hermes 配置备份均复查为空；不能只依据卸载退出码判断完成。

### 103. Hermes PortableGit 引导安装移动 unpacked 目录时访问被拒绝

- **标签**：`hermes` `bootstrap` `PortableGit` `Move-Item` `TEMP` `windows`
- **现象**：prerequisites 下载 Git 2.53.0+3 后连续失败，报临时 unpacked 目录访问被拒绝；系统已装 Git 仍无效，因为新版脚本强制使用固定工具版本。
- **根因**：自解压完成后的根目录 Move-Item 在此环境失败；现有日志不能进一步区分文件占用与目录属性。安装器每次重新下载引导脚本，直接改缓存会被覆盖。
- **修复**：复制引导脚本到独立目录 scripts/install.ps1，将 Git 根目录移动改为 Copy-Item -Recurse -Force，执行目标 git.exe --version 校验，失败删除不完整工具目录。启动包装脚本为安装器进程设置 TEMP/TMP 到 D 盘独立临时目录，并设置 HERMES_SETUP_DEV_REPO_ROOT 使用本地脚本；不修改系统全局 TEMP。
- **验证**：2026-10-14 修复脚本真实下载、解压与复制成功，prerequisites JSON 返回 ok=true，git version 2.53.0.windows.3；ShowResolvedPaths 确认 temp 为 D:\Hermes-Install\temp。完整应用安装仍需继续执行后续阶段。

### 104. ctypes 在轮询函数中重复定义 Structure 导致常驻内存泄漏

- **标签**：`windows` `python` `ctypes` `Structure` `POINTER` `memory` `web2ps` `PyInstaller`
- **现象**：Windows Web2PS 3.8.6 常驻数天，业务进程工作集约 6.3 GiB、私有内存约 8.2 GiB；即使不导入图片也可复现增长，句柄数稳定。
- **根因**：`running_photoshop_paths()` 每轮定义新 `Entry(ctypes.Structure)` 并生成 `ctypes.POINTER(Entry)`；ctypes 全局指针类型缓存强引用新类型，`gc.collect()` 无法释放。agent 每轮探测一次，休眠 0.5 秒。
- **修复**：将 Windows 结构定义、WinDLL 与函数签名移至单次初始化的 `_process_api()`，以 `lru_cache(maxsize=1)` 复用；每轮仍获取新快照，不缓存进程结果，保持快照/进程句柄 finally 关闭。不要清空 ctypes 全局缓存或通过定期重启掩盖泄漏。
- **验证**：提取已安装 EXE 的 PYZ 字节码确认原实现；同 Python 3.11 环境各探测 3000 次，旧版指针缓存 25→3025、私有内存约 15→56 MB，修复版缓存保持22、私有内存约12 MB；相关37项回归通过。独立图片缓存300轮仅增约0.4 MB；尚需新安装器部署后的多天采样。

### 105. PowerShell 管道单结果退化为字符串导致安装器调用字符 C

- **标签**：`powershell` `array` `Inno Setup` `web2ps`
- **现象**：ISCC 候选经 Where-Object 过滤后只有一个，`& $IsccCandidates[0]` 报找不到命令 C。
- **根因**：单个管道输出为字符串，索引 0 取首字符。
- **修复**：用外层 `@(...)` 包住整个过滤管道，确保零/一/多候选均为数组。
- **验证**：2026-10-19 Windows 3.8.7 安装器编译成功并同步下载目录。

### 106. Windows Go UserHomeDir 不读取 HOME 导致 Unix 用例污染真实数据

- **标签**：`go` `windows` `HOME` `USERPROFILE` `test` `web2ps`
- **现象**：Unix 用例设置 HOME=t.TempDir，Windows 临时移植运行仍读取原任务文件，幂等入队次数为0或报任务标识已使用。
- **根因**：Windows os.UserHomeDir 读取 USERPROFILE；单独设置 HOME 不隔离应用目录。
- **修复**：Windows 临时源码副本明确映射 HOME 到测试 home 实现，或设置 USERPROFILE；不得修改正式 Unix home 语义。本轮仅读写了 Mac 格式目录下测试记录，未触及 Windows LOCALAPPDATA 缓存。
- **验证**：临时副本隔离后七个缓存、批量、任务与资源回归通过；正式 Darwin 双架构编译通过。

### 107. OpenCode bash 工具（PowerShell）中没有 rg/ripgrep

- **标签**：`powershell` `rg` `ripgrep` `opencode` `windows` `aigc_design_canvas`
- **现象**：在 OpenCode bash 工具（实为 Windows PowerShell 5.1）里执行 `rg -n ...` 报 `CommandNotFoundException: rg`。
- **根因**：该环境没有安装 ripgrep，部分 agent 指南里"用 rg 统计匹配数"的建议在 Windows 工作机上不可直接用。
- **修复**：搜索匹配用专用 Grep 工具；统计匹配数用 Grep 结果或 PowerShell `Select-String`；不要把 `rg` 当默认可用命令写进脚本或文档命令。
- **验证**：2026-10-27 aigc_design_canvas 会话中 `rg` 失败后改用 Grep/Select-String 完成检索。

### 108. Ant Design Select 文本命中隐藏选项，React Query 模式缓存未补齐

- **标签**：`vitest` `testing-library` `antd` `Select` `react-query` `marker-send`
- **现象**：findByText 找到下拉标签，click 后选择偶发不变；切换到带标记文档的任务后停留初始化，普通详情缓存已存在却仍请求接口。
- **根因**：Select 的隐藏可访问选项与实际可点击 option 共用文字；标记文档启用后 queryKey 增加 marker-send，普通缓存不能命中。
- **修复**：等待真实弹层 .ant-select-item-option 的精确 title 后点击；按实际流程同时预置普通/marker-send 的 tree 和 workflow-detail 缓存，断言目标workflowId及初始化完成，不只比较正文。
- **验证**：2026-10-28 生产Panel两主任务来回切换15项回归通过，覆盖最新文字/@、空正文、旧词卡恢复和目标种子参数。

### 109. Vitest复用test入口的helper导致重复注册，静态依赖图遗漏相对动态import

- **标签**：`vitest` `test-import` `重复注册` `dynamic-import` `aigc_design_canvas`
- **现象**：全量4189项中，同三项测试分别出现在四个文件；从main遍历依赖图又误报大量现行canvas owner不可达。
- **根因**：三个测试直接导入另一.test文件的helper，执行模块时同时注册其describe/it；选择器依赖图仅扫描静态声明及src/@路径字符串，遗漏import('./relative/page')，不能直接用于生产死代码判断。
- **修复**：helper提取非.test模块，保留原入口断言与调用方Editor/cleanup，并显式登记独立用例选择；可达性审计补相对动态import后再核现行调用、类型及兼容导出，不以不可达单独删除测试。
- **验证**：2026-10-28全src361文件清理后4180项（4176通过/0失败/4既有TODO），减少9次重复执行，fullName重复0、test→test导入0；32项选择方法、类型与lint通过。

### 110. Ant Design 两字中文按钮自动插空格导致可访问名称不匹配

- **标签**：`antd` `Button` `testing-library` `aria-label` `vitest`
- **现象**：getByRole('button', { name: '撤销' })找不到实际存在的按钮，DOM名称为“撤 销”；“重做”“发送”同样受影响。
- **根因**：Ant Design Button默认为两个中文字符插入空格，精确可访问名称与原字符串不同。
- **修复**：语义操作提供稳定aria-label，或测试使用匹配两字间可选空白的正则；不全局改变按钮配置或弱化行为断言。
- **验证**：2026-10-28图像分层DOM两例通过，覆盖连续框、文字、删除、撤销重做、模拟请求与代际失效。

### 111. Nginx反向代理保留前端Host导致回环与重复登录

- **标签**：`nginx` `docker` `proxy_host` `400` `iframe` `登录循环`
- **现象**：SSO成功后再次跳登录，命名空间接口返回400 Request Header Or Cookie Too Large；无Cookie请求同样失败。
- **根因**：完整分支树同步覆盖旧环境的代理修复，Host从$proxy_host退回$host；按域名路由的上游收到前端Host，出现代理回环/转发头膨胀。用户加载失败被现有认证门再次送回SSO。
- **修复**：恢复proxy_set_header Host $proxy_host及原回归；核对实际BACKEND_PROXY_TARGET，不扩大Cookie缓冲或清浏览器数据掩盖路由错误。同步文件树前核对部署专属修复。
- **验证**：2026-10-29同Token及正文：现行内层域名400，仅Host换后端域名200/code0/11项，直连后端相同；本地代理/认证26项通过。实际修复部署后的iframe验收另行执行。

### 112. tldraw延迟store通知在自定义拖拽清ref后误触发原生松手吸附

- **标签**：`tldraw` `store.listen` `pointerup` `capture` `setTimeout` `拖拽`
- **现象**：普通组逐帧成员同移，松手后生成器成员与来源偏移不同；无头只测自定义handler可通过，真实浏览器组合失败。
- **根因**：store.listen通知有延迟，window捕获pointerup安排原生收尾时自定义drag ref仍存在，但定时回调执行时已被清空；旧候选及迟到通知被当作原生拖拽，触发第二次吸附与来源跟随。
- **修复**：在pointerup捕获阶段冻结归属，发现activeNodeDragRef/activeGroupDragRef立即清本次原生pointer状态/候选并递增延迟序号，交给原自定义handler收尾；不能只在定时回调查询ref。
- **验证**：2026-10-30新增pointer/ref/延迟通知红例先捕捉5→0二次吸附；修复后关联180项通过，硬刷新真实完整副本组和成员同量位移及Undo/Redo通过。

### 120. pip index 默认忽略预发布版本，误判 SDK 不存在

- **标签**：`pip` `PyPI` `pre-release` `deepseek-harness-sdk`
- **现象**：`pip index versions deepseek-harness-sdk` 返回 No matching distribution found，而 PyPI JSON 明确存在多个 rc/alpha 版本。
- **根因**：该包只有预发布版本，pip index 默认不包含它们；切换 index-url 也不能解决版本过滤。
- **修复**：查询加 `--pre`：`python -m pip index versions deepseek-harness-sdk --pre --index-url https://pypi.org/simple`；安装锁定已确认版本，不把 Python SDK 最新 rc 当成同版本 npm runtime。
- **验证**：2026-11-05 查询成功返回 0.2.1rc2 等版本；npm DSH 已是 0.2.2-rc.1，两者版本独立核对。

### 121. DSH 0.2.2 补丁被忽略但 initialize 成功，实际工具仍含 shell

- **标签**：`dsh` `Cordis` `patch` `tools` `initialize` `0.2.2`
- **现象**：SDK initialize 和 session 创建通过，Canvas 工具调用报 UNKNOWN_TOOL；实际模型请求仍含 pwsh/read_image/working_directory。
- **根因**：`remove: <id>` 缺少必需 id 被警告后忽略；`id + remove: true` 不禁用 entry。插件 name 的 `!!js process.env...` 也未作为模块名求值，导致自定义工具未加载。启动/会话成功并不证明工具配置有效。
- **修复**：按现有 entry id 配 `disabled: true`；插件 name 用真实相对模块路径（如 `./tools.mjs`），无需修改用户全局配置。用真实 DSH 对本地 Messages SSE 夹具调用工具，断言请求的完整工具白名单、HTTP dispatch 和 exec.callId，再测最终回复及下一 turn resume。
- **验证**：2026-11-05 Canvas Agent 0.2.2-rc.1 真实运行时仅暴露注册的三个 Canvas read 工具，dispatch/最终回复/跨进程 resume 均通过，无付费模型请求。

### 122. Clash Windows 命名管道 HTTP 探针 ReadToEnd 阻塞

- **标签**：`clash` `mihomo` `windows` `NamedPipe` `HTTP` `ReadToEnd`
- **现象**：经 verge-mihomo 命名管道 PUT /configs 返回 204 后，GET /rules 探针使用 StreamReader.ReadToEnd 等待到工具超时；有界读取探针也未得到可用规则结果。
- **根因**：ReadToEnd 依赖流 EOF，命名管道 HTTP 响应不能假设及时关闭；本轮 GET 无可用结果的更底层原因未确认。
- **修复**：HTTP 探针应按 Content-Length/chunked 解析消息边界并设读取超时，不依赖 EOF。规则验证可用核心 -t 校验、PUT /configs 的 204、真实代理请求及 sidecar 的 match Domain(...) using DIRECT 日志闭环；不因探针阻塞重启客户端。
- **验证**：2026-11-06 两个 aigc 域名持久化 prepend 规则及运行配置校验通过，热加载返回 204，经 7897 请求均 200，日志分别确认精确域名命中 DIRECT。

### 123. SQLAlchemy MySQL create_all 多进程首次启动有建表竞态

- **标签**：`mysql` `SQLAlchemy` `create_all` `Docker` `API` `worker` `1050` `1684`
- **现象**：API和Worker同时初始化空库，报Table already exists(1050)或DESCRIBE时definition is being modified by concurrent DDL(1684)；重启后可能正常，但首次部署不可靠。
- **根因**：create_all的checkfirst是检查后建表，不提供跨进程互斥；MySQL DDL隐式提交，普通事务不能覆盖整个初始化过程。
- **修复**：同一连接上先获取按数据库命名的GET_LOCK(name,60)，确认返回1，再metadata.create_all(connection)，finally RELEASE_LOCK；连接关闭也释放锁。已有库的结构升级仍需版本迁移，不用create_all代替。
- **验证**：2026-11-06 Canvas Agent首次现场复现1050/1684，加锁后API/Worker同时启动正常，真实MySQL探针及隔离E2E通过。

### 124. DSH defineTool parameters不是标准JSON Schema，误传可使全部工具消失

- **标签**：`dsh` `defineTool` `parameters` `JSON-Schema` `tools` `Cordis`
- **现象**：传parameters={type:'object',properties:{},additionalProperties:false}后Harness仍initialize并回复，但Messages请求没有tools，工具回执E2E失败；只读探针使用parameters={}时正常。
- **根因**：此版本defineTool接收按参数名映射的字段声明，而非顶层JSON Schema；错误结构导致工具插件注册失败，不能把initialize成功当注册成功。
- **修复**：无参数传{}；有参数按现有{name:{type,...}}声明。探针使用与前端owner一致的定义，断言完整工具名单、实际dispatch及最终回执nonce，不能删除断言让纯文本回复通过。
- **验证**：2026-11-06隔离E2E改无参数{}后实际Messages包含四个注册工具，三session的claim/ack/nonce最终回复全部通过。

### 125. Docker apt-get update 长时间停在Packages下载

- **标签**：`docker` `apt-get` `Debian` `network` `timeout` `buildx` `TMPDIR`
- **现象**：构建停在deb.debian.org HTTP Packages下载超过十分钟，SSH工具超时但远端bootstrap/build仍在执行。
- **根因**：该次源下载路径停滞，HEAD成功不代表完整下载顺畅；SSH客户端超时不会自动结束远端进程。
- **修复**：先检查本次PID和构建日志，按准确命令终止本次bootstrap/build，避免重复构建；Debian源可配置HTTPS镜像站，apt设置30秒timeout及有限重试。本轮aliyun镜像32秒完成update。长构建脱离SSH输出依赖，日志落批准目录，TMPDIR明确指定以控制Compose元数据路径。
- **验证**：2026-11-06替换现场镜像站后镜像构建成功，npm缓存层复用；主服务与实际Harness探针正常。

### 127. pnpm exec 隐式重装遇共享 node_modules junction，无 TTY 中止

- **标签**：`pnpm11` `exec` `lint-staged` `windows` `junction` `ERR_PNPM_ABORTED_REMOVE_MODULES_DIR_NO_TTY`
- **现象**：前端克隆的node_modules为指向另一工作区的junction，已有allowBuilds仍在pnpm exec lint-staged时触发隐式install，报Aborted removal of modules directory due to no TTY，质量任务未启动。
- **根因**：命令执行前的依赖状态检查转入重装路径；此次触发重装的更底层原因未确认。allowBuilds不保证禁止重装，共享junction目标也不能当作本克隆独占目录清理。
- **修复**：先核对junction真实目标，保留无TTY中止，不以CI变量或确认清空批准purge/install。将现有node_modules/.bin加入本次进程PATH，直接node node_modules/lint-staged/bin/lint-staged.js执行原质量任务；不改共享依赖、lock或workspace配置。提交信息用现有commitlint.CMD及UTF-8消息文件校验，避免PowerShell管道损坏中文。
- **验证**：2026-11-26 canvas-web的junction指向既有arti依赖；直接CLI完成全暂存prettier/eslint/stylelint任务，最终6168项自动回归、类型和commitlint通过，共享依赖及长期钩子未改。

### 128. DSH DeepSeek Messages 不支持网关 redacted_thinking，不能误判额度不足

- **标签**：`dsh` `Messages` `gpt` `redacted_thinking` `UNSUPPORTED_CONTENT` `QUOTA` `gateway`
- **现象**：助手仅显示RuntimeError通用执行失败；现场turn/end实际为UNSUPPORTED_CONTENT，消息为DeepSeek Messages does not support response block redacted_thinking，尚无画布工具操作。
- **根因**：DSH 0.2.2-rc.1的dsh-llm-deepseek响应解码只接受text/thinking/tool_use，网关模型返回redacted_thinking便失败。初始化/以往模型调用成功不保证当前每种响应块兼容；余额不足或HTTP402在同适配器中归类为QUOTA。
- **排查/修复口径**：先查持久harness.event的turn/end错误码与session JSONL，再核对线上模型及实际解码器；不能从前端通用RuntimeError猜余额。修复方向为采用完整支持opaque/redacted内容及多轮回放的适配器/网关协议，验证真实文本与工具续轮后发布；不直接删除未知块、伪造completed或自动重放原收费任务。
- **验证**：2026-11-26现场gpt-6.1-terra对话约3秒失败，零画布operations；原适配器离线SSE返回redacted块复现UNSUPPORTED_CONTENT，模拟402余额不足为QUOTA，普通thinking正常stop。实际余额未查询，协议修复及线上发布尚未执行。
- **本地修复（2026-11-27）**：canvas-agent的Node24 --import加载钩子按固定发布包SHA-256/唯一锚点扩展DeepSeek适配器，不写node_modules或切provider/model；opaque data只保存在v1 replay reasoning.redactedData，durable reasoning为空，工具续轮/重启时原样重建redacted_thinking。保留旧thinking签名，损坏/跨模型opaque回放在HTTP前拒绝，不降级丢数据。--import在Windows传Path.as_uri()，避免盘符ESM协议错误（#119）。业务事件移除reasoning/stream/replay，固定消息白名单保留错误分类，不透传供应商文本。
- **修复验证**：真实DSH本地SSE验证两轮工具回执、进程恢复、opaque/签名持久、公开事件脱敏、文本、取消、失败后显式新消息恢复及QUOTA/AUTH/RATE_LIMIT/未知块/格式/流截断；真实适配器mock fetch验证旧v1签名、损坏/跨模型拒绝、max-token裁剪对齐、opaque delta/abort和源码门禁。后端42项单测通过。实际余额、收费模型/业务效果未验；线上尚未发布，旧任务未重放。
- **部署验证（2026-11-27）**：用户确认后117助手API/Worker已更新canvas-agent:messages-20261127-063146并healthy，MySQL/Redis正常；镜像内协议/恢复/错误回归通过，真实gpt-6.1-terra完成唯一工具调用和随机回执最终回复，运行源码与发布一致，API/Nginx未登录401。图片拆分效果与剩余额度未验，旧任务未重放。

### 129. Docker tmpfs 默认 noexec，Node 原生模块临时缓存无法映射

- **标签**：`docker` `tmpfs` `noexec` `node-addon` `DSH` `failed to map segment`
- **现象**：镜像内真实Harness初始化退出，尾部报原生binding不存在；查看完整attempts发现预构建.node文件已存在，但从TMPDIR缓存加载时failed to map segment from shared object。
- **根因**：离线测试用--tmpfs /app/data:rw,uid=10001,gid=10001默认noexec，原生模块loader将二进制物化到TMPDIR后dlopen不能建立可执行映射；不是Messages加载钩子或缺依赖，无钩子同样失败。
- **修复**：仅为本次隔离测试临时挂载显式加exec（--tmpfs /app/data:rw,exec,uid=10001,gid=10001），或使用授权范围内可执行缓存目录；不修改生产权限、依赖、不伪造原生binding。诊断先看完整预构建attempts，勿只看末尾local-build MODULE_NOT_FOUND。
- **验证**：2026-11-27同一镜像改测试挂载后真实DSH隐藏块、工具续轮、重启恢复、取消及分类全通过，服务错误单测通过，生产正常bind上真实网关工具探针也通过。

### 130. React act 回调返回异步订阅 Promise，未 await 导致整文件测试串联失败

- **标签**：`react19` `vitest` `act` `Promise` `SSE` `WebSocket` `测试隔离`
- **现象**：首个测试执行act(() => snapshot(...))后立即找不到新结果，后续测试全为空DOM，stderr提示You called act(async () => ...) without await。
- **根因**：snapshot订阅函数实际为async；简写箭头或自动修复后的return把Promise返回给act，使其进入异步scope。调用方未await，scope未关闭导致后续渲染与清理串联污染；不代表所有生产功能同时失败。
- **修复**：需要等待订阅完成时使用await act(async () => { await snapshot(...); })；同步派发使用块体且不返回Promise。不要忽略未处理错误、删用例或改生产异步订阅以适配探针。
- **验证**：2026-11-27助手结果身份引用新增用例改为显式await后，Panel八项及整批十八文件179项通过，后续测试不再为空。

### 131. Playwright dispatch_event 的 paste 默认不是 ClipboardEvent，clipboardData 丢失

- **标签**：`playwright` `browser` `paste` `ClipboardEvent` `DataTransfer` `React`
- **现象**：Chrome隔离探针dispatch_event('paste', {clipboardData})后上传未发生，pageerror为Cannot read properties of undefined (reading 'files')；相同DataTransfer的drop正常。
- **根因**：该Playwright版本的通用事件构造未为paste创建原生ClipboardEvent，初始化对象里的clipboardData不成为事件属性；React合成粘贴事件因此拿不到媒体数据。
- **修复**：用locator.evaluate在浏览器内构造new ClipboardEvent('paste', {bubbles:true,cancelable:true,clipboardData})并派发；需要真实系统剪贴板时使用授权的浏览器剪贴板能力和键盘粘贴。不要为探针伪事件修改生产上传或把无数据当成功。
- **验证**：2026-11-27改原生构造后，生产Composer成功优先读取PNG、面板仅一次上传并同步引用/@；Chrome pageerror=0。

### 132. Playwright route 单星不匹配查询参数里的斜杠，OSS 缩略探针误发真实网络

- **标签**：`playwright` `route` `glob` `OSS` `x-oss-process` `axios` `Network Error`
- **现象**：暖原图探针正常，冷缩略图一直为空；IntersectionObserver确认可见、资源池确实acquire，但mock请求计数为0并出现Axios Network Error。
- **根因**：route的单星不跨斜杠，OSS缩略查询含image/resize,w_160/format,webp，末尾*匹配不到整个URL；本地读取另会经getOssImageFetchUrl转为/oss-proxy，只有CDN route也不完整。
- **修复**：隔离探针对CDN及同源/oss-proxy批准路径都使用末尾**或精确谓词匹配，覆盖查询中的斜杠；先核对事件可见性、acquire及匹配计数，不为探针漏拦截改生产资源加载或忽略失败。
- **验证**：2026-11-27Agent生产组件/真实资源池Chrome探针改两类route为**后，暖图1请求、冷缩略1请求、冷原图浏览时1请求，关闭重开无新增，全部正常解码且pageerror=0。

### 133. Ant Modal portal 的外层 dialog 不在 modalRender 包装内，滚轮 contains 守卫漏标题区域

- **标签**：`antd6` `Modal` `portal` `modalRender` `ref` `wheel` `contains`
- **现象**：普通Agent面板Ctrl滚轮已拦截，但对Modal role=dialog派发的可取消滚轮defaultPrevented仍为false；只按modalRender包装contains检查漏掉弹框外层。
- **根因**：Ant Modal的role=dialog外层由库创建，modalRender只包内层内容，外层不是ref元素的后代；portal子树也可能晚于父effect挂载，一次读取ref为空就不装监听会永久漏拦截。
- **修复**：原生window capture/passive:false监听按弹框open安装，在事件发生时读取最新ref，区域取ref.closest('[role="dialog"]')或普通面板自身；关闭释放监听，普通wheel仅截传播保留默认DOM滚动，Ctrl/Cmd调用既有防浏览器缩放入口。
- **验证**：2026-11-27Panel/Messages共15项通过；Chrome实际Ctrl滚轮后DPR/innerWidth/visualViewport.scale不变，dialog/标题/输入meta事件均拦截，普通文本滚动保持，pageerror=0。

### 134. 山海读取字段与写入契约不同，CLI升级不改变PVC权限

- **标签**：`shanhai` `CLI` `gitlab_config_id` `PVC` `403` `env` `build-args`
- **现象**：用应用详情的gitlab_config创建同仓库新应用返回404“项目不存在或无访问权限”；变量组创建缺display_name报400，环境PATCH缺app_name报400；PVC列表可读但创建和StorageClass查询403，换新版CLI仍被拒绝。
- **根因**：gitlab_config是Serializer外键，创建时选GitLab SDK实际读取gitlab_config_id，单传前者会使用全局SDK校验另一实例的项目；变量组display_name及AppsPermission的app_name是写接口要求。PVC读取和创建权限独立，CLI沿用同一平台账号权限且没有PVC创建命令；pvc_mounts只是挂载配置。
- **修复**：操作前读取用户提供的shanhai-cli完整references/apps.md、env.md、resources.md、pod.md；应用创建把已核对外键映射为gitlab_config_id，变量组带display_name，环境/Service写入带app_name。不回灌完整GET；env构建/配额/命令块按文档成套保留，含凭据的运行变量关闭enable_platform_env，防作为build-args注入。CLI按平台manifest校验SHA256/大小，下载副本与现行manifest不同则使用另存的校验通过版本，不覆盖用户文件。PVC403交管理员开通创建/查看权限或创建专属卷，不用emptyDir或换CLI假装解决。
- **验证**：2026-11-30新助手应用615/环境1890与专属变量组1136创建并实际绑定，MySQL环境1889/组1135改1副本Recreate/3306；平台解析密码、URL反解、Fernet及Settings离线核对通过，两个部署窗口effective_allowed=true。现行CLI20261118-window-table完整性校验通过；PVC创建仍403、目标命名空间卷列表为空，未发起部署，真实依赖和业务测试明确待验。

### 135. 山海init直接拉Docker Hub超时，Ingress同步和监听需实测

- **标签**：`shanhai` `init` `ImagePullBackOff` `registry-vpc` `Ingress` `ALB` `HTTPS`
- **现象**：主镜像构建成功但Agent Pod停Init:ImagePullBackOff，mysql:8.4解析Docker Hub时Head连接超时；Ingress创建成功后地址暂空、HTTPS短暂404，HTTP直连ALB仍404但HTTPS已正常。
- **根因**：构建器能拉镜像不代表业务节点能访问Docker Hub；sidecar/init镜像未自动替换成平台制品仓库。Ingress保存/创建不等于Controller同步完成，不同监听的实际规则不能相互替代验收。
- **修复**：从已运行MySQL Pod事件核实实际registry-vpc制品地址，更新init保留原id及全部配置；取消原部署并确认terminal后发布，避免任务重叠。Ingress只用自身Namespace的Service，跨Namespace同域名按更具体路径走同ALB；查询同步事件并实测目标HTTPS/WSS，不以短暂404或HTTP结果断言HTTPS失败。无权限读取集群Ingress详情时不循环重试403。
- **验证**：2026-12-01任务90353取消后90360成功，UID10001可写PVC；Ingress1506的测试域名HTTPS/本地3015返回Agent JSON401，WSS/WS均Upgrade后拒绝无凭据；MySQL/Redis/真实模型探针通过。

### 136. DSH空session未物化JSONL，跨Pod恢复探针须产生事件

- **标签**：`DSH` `session/resume` `JSONL` `persistence` `PVC` `probe`
- **现象**：只initialize或working-directory/get后重建Pod，MySQL记录与PVC marker都在，但session/resume报session not found；原DSH_HOME只有profiles，没有sessions JSONL。
- **根因**：dsh-session-persistence-jsonl延迟物化空会话；初始化不创建session，只读工作目录可建立内存session却没有持久事件，关闭不会强制flush空session。并非PVC丢失。
- **修复**：按实际SDK契约，无模型探针用working-directory/get再set到runtime并set回原cwd产生事件；关闭后先确认sessions下存在JSONL，才做Pod重建和resume。勿伪造JSONL或靠重试resume创建历史；SDK不支持session/list，不猜方法。部署恢复要验证真实有事件的历史。
- **验证**：2026-12-01山海Agent实际PVC产生JSONL后重建Pod，MySQL专用session、marker、真实DSH session/resume均通过；没有模型请求和旧业务任务重放。

### 137. Query Devtools浮动入口遮挡助手发送，Enter成功不能替代鼠标验收

- **标签**：`TanStack` `ReactQueryDevtools` `Playwright` `click` `z-index` `elementFromPoint` `canvas`
- **现象**：助手已连接且发送按钮enabled，Playwright普通click仍超时；Enter可正常完成模型和前端工具链。按钮中心命中SVG path，初看类似画布水印。
- **根因**：完整祖先检查确认是Open Tanstack query devtools按钮，其fixed容器z-index100000、默认右下角，与助手composer发送区重叠。另有探针时序：新建会话API201后连接回调才清draft，过早fill会被清空。
- **修复**：先用elementFromPoint及祖先computed position/z-index/aria-label确定真正覆盖者，不猜SVG归属、不force click、不提高助手层级压过所有弹框。用ReactQueryDevtools官方buttonPosition，仅画布页改bottom-left；普通鼠标click重新验收。新会话测试等POST201、已连接及textarea可用后输入，只复用明确属于本次探针的draft，不覆盖用户草稿。
- **验证**：2026-12-01修复后按钮中心命中发送button，真实鼠标发送→前端catalog owner返回66条工作流→claim/ACK200→completed回复渲染→刷新恢复均通过，pageerror0；MySQL关联/回执与非空PVC JSONL核对通过，Layout lint/格式/类型检查通过。

### 138. 画布min-width大于可见窗口，按画布右沿避让仍被fixed助手覆盖

- **标签**：`canvas` `min-width` `viewport` `minimap` `fixed` `clientWidth` `zoom`
- **现象**：普通窗口小地图按助手宽度左移正常，1000px窗口仍被面板覆盖；实际画布rect宽1200、fixed面板右沿990，地图右沿约794位于面板内。
- **根因**：全局布局min-width1200使Editor视口屏幕右沿超出实际浏览器可见区域，fixed portal按可见窗口定位；只扣助手宽度不能统一两个锚点。滚动条还使clientWidth与innerWidth相差10px。
- **修复**：保留全局布局和OnTheCanvas层，将max(0,Editor viewport screen maxX-documentElement.clientWidth)除以当前zoom后从pageBounds.maxX扣除；用ResizeObserver订阅可见窗口宽度，卸载disconnect。助手展开再通过共享宽度CSS避让，收起复位，不改相机或文档来修UI。
- **验证**：2026-12-01真实浏览器1252/1440/1000宽各自展开/收起及缩放两端共8个布局通过，map中心命中真实canvas、固定164×96、面板间距和收起右边距约16px；类型/lint及固定UI源码回归通过。

### 139. MySQL容器日志不是SQL流水，TCP探针与池归还会抬高异常计数

- **标签**：`mysql` `performance_schema` `Aborted_connects` `tcpSocket` `SQLAlchemy` `Redis` `asyncio` `duration`
- **现象**：山海MySQL Pod日志有启动/ready但没有SQL记录；7条对话已完成，累计Aborted_connects2033/Connections2060、COMMIT/ROLLBACK各约5万。SQL digest平均不到1ms，却在Python调用中观察到数毫秒至数十毫秒；共享Redis累计XGROUP失败约1.9万。
- **根因/边界**：general_log/slow_query_log默认关闭，stderr仅error/startup；performance_schema statement计时不含客户端网络/连接池/事件循环。每5秒TCP readiness连接后不认证会抬高Aborted_connects，SQLAlchemy池归还可发ROLLBACK，两者不直接证明密码错误或业务事务失败。Redis commandstats属于共享实例累计值，BUSYGROUP是重复建组的命令失败，不等于业务执行失败。
- **诊断方案**：先核对日志开关、探针契约、当前锁等待与digest SUM_ERRORS，再做有界前后增量采样，并结合源码解释计数；通过Pod独立exec的同步投影/线程offload对照验证事件循环阻塞，明确不是线上Uvicorn全局lag。大timeline只输出事件类型、时间、usage数字及载荷大小，不输出用户文本/凭据/私有回放；Harness tool/result的call关联在message内，不假设与tool/call顶层callId同形。不要为取证开启全量SQL日志、重放业务或重置共享Redis计数。
- **验证**：2026-12-01山海只读20秒无新turn采样，Aborted_connects增4与TCP探针频率吻合（具体来源未直接归因），commit161/rollback164、锁等待0；Redis XGROUP增40且全部BUSYGROUP，与4slot/2秒循环相符，XADD/XACK0。最新会话WS投影中位约22ms，同步调用定时器迟到21–26ms、线程offload对照约1.2ms；6个性能相关运行源码与本地LF规范化SHA256一致。未修改运行服务，优化建议及7条对话分段耗时写入SHANHAI_DEPLOYMENT.md第9节。

### 140. 同一apply_patch重复Update File路径会丢失先前修改块

- **标签**：`opencode` `apply_patch` `Update File` `工具行为` `覆盖` `ImportError`
- **现象**：一次patch中同一路径出现多个Update File段，工具回报成功，但main.py先前的on_outbox接线、async_store.py的ContextVar/count_statement实现消失；后续测试出现ImportError，遗留partial调用也缺导入。
- **根因/边界**：本次工具观察到同文件的后续操作覆盖先前操作结果，不能以成功回执推定多个段全部叠加；更底层实现未确认。
- **修复**：一份patch中每个文件只出现一个Update File段，多个hunk合并到该段；必须分开时使用连续独立tool调用。发现覆盖后按当前文件内容重新补齐，使用Read/Grep核对接线与定义并执行相关回归，不覆盖其它既有增量。
- **验证**：2026-12-01重新补齐后导入和回归恢复，最终后端55项通过，main.py的on_commit/on_outbox及async_store的SQL计数与取消收尾均核对存在；后续patch遵守同路径单段。

### 141. PowerShell未引用Git标签解引用表达式会被当作脚本块

- **标签**：`powershell` `git` `rev-parse` `tag` `ScriptBlock` `encodedCommand`
- **现象**：执行git rev-parse v0.1.1^{}时，输出混入-encodedCommand/-inputFormat/xml并报ambiguous argument 'xml'；无法正确核对annotated tag指向。
- **根因/边界**：PowerShell将未引用的花括号部分解析为脚本块，原生命令收到PowerShell转换参数，而非完整Git revision表达式。此处命令失败不表示标签或发布引用损坏。
- **修复**：Git的花括号revision表达式整体引用，例如git rev-parse "v0.1.1^{}"；或用subprocess argv逐项传入。标签解引用核对失败先修shell参数，不重建标签或重复发布。
- **验证**：2026-12-01引用后标签与release/agent-v0.1.1-20261201均返回bc60b5c59742fcbad69a2d5ff8370a5093d64042，山海当前版本未变化。

### 142. 多副本离线压测叠加SQLite写线程池导致BEGIN IMMEDIATE超时

- **标签**：`sqlite` `OperationalError` `database is locked` `asyncio` `压测` `多副本` `ThreadPoolExecutor`
- **现象**：1000用户突发、8个Dispatcher各用8线程数据库执行器，SQLite BEGIN IMMEDIATE触发10秒写锁超时；出现受理失败和执行failed。补FIFO/投递/租约索引后独立执行器仍有11次锁超时。
- **根因/边界**：SQLite单写者，模拟副本叠加64个写线程并不会提升写吞吐；锁排队与宽扫描叠加。该离线环境不能代表生产MySQL或真实8个Pod的容量，增大并发不等于低延迟。
- **修复/诊断**：先聚合异常类别确认BEGIN IMMEDIATE锁等待；补队列查询索引，并在单进程模拟中共用有界8线程执行器验证状态机。保留--db-per-replica复现失败和未达SLO记录，不能通过加超时/无限重试隐藏失败，更不能取消收费任务或删生产互斥锁。生产改细粒度事务锁需独立真实MySQL竞争/故障测试。
- **验证**：2026-12-01共享有界执行器的1000身份fixture全部completed、各执行一次，但开始P95约21秒仍未达低延迟；独立执行器失败未标passed。后端回归与本地DSH工具fixture通过，无收费请求。

### 143. gh读取公开仓库遇到失效凭据时可只读访问公开文档

- **标签**：`gh` `github` `401` `Bad credentials` `webfetch` `README`
- **现象**：gh repo view mosquito/aio-pika返回HTTP401 Bad credentials，公开仓库本身仍可通过网页访问；猜README.rst路径又返回404。
- **根因/边界**：该gh调用的认证凭据无效，具体来源未确认，不代表公开仓库不存在。README后缀应从仓库实际目录核对，不能凭惯例猜。
- **修复**：公开只读研究用webfetch读取仓库页确认默认分支和README.md，再读raw源码；不修改全局认证、不打印token。私有仓库/写操作仍需用户修复gh认证，不能以匿名访问替代授权。
- **验证**：2026-12-01通过公开仓库页核对master/README.md，成功获取README和aio_pika/message.py，确认manual ACK与process异常reject默认语义。

### 144. RabbitMQ per-consumer QoS不能当已有消费者动态配额，默认DLX不保证可靠留存

- **标签**：`rabbitmq` `aio-pika` `basic.qos` `prefetch` `quorum` `dead-letter` `副本`
- **现象/边界**：适配初版在资源变化后再次调用global=false的basic.qos并拟称动态prefetch；默认DLX又拟称可靠留存。官方契约说明per-consumer配额应用于新注册消费者，quorum默认dead-letter-strategy为at-most-once；仅创建多个Rabbit Pod也不自动形成集群。
- **根因**：混淆本地执行槽与AMQP预取、队列持久化与死信转移可靠性、Deployment副本与Broker集群复制。未在真实Broker验收，不能凭mock通过推断线上行为。
- **修复**：启动consumer时设置有限prefetch，本地Condition负责自适应限流，降并发不关闭承载在途任务的通道；quorum需显式at-least-once dead lettering与reject-publish overflow，classic DLX标明best effort。HA核对稳定节点身份、集群加入、独立PVC及quorum成员；重连用新通道，旧delivery tag只能在旧通道ACK。
- **验证**：2026-12-01依据官方prefetch/quorum文档与aio-pika9.5.8源码修正配置；17项Rabbit/角色/探针离线测试通过，完整后端77项与本地DSHfixture通过。真实AMQP、磁盘、通道重连及HA仍待独立基础设施验收。

### 145. MySQL临时表重复引用触发1137，不能误判生产持久表SQL

- **标签**：`mysql8` `TEMPORARY` `1137` `Can't reopen table` `CTE` `fixture`
- **现象**：在现有Pod独立exec用连接级同名临时表影射业务表，FIFO窗口SQL因sessions的s/u别名重复引用报1137；生产服务未修改。
- **根因/边界**：MySQL同一查询不能多次引用同一TEMPORARY表，换别名也无效；持久InnoDB表没有这个临时表限制。
- **修复**：保留业务SQL，测试中重复引用的合成表用WITH CTE影射，其他表继续临时表；锁竞争用现有持久行的只读锁单独验证，临时表不跨连接共享。不得为探针创建持久测试表或输出业务身份/凭据。
- **验证**：2026-12-01真实MySQL10项候选锁/FIFO/global预算检查均true，无持久DDL/DML、模型或业务调用。

### 146. Uvicorn优雅SIGTERM后会重新抛信号，子进程退出负15不代表排空失败

- **标签**：`uvicorn` `capture_signals` `SIGTERM` `subprocess` `Linux` `returncode`
- **现象**：Linux离线HTTP排空已完成，但测试要求returncode=0失败。
- **根因/边界**：Uvicorn退出capture_signals后恢复原handler，并重新raise捕获的信号；subprocess可能返回-SIGTERM，而非0。
- **修复**：接受0或-SIGTERM，同时验证持久终态、在途回执完成、新请求拒绝及子进程结束。不能仅接受负15而跳过业务断言，也不改生产信号处理掩盖退出码。
- **验证**：2026-12-01Linux独立fixture的SIGTERM/主动维护两路径全部通过，claim/ACK在排空时成功，最终turn completed、operation succeeded。

### 147. K8s删除Pod即将端点ready置false，preStop不能保证新HTTP回执路由

- **标签**：`kubernetes` `EndpointSlice` `preStop` `drain` `Recreate` `readiness` `ACK`
- **现象/边界**：单Pod同时承载API/Worker，拟用preStop期间ready200保持浏览器ACK；官方终止契约说明删除状态端点ready=false，进程HTTP存活不等于Service新连接可达。
- **根因**：将应用探针状态与Pod删除控制器端点状态混淆；已建立连接与新HTTP连接也不同。
- **修复**：计划发布在Pod进入删除前主动loopback drain，拒新任务但保持在途claim/ACK路由；drained后才Recreate。preStop/SIGTERM仅兜底，同一次排空共享deadline，宽限包含hook和收尾；旧版无drain时需无在途维护窗口。不得宣称单副本无停机。
- **验证**：2026-12-01依据K8s官方终止文档更新发布步骤，LinuxHTTP夹具两条路径通过；实际ALB/K8s端点与长任务仍未验。

### 148. 工具token先于异步running提交存在，测试只等token会抢跑

- **标签**：`asyncio` `TestClient` `ThreadPoolExecutor` `token` `running` `fixture`
- **现象**：与压测同时运行的HTTP回执测试偶发operations空数组；无压测时通过。
- **根因**：服务先注册turn token再await持久running/租约检查；仅等待tokens非空不能证明工具操作已允许，CPU争用放大该时间窗。
- **修复**：测试同时等待token存在和持久turn=running，再调用真实工具边界；超时明确失败。不改生产状态机、不跳过fencing，不用增加固定sleep掩盖竞态。
- **验证**：2026-12-01修复测试前置条件后最终74项回归全部通过，生产工具授权规则保留。

### 149. 远端exec协议要求单JSON，探针多行JSON使成功结果解析失败

- **标签**：`exec` `stdout` `JSONDecodeError` `Extra data` `NDJSON` `fixture`
- **现象**：两个Linux离线检查已全部通过，各打印一行JSON；安全remote封装对整个stdout调用json.loads，报Extra data。
- **根因**：探针输出NDJSON，调用方契约是一个JSON文档；解析失败不证明被测服务失败。
- **修复**：探针返回结果对象，最后统一打印单个checks数组JSON，诊断走stderr。保持封装的严格解析，不吞掉异常或只取最后一行丢失检查。
- **验证**：2026-12-01汇总输出后remote正确解析SIGTERM/maintenance两组结果，全部布尔检查true。

### 150. 山海响应request_id每次变化，整包hash不能作为配置防并发修改依据

- **标签**：`shanhai` `request_id` `digest` `CAS` `配置` `AssertionError`
- **现象**：发布preflight保存变量接口整包摘要，configure再次读取时摘要不同并中止；平台尚未写入配置。连续两次只读获取发现只有request_id变化。
- **根因/边界**：request_id是每次HTTP调用的追踪元数据，不是变量内容版本；hash整个响应会把正常请求差异误判为配置漂移。
- **修复**：配置比对剔除request_id等已确认的请求元数据，保留content/value_from_items和真实版本字段。已有state先确认无写入intent、环境绑定摘要未变、当前变量正文与保存环境一致，再校准基线；配置/部署请求已提交时只读对账，不盲目重试或跳过内容保护。
- **验证**：2026-12-01确认仅request_id变化，修正摘要且无平台写入后configure成功；MainTask90721最终success，稳定变量和原绑定保留。

### 151. 已有CDP调试端口关闭，应先核对监听与专用profile再恢复

- **标签**：`playwright` `CDP` `ECONNREFUSED` `chrome` `9225` `profile`
- **现象**：发布后旧登录浏览器验收connect_over_cdp报ECONNREFUSED 127.0.0.1:9225；本地前端3015仍监听。
- **根因/边界**：当前没有9225监听或使用原专用profile的Chrome主进程，旧调试入口已结束；其他Chrome的remote-debugging-pipe不是可复用的HTTP端口，不证明应用或SSO故障。
- **修复**：分别核对前端/调试监听及Chrome主进程的debug/profile字段，不输出完整URL/凭据。确认原专用profile未占用后，用既有启动脚本和同一profile恢复入口并等待/json/version成功；不得群杀Chrome、复制Cookie/token或改业务登录流程。profile恢复后必须实际检查登录身份与目标旧会话。
- **验证**：2026-12-01恢复原canvas-shanhai-browser/9225，登录auth/me verified通过，旧会话两条completed、一条succeeded及两次首认证帧WS重连通过，新消息0。

### 152. 山海实际PATCH省略探针会清空，不能只依赖文档增量语义

- **标签**：`shanhai` `PATCH` `probe` `null` `文档偏差` `部署`
- **现象**：仅提交replicas/custom_affinity后，三探针从已有配置变null，配置绑定保护中止；文档称省略探针不动。
- **根因/边界**：当前平台实际更新行为与参考文档不同，底层实现未核实；应用配置变更尚未发布，不表示运行Pod探针已消失。
- **修复**：每次环境PATCH显式带原三探针并复读所有未允许变化的配置摘要。已发生清空时先对账唯一差异和当前版本，恢复精确探针，再发布；不回灌完整GET、跳过差异保护或假称参考文档等同运行事实。
- **验证**：2026-12-01恢复原ready/live探针并复读其摘要与原配置一致，再发布90743；双Pod READY、restarts0，运行入口与旧数据保留。

### 153. 山海exec每个argv最多4096字节，按字符切片不保证中文命令合法

- **标签**：`shanhai` `exec` `argv` `4096` `utf8` `400` `cleanup`
- **现象**：内联较长Python夹具exec返回400，远端目录尚未创建；finally无条件rmtree又报FileNotFoundError遮蔽原异常。
- **根因**：平台要求command最多64项、每项最多4096字节；单个长-c脚本超限，中文UTF-8字符可占多字节。初始化失败时资源不一定存在。
- **修复**：脚本按UTF-8字节预算3500切片，通过短-c入口拼接sys.argv后执行，同时检查总项数；清理前检查目录/已启动PID，保持精确UUID前缀和PID授权范围，不用ignore所有异常掩盖真正清理失败。
- **验证**：2026-12-01切片后实际两Pod离线8任务各执行4个，claim/ACK/隔离通过，夹具进程、临时SQLite和独立Redis前缀清理成功。

### 154. ReadWriteOnce限制节点而非Pod数，同节点多Pod可共享原卷

- **标签**：`kubernetes` `RWO` `ReadWriteOnce` `ReadWriteOncePod` `affinity` `多副本`
- **现象/误区**：因现有ESSD卷为RWO，直接认为只能单副本，忽略同节点多个Pod挂载路径。
- **根因/边界**：RWO是单节点读写，RWOP才是单Pod限制；不能把同节点共享等同跨节点RWX或节点故障容灾。CSI驱动/实际挂载仍须验证。
- **修复**：保留卷和数据，部署同节点多Pod时设可验证的required节点亲和、每Pod单worker/loopback，MySQL租约串行同会话；核对所有Pod节点、挂载、回放与跨副本领取/回执。跨节点需RWX或另行批准的会话迁移，不以emptyDir替代持久化。
- **验证**：2026-12-01两实际Pod在同节点共享原100Gi RWO卷均READY，原回放hash一致，两Pod分别离线DSH resume通过；隔离8任务各4个、峰值2并行。未验跨节点HA或生产MySQL并发吞吐。

### 155. DSH已打开会话不能再次resume，续轮探针须遵循每turn进程生命周期

- **标签**：`DSH` `session/resume` `already open` `RuntimeError` `Harness` `probe`
- **现象**：真实网关内存探针在同一个Harness内完成首轮后调用run(resume=True)，报SDK session is already open or opening；首轮成功，续轮未发起。
- **根因/边界**：session/resume用于在新runtime打开持久会话，不是已打开会话的下一次prompt。线上Harness每turn独立进程；夹具复用进程偏离生产生命周期，不是服务或PVC故障。
- **修复**：首轮结束关闭Harness，下一turn新建同session/DSH_HOME的Harness后start+run(resume=True)；不能删历史、伪造JSONL或对已打开session循环重试。失败尝试不计成功样本，私有错误仅输出安全异常类/定位信息。
- **验证**：2026-12-01两个实际山海Pod分别完成1/4并发各两轮，共两组20个成功turn，本地nonce工具与跨进程恢复通过；未调用画布业务API。

### 156. 容器内exec资源采样会触发真实auto降槽，RSS和CPU累计口径不可混用

- **标签**：`cgroup` `RSS` `PSS` `cpu.stat` `throttled_usec` `auto` `capacity` `observer`
- **现象**：单个DSH RSS约160MiB，4进程RSS合计约646MiB，但容器相对profiler基线只增加约393MiB；4并发平均0.59核仍有throttled_usec增量。测量清理后真实API limit从6降到4、空闲未立即恢复。初版CPU对两个turn进程ticks取max，漏算累计。
- **根因/边界**：RSS重复计共享页，PSS分摊共享，cgroup按页实际收费并含缓存/API/exec；CPU平均值掩盖启动峰值，节流计数不能直接当每任务墙钟。exec夹具共享线上容器quota与资源反馈；原auto只在健康且有需求时恢复。重建turn进程的CPU计数各自从零开始，必须按PID累计。
- **修复**：分别报告进程RSS/PSS/HWM、含profiler基线和容器增量、每PID CPU sum及cgroup usage差值；标注采样CPU下界/测量开销。精确清理后读取真实health容量和原数据，保留压力反馈，不重启或强制扩槽以隐藏影响；短样本不推算长历史/图片或千用户容量。
- **验证**：2026-12-01第二Pod4并发峰值485.13MiB、基线92.28MiB、关闭后约93MiB，CPU11.834秒/20.054秒、节流增7.231秒；两Pod健康且restarts0、原数据/源码一致、夹具进程/目录/表均清空。第二Podlimit4/ceiling6保留，未取消在途。

### 157. 增DB线程不等于增吞吐，SQLAlchemy溢出连接可能反复建连

- **标签**：`SQLAlchemy` `QueuePool` `max_overflow` `ThreadPoolExecutor` `MySQL` `24线程` `benchmark`
- **现象**：每实例8→24线程，入队256并发P95仍约475–480ms；原池size8/max_overflow8峰值只有16连接，每池累计新建134–136连接。线程槽等待减少，但线程内执行耗时变长。
- **根因/边界**：增加线程可把等待转移到连接池/数据库/锁/客户端处理；size+overflow是同时连接上限，overflow归还超过常驻容量时关闭，多波突发可反复建连。排他gate不会因线程增加变并行；不能凭原墙钟大多在等线程就断言线程是唯一瓶颈。
- **修复/诊断**：同Pod同SQL/负载按8→24→24→8做对照，分别记录槽等待、线程执行、checkout+ping、gate往返和新建/峰值连接；另测24线程/常驻24池。保留提交/fencing/有界槽，采样次数/非端到端边界明确，不将短测自动变线上配置。SQL往返含网络/执行/锁，分项P95不能相加。
- **验证**：2026-12-02实际MySQL6组无异常/global未越8，64真实读P95约120→91ms，256入队持平；24常驻池只新建24连接、256真实读约478ms。旧池24线程真实读checkout P95约100ms，常驻24约27–31ms；原数据/源码保留、夹具清空。线上API仍8线程。

### 158. 快照版本合批与读槽过小会使冷读退化，需同时验证热读和关键写

- **标签**：`snapshot` `batch` `asyncio` `semaphore` `cache` `cold-read` `MySQL` `benchmark`
- **现象**：快照增加版本查询/缓存、普通读限4后，真实双Pod256不同会话冷读P95约479→656ms；逐个归属读取完成后启动版本任务，batch拆小，SQL下降很少。热读虽改善，不能代表冷读。
- **根因/边界**：版本验证是额外查询，缓存未命中仍构建快照；读槽过保守降低冷读服务能力，多个正在执行的版本批次分散合并窗口。不能为低延迟复用已开始的旧版本读，否则提交后到达的新请求可能收到旧版本。
- **修复**：一个版本pump串行处理待收集批次，1ms有界收集/最多128session一批；版本读取开始后新请求进入下一批。8总槽下普通读6/后台1，保持关键写余量；同版本合并构建，缓存有界且每次MySQL确认。按真实两个Pod独立进程测冷/热/重复/混合关键写，保留初次退化，不靠只报热读或无界扩线程。
- **验证**：2026-12-02最终双PodB→C→C→B短样本，256热读P95中位471→155ms、入队343→278ms、冷读竞争下关键写352→16ms；不同session冷读481→497ms未明显改善，64冷读仍约慢10%。本地84项全量及新增投影等价用例通过，运行服务/数据保持，夹具清理。

### 159. 山海修改reference触发构建块整块覆盖，缺reference_type会500

- **标签**：`shanhai` `PATCH` `reference` `reference_type` `IntegrityError` `构建配置`
- **现象**：只带replicas/reference/三探针保存环境，返回500 `Column 'reference_type' cannot be null`，部署尚未提交。
- **根因**：env update的构建块任一键触发整块写入，reference_type/dockerfile非空；multi_platform/enable_registry_cache/platforms等省略也会清空。不是每个PATCH字段独立增量。
- **修复**：先GET环境和任务对账是否部分保存；确认配置未变、无部署后，带原reference_type/dockerfile/multi_platform/enable_registry_cache/platforms以及原build_queue/enable_platform_env整块，仅reference换新值，明确三探针。持久intent区分原失败和修复请求，复读所有未授权字段及变量/网络摘要，不能无脑重试或回灌全GET。
- **验证**：2026-12-02首次请求拒绝后复读无字段变化，补齐原构建块保存4副本和独立发布分支成功；变量/存储/网络保持，最终发布90934成功。

### 160. RWO同节点扩副本可能因CPU requests不足Pending，不能靠limit或等autoscaler

- **标签**：`kubernetes` `RWO` `replicas` `requests_cpu` `Insufficient cpu` `NodeAffinity` `GOATScaler`
- **现象**：测试2→4副本，每Pod request500m/limit2核，只有2个就绪；另外2个无node，FailedScheduling `1 Insufficient cpu`，其余节点taint/affinity不匹配。GOATScaler无匹配nodepool，发布健康步骤失败。
- **根因/边界**：调度依据节点可分配资源减已预留requests，不按空闲CPU或limit；RWO硬亲和固定已有卷节点，新增其他节点不能解决这一约束。limit2核不是每Pod保底2核；配置replicas4/updated4不等于ready4。
- **修复**：核对应用级Pod/工作负载/精确事件、已运行新版本源码和数据；不移除卷亲和/删其他业务/绕集群权限。由用户选择同节点扩资源或降低CPU保障；本次用户确认request250m，等失败任务终态再成套提交四配额、保留limit/内存/三探针，排空已运行Pod，唯一发新部署并验4就绪。保留失败记录，后续生产8副本独立规划。
- **验证**：2026-12-02任务90919仅2/4并健康失败；用户确认request250m后90934成功，4Pod同节点READY1/1/restarts0、源码/原数据/回放hash一致、登录/WS及离线resume通过。聚合request1核/2Gi、limit8核/8Gi，不等于独占8核或跨节点HA。

### 161. 山海默认应用列表只含成员应用，业务上游须以运行Nginx路由确认

- **标签**：`shanhai` `apps` `relationship` `nginx` `proxy_pass` `403` `logs`
- **现象**：CLI apps list只返回6个成员应用，未见画布业务后端；按aigc名称搜索找到的后台并非前端实际上游。工作负载status可读，但Pod列表和事件被403拒绝。
- **根因**：应用列表默认按owner/成员过滤；REST支持relationship=all用于发现（CLI无此flag）。不同接口权限不同，应用可发现或status可读不代表有Pod/日志权限；应用名不能代替运行代理路由证据。
- **修复/诊断**：用文档支持的GET /api/cicd/apps/?relationship=all&auto=<关键词>发现应用，再从有权限前端Pod的nginx -T仅提取location/proxy_pass确认上游。目标Pod/日志403时请求应用只读成员权限，不通过其他工作区exec、集群接口或凭据绕过；前端access日志仅证明路径/时间/HTTP状态，不证明具体任务关联或结果落库。
- **验证**：2026-12-02目标业务站运行代理指向arti-service-test域名，对应arti-service/arti-app-test；已读前端3Pod日志，生成提交及后续运行查询HTTP200。arti-service及arti-scheduler的Pod读取无权限，arti-service事件明确403，内部回写日志和根因仍待授权验证。

### 162. Nginx访问日志时区与浏览器Resource Timing容量会造成时间线漏查

- **标签**：`nginx` `timezone` `UTC` `logs` `CDP` `performance` `ResourceTiming`
- **现象**：按北京时间13–14点和+0800过滤山海前端日志，三Pod均无匹配；已有Chrome的performance资源记录只有250条且不含最近画布请求。
- **根因/边界**：运行Nginx日志实际使用+0000，不能按操作系统或用户时区猜测；浏览器Resource Timing缓冲区达到默认250条，不能把无记录当作请求未发生。访问日志没有请求正文，仍不能据路径和时间确认具体run。
- **修复/诊断**：解析日志自带时区，再统一转换为+08:00与MySQL事件时间对账；先检查日志日期/时区、首末时间及资源条目数。历史取证用已保留访问日志，后续精确采样用CDP Network按requestId关联且只保留脱敏元数据；不为补历史清空缓冲或伪造旧请求。
- **验证**：2026-12-02转换+0000后三Pod可见13:39–14:00持续run/detail查询，14:00:02查询、14:00:03保存与Agent14:00:02.620成功观测相邻；原浏览器250条历史资源缺最近请求，精确恢复触发点仍不能仅凭access日志证明。

### 163. Vitest清mock不清模块观测缓存，重复run UID会污染恢复回放

- **标签**：`vitest` `vi.clearAllMocks` `Map` `cache` `terminal` `replay` `scope`
- **现象**：两条隔离回放复用同run UID时，后一条恢复用例可能直接继承前一条成功；新增终态守卫后参数化切会话用例确认查询变0次，误像生产恢复失效。
- **根因**：vi.clearAllMocks只重置mock调用，不清生产模块级Map；组件卸载和清localStorage也不清内存观测。终态保护正确拒绝同UID后来的running，复用身份的用例没有真正从queued开始。
- **修复**：普通参数化用例使用独立canvas/run身份；必须复用真实档案身份的回放在用例收尾切换并恢复测试store scope，让生产隔离入口清缓存。恢复用例显式断言起始running/0图、准确原UID查询次数及终态输出；不移除终态守卫或改生产缓存迎合测试。
- **验证**：2026-12-02同/跨画布切会话两用例均通过；原#49两条生产owner隔离回放通过，恢复起始running/0图，原恢复读加一次精确UID确认后4图及保存调度成立，严格未处理异常检查开启。

### 164. Node unref超时定时器不能保证纯Promise流探针完成

- **标签**：`node24` `unref` `setTimeout` `top-level-await` `SSE` `mock-fetch`
- **现象**：生产适配器的离线超时探针停在await，Node警告Detected unsettled top-level await并退出，TIMEOUT断言未执行。
- **根因**：mock fetch只有未完成Promise和abort监听，没有真实socket句柄；idle timer调用unref后不保活事件循环，Promise自身也不保活，因此进程可在超时触发前退出。
- **修复**：承担请求完成边界的idle timer保持ref，在finally clearTimeout并abort自有controller；若确需测试unref行为，夹具须明确提供生命周期句柄，不能让未执行断言冒充通过。
- **验证**：2026-12-02NewAPI生产adapter字节分片SSE/超时/取消探针完整通过并退出0，真实DSH loopback超时和进程取消也通过，所有自有定时器在收尾释放。

### 165. NewAPI finish后usage尾帧可能保留空choice

- **标签**：`NewAPI` `SSE` `usage` `finish_reason` `MALFORMED_RESPONSE` `DSH`
- **现象**：wire及离线夹具通过，生产adapter真实DSH工具探针却在约2秒内报MALFORMED_RESPONSE；HTTP200、SSE及DONE均存在。
- **根因**：实际新入口在tool_calls/stop结束帧后追加usage，仍带choices:[{index:0,delta:{}}]，并非标准示例中的choices:[]；严格finish后choice拒绝规则误伤纯计量尾帧。
- **修复**：仅允许finish后带合法usage、index0、空delta且无新finish的尾帧，保留finish后文本/工具、重复finish、非法index/usage和DONE后数据拒绝。脱敏wire只记录字段/长度/协议值，不输出Key、模型内容或私有推理；增加实际尾帧形态的生产adapter及真实DSH夹具回归。
- **验证**：2026-12-02修复62aed3e后本地真实两轮工具/new nonce/跨进程恢复8.873秒通过，山海91180发布成功，远程新Pod两轮13.749秒通过；四Pod源码/配置与健康验证通过，画布业务请求0。

### 166. DSH切provider恢复会追加模型选择与空种子事件，整JSONL hash不能代表历史损坏

- **标签**：`DSH` `resume` `provider` `JSONL` `SHA256` `model/selection` `session/end-seed`
- **现象**：发布后原PVC文件hash全部一致，但切arti-newapi恢复专用离线会话后整JSONL hash变化，持久基线断言失败；数据库计数和marker未变。
- **根因**：真实SDK首次恢复追加model/selection，下一次恢复追加空session/end-seed；这是追加事件，不是删除或改写原历史。以整文件hash冻结可追加JSONL误判恢复副作用。
- **修复**：保留原基线，不重写JSONL或直接更新hash掩盖差异；逐行构建前缀hash找到原完整内容，严格验证新增仅预期provider/model选择或空end-seed，确认无新模型/工具消息。immutable marker仍整文件hash，业务计数及原session仍独立核对。
- **验证**：2026-12-02山海四Pod离线resume全部成功；原9行前缀hash一致，后续仅model/selection与空session/end-seed两行，原sessions12/turns10/operations26/events234保持，未发模型或业务请求。

### 167. Vite带时间戳模块与裸URL动态导入会创建两份资源单例

- **标签**：`vite` `HMR` `dynamic-import` `CDP` `singleton` `cache` `scope`
- **现象**：生产scheduler已下载3张图，但隔离历史组件始终空白；探针裸URL取得的store为空，另一带?t=时间戳模块有3条资源，scope分别为用户scope和default。
- **根因**：Vite转换后的依赖URL包含HMR时间戳；探针另import不带查询的路径，浏览器把两种URL当两个ES模块，创建独立singleton。给一份setScope不会设置实际scheduler使用的另一份，不能据此判断生产缓存不共享。
- **修复**：诊断或隔离预热先从真实组件依赖/Resource Timing取得实际已加载模块URL，再精确动态import同一URL；容量不足的Timing须结合模块响应确认。长驻旧HMR标签先保留现场，最终生产模块验收使用新隔离页或用户允许的正常重载，不改生产缓存key/作用域迎合探针。
- **验证**：2026-12-02精确复用实际模块后40轮历史可见图片全部共享3个canvas scheduler暖资源，重新挂载新增下载0，迟到画布/助手合并1请求，pageerror0。

### 168. DSH跨adapter会移除私有replayState，不能把无envelope错误当历史丢失

- **标签**：`DSH` `forAdapter` `NewAPI` `Stargate` `UNSUPPORTED_CONTENT` `replayState` `reasoning`
- **现象**：切NewAPI后实际旧会话约0.7秒失败，诊断为reasoning history has no validated replay envelope；私有JSONL却仍有完整deepseek-messages v1、signature及redactedData。
- **根因**：固定dsh-llm.forAdapter在不同adapter派发前移除旧source.replayState，保留canonical reasoning；新Chat serialize无法验证来源并在HTTP前拒绝。模型名相同不代表协议/adapter身份相同，公开脱敏事件也不能代替私有结构诊断。
- **处理**：只读关联turn错误/时间/operations和JSONL字段形态，核对持久文件与adapter边界；不用删除reasoning、伪造envelope或放宽SSE换成功。不可迁移历史继续原Messages provider/原模型；上线前盘点实际活跃历史并安排路由，恢复或部署变更另获授权。
- **验证**：2026-12-02实际会话2次失败均UNSUPPORTED_CONTENT、operations0，24条旧消息含2个opaque/1个签名；生产源码hash正确。本地真实DSH同模型跨adapter连续2次拒绝，模型/工具调用不增加、原JSONL前缀不变；显式回原provider后原私有块逐字段回放成功，公开事件无泄漏。未重发线上用户prompt。
- **后续用户决策**：同日用户明确要求所有会话统一NewAPI、注释停用旧调用。按历史source.provider仅从新请求投影排除旧协议推理，保留原JSONL、可见文本和工具/call ID/回执；新协议回放校验不放宽。Settings及patch固定新接口，旧hook和旧探针停用；85项单测、实际DSH合成签名/opaque历史连续恢复及原字节前缀验证通过，未部署。此为授权的有损私有推理投影，不是无损协议转换。
- **发布验证**：统一接口修复c5e87ae已通过MainTask91307部署，4Pod健康、43文件摘要一致；实际失败会话隔离副本的24条历史、23组工具回执和6条文本投影恢复成功，原5份JSONL hash不变。真实NewAPI两轮新nonce/工具/独立进程恢复10.546秒通过，原用户prompt未重发。

### 169. 发布探针并行写同一state会丢更新，pending不是已完成

- **标签**：`release` `state` `read-modify-write` `parallel` `lost-update` `pending` `cleanup`
- **现象**：两个验收均成功，但并行加载/保存同一JSON state后browser_checks字段消失；另一处collect返回pending并退出0，按退出码串接cleanup触发前置断言。
- **根因**：完整state的读改写无锁，两份旧快照最后写入覆盖先前结果；collect的退出0表示读取成功，pending仍为业务未完成，不能据退出码判定passed。
- **修复**：同一发布state的写操作串行执行，独立输出可并行但由一个协调器合并；必要时用覆盖整个读改写的锁或版本CAS。pending只再次读取既有探针结果，不重新启动；显式确认passed及进程退出后再清理精确PID/文件，不放宽cleanup断言或盲重发部署。
- **验证**：2026-12-02顺序重验浏览器并保存后，实际历史/fixture/browser/runtime/gateway结果均保留；只收集原探针即两轮通过，随后清理成功。MainTask91307 completed，原历史及数据库计数一致。

### 170. NewAPI可选reasoning_items加密推理尾块被Chat字段白名单拒绝

- **标签**：`NewAPI` `SSE` `reasoning_items` `encrypted_content` `UNSUPPORTED_CONTENT` `optional` `allowlist`
- **现象**：c5e87ae/91307发布后两个新会话18:08:48、18:09:55分别约4.9/6.6秒失败，operations0；JSONL固定诊断unsupported response content field。四Pod健康且43份源码摘要一致，不能由READY或一次合成工具成功宣称真实协议全面兼容。
- **根因**：runtime/newapi.mjs:235-238仅接受role/content/reasoning_content/tool_calls；新上游部分响应在结束前附带delta.reasoning_items=[{id,type:'reasoning',encrypted_content,summary:[]}]，被当成未知非空字段拒绝。HTTP200、SSE、可见文本、finish及DONE可同时完整；该字段可选，验收样本未返回时会通过。与旧adapter历史envelope缺失不是同一错误。
- **处理方向**：按实际字段schema补新协议私有推理接收/持久及回放契约，公开事件继续脱敏；不能无条件忽略所有未知字段或删除持久推理。仅移除reasoning_items的内存对照可用于确认拒绝点，不等于已授权有损新协议处理或生产修复。后续需覆盖字段有/无、与工具共存、恢复/公开隔离及错误/截断守卫，再单独部署验证。
- **验证**：2026-12-02四次有界合成模型请求中三次带该字段并复现同一错误，一次无该字段通过；最后一次只在内存投影删除该字段，同一真实响应translate得到stop。只记录字段名/类型/长度，未输出id/加密值/用户内容；工具执行和画布请求0，原失败prompt未重发。本轮仅完成诊断，生产代码/部署未改。
- **修复验证**：用户随后授权修改，本地为每个完整reasoning item生成空reasoning块，在canvas-newapi-chat v1对应blocks[].reasoningItem保留id/type/encrypted_content/summary；严格校验schema、唯一ID、空块对齐和原provider/模型，恢复投影原条目且不mutate。DSH assembler按块保留/裁剪metadata，公开事件原脱敏规则过滤；未知字段不全面放宽。生产adapter回归、真实DSH两轮工具/跨进程JSONL恢复/公开隔离及非法/截断不执行工具检查、85项后端单测通过；本地真实NewAPI两次合成请求观察到加密条目并回传原条目，两轮stop，业务请求0。尚未提交或部署此修复。
- **完整对话及发布验证**：用户要求先测后提交部署，本地完整HTTP/WS后端真实网关2会话10轮全部完成，3条opaque接收持久/11次原条目hash回放、工具claim/重复ACK及后端重建恢复通过。授权后提交8c837dc，山海MainTask91405/AppTask91380成功，四Pod主动drain后替换、44源码摘要/配置/健康一致；新Pod隔离完整后端10轮/12次真实模型请求、2条opaque/10次回放通过，53.777秒。实际MySQL/Redis依赖、Service、登录/旧会话WS及四Pod离线恢复独立通过，原数据库14/14/26/256与7份JSONL保持，自有探针精确清理。完整对话数据用临时SQLite，不将其冒称生产MySQL/Redis写链路或真实媒体验收；回退依据91307/c5e87ae，未回退。

### 171. Playwright Python回调的默认捕获参数会被Request覆盖，wait_for_function返回函数会执行它

- **标签**：`playwright` `python` `route` `lambda` `Request` `wait_for_function` `callback`
- **现象**：route循环使用lambda route,body=body时，fulfill报Object of type Request is not JSON serializable，模块加载挂起；另用wait_for_function('DOM条件 && window.callback')时意外调用业务快照回调并传null，报Cannot read properties of null。
- **根因**：Playwright按handler签名传route/request，第二形参即使有默认值仍被Request覆盖；wait_for_function对表达式返回的函数会调用它，而非只判断存在。两个探针偏差不证明应用或业务回调损坏。
- **修复**：路由闭包用lambda route,request,body=body或工厂生成单参handler；等待存在用typeof window.callback==='function'明确返回布尔。API拦截按URL路径锚定，避免误拦/src/api源码；隔离探针把既有遥测也拦成本地响应，保持真实业务请求0，不改生产代码迎合探针。
- **验证**：2026-12-02修复独立Chrome探针后，生产CanvasAgentPanel在3种宽度×4种状态及加载切换全部通过，30轮长消息保留、聊天几何/滚动不变、pageerror0；所有隔离页面与浏览器收尾，未发模型或画布业务请求。

### 172. 暂存全工程回归缓冲输出，外层超时不等于用例失败

- **标签**：`vitest` `spawnSync` `project-full` `staged` `timeout`
- **现象**：`node scripts/canvas-test-run.mjs --staged` 打印门禁自测后无增量输出，360秒外层超时，未产生最终结论。
- **根因**：门禁通过 `spawnSync` 缓冲 Vitest 输出，子进程返回后才打印；本次全工程 Vitest 用时约363秒，尚不含门禁自测及指纹检查。
- **处理**：确认本次子进程已退出后，用更长的外层超时重新运行原命令（本次900秒），不修改用例、配置或门禁范围。分别核对 `automationPassed` 和 `missingBrowserScenes`，不能仅看退出码。
- **验证**：2026-12-03全工程6,574项通过、4项既有TODO，门禁因34个真实场景未验而退出1。仅更新进度文档后再次运行，自动结果按同一指纹复用，真实场景门禁仍生效。

### 173. 认证冒烟探针缺少作用域标头会先返回 422

- **标签**：`HTTP` `auth` `smoke-test` `422` `401` `namespace`
- **现象**：上线后健康检查和回执回归均通过，不带凭据的认证探针却返回 422，未得到预期的 401。
- **根因**：该端点先校验项目与命名空间作用域；探针用了与服务契约不符的标头，未到达凭据校验。
- **修复**：只读检查按服务实际契约提供有效的 `x-project-id` 与 `x-namespace-id`，仍不发送凭据；不要放宽认证、接受 422 代替 401 或重复部署。
- **验证**：修正探针标头后实际 HTTPS 入口返回 401；四副本健康和三项隔离回执测试通过，未修改服务源码或重发部署。

### 174. Web 大套回归并行运行会干扰后端短时限测试

- **标签**：`vitest` `unittest` `asyncio.wait_for` `timeout` `并行回归`
- **现象**：Web 画布大套回归与 Agent 后端全量同跑时，两项 outbox 性能测试在既有 0.5 秒等待处超时，日志同时出现多个 asyncio 慢任务告警。
- **处理**：先查失败栈和改动范围；待高负载套件结束后原样单独复跑后端全量，不放宽等待或跳过用例。若单独仍失败，继续按真实回归排查。
- **验证**：2026-12-03 Web 5,419 项通过，后端单独运行 86 项通过；测试时限未改。

### 175. 模型网关可能拒绝恢复历史中的加密推理

- **标签**：`NewAPI` `reasoning_items` `encrypted_content` `HTTP 400` `DSH` `resume`
- **现象**：新请求正常，恢复旧会话时在 SSE 开始前返回 HTTP 400，提示无法校验加密内容。不能由此认定凭据失效或确定是哪个组织或路由发生了变化。
- **定位**：在隔离副本上做合成对照，仅改变出站请求是否携带加密推理条目；保留条目时返回 400，移除后返回 200。保留工具调用及配对回执，避免把工具历史结构变化误判为原因。
- **修复**：正常首发保留有效回放；只有携带加密条目且流前明确收到加密校验拒绝，才在同一模型补试一次。只从出站副本去掉加密条目及因此变空的消息；保留可见文本、普通推理及调用/回执。取消、其它错误或流已经开始时不走此路径；不改写持久历史或暴露上游原文。
- **验证**：2026-12-03，本地适配器和真实 DSH 配合模拟网关的跨进程恢复通过，原 JSONL 字节前缀不变，既有工具未重复派发。线上仅做了合成对照；修复当时尚未部署。

### 176. 共享模型网关的加密推理绑定上游资源，按单一 400 文案补试不完整

- **标签**：`NewAPI` `reasoning_items` `HTTP 400` `resource affinity` `tool receipt`
- **现象**：补试修复发布后，同一会话两项只读工具已成功，之后模型请求仍被拒绝。上游有“无法验证加密内容”和“条目由不同资源创建，需使用原资源”两种拒绝，后一种不命中原文案条件。
- **定位**：保持同一入口、模型、凭据和工具配对；隔离副本的两种请求形状（新用户消息、末尾工具回执）只省略加密条目，即从 HTTP 400 恢复为 HTTP 200 和完整 SSE。受影响的是上游私有推理的可移植性，不能用 Agent 换进程或密钥失效解释。
- **修复**：共享路由无同资源保证时，出站请求从首次发送就使用完整可移植上下文：用户消息、可见回答、兼容普通推理、原工具调用和回执。保留服务端私有加密条目及历史字节，省略纯加密空消息。不再依赖错误文案或重派业务操作。
- **验证**：2026-12-03 本地 HTTP/WS 串实际网关，2 会话 10 轮、12 次模型请求、0 HTTP 错误；同批双工具、跨进程与后端重建后记忆验证通过。2 条实际加密项私有持久、出站 0，模拟网关回归与后端 86 项通过。

### 177. Vitest 模块 spy 没有给目标导出提供 mockResolvedValueOnce

- **标签**：`vitest` `vi.mock` `spy` `mockResolvedValueOnce` `importOriginal`
- **现象**：部分模块替身依赖 `vi.mock(..., { spy: true })` 时，测试在安排异步返回值处报 `mockResolvedValueOnce is not a function`，尚未执行被测业务逻辑。
- **处理**：先用 `vi.isMockFunction` 确认导出是否真是 mock。需要保留同模块其余导出时，用 `vi.mock` 的 `importOriginal` 工厂展开原导出，仅把目标包装成 `vi.fn(original.fn)`，再用 `vi.mocked(fn).mockResolvedValueOnce(...)`。`vi.mocked` 只提供类型提示，不创建替身。
- **验证**：改用显式包装后，发送与来源解析的 19 项直接用例通过；合并后正式自动回归亦通过。

### 178. PowerShell 解析含凭据的部署 JSON 失败可能把输入写进错误诊断

- **标签**：`PowerShell 5.1` `ConvertFrom-Json` `encoding` `secret` `deployment`
- **现象**：外部程序返回含部署变量的 JSON，PowerShell 解析因编码失败时，错误诊断可能附带原始输入。管道未显式打印不等于变量值没有出现在日志。
- **处理**：用同一 Python 进程捕获子进程字节、显式按协议编码解码并在内存内解析。失败仅输出类别或退出码，成功仅输出允许公开的字段；不打印原始响应、命令的凭据参数、异常携带的输出或环境字典。若疑似已记录凭据，按用途协调轮换，先区分可直接重发的访问密钥与解密既有数据的密钥。
- **验证**：改用内存解析和脱敏字段后，完成部署变量及发布后检查，未输出变量原值。

### 179. 同系列模型别名在不同网关不通用，可能返回 HTTP 403

- **标签**：`model-id` `gateway` `HTTP 403` `param: model` `SSE`
- **现象**：相同凭据在同一 Chat 地址能调用基准模型，但另一个模型 ID 返回 403，并指定 `param: model`。别名拒绝不等于 Key 整体失效，也不代表该系列模型全部不可用。
- **定位与处理**：固定地址、凭据、短文本和流式开关，比较有依据的模型 ID；对可用 ID 再补回常用参数，核对实际响应的模型名、结束原因和流结束标记。将验证通过的 ID 配在本地进程环境，无需另造变量或改适配器。
- **验证**：带部署后缀的 ID 正常完成，短名及另一客户端使用的前缀形态仍被拒。本地 Agent 隔离双工具回执、重启续接和合成图识别通过；模型单次未自主选工具不等于网关不支持函数调用。

### 180. 钉钉表格画布与文档虚拟渲染不能用 DOM 文本判断资料完整性

- **标签**：`钉钉` `canvas` `iframe` `checkpoint` `virtualization` `CDP`
- **现象**：登录后表格看得到文件卡片，但 DOM 没有对应的链接；复盘文档 DOM 只显示已经渲染的段落，漏掉折叠表和图。CDP 截图裁剪还可能改变后续观测到的视口，使原来的点击坐标失准。
- **处理**：优先使用授权的官方导出；若导出不开放，核对已授权页面的正文快照和待应用增量，按类型展开表格富文本、文档表格与脑图树。捕获只保留必要正文，勿落盘完整会话响应或记录认证字段。嵌入图用页面原有权限获取并和文档段落／表格行逐一对账。坐标探针独立确认当前 viewport、iframe 边界和 DPR，结束后清理 override。
- **验证**：2026-12-04 本次目录确认 8 个子资料入口，8 份正文均核对到无待应用增量，469 个图引用与 466 个去重媒体文件校验一致。

### 181. 山海旧 CLI 能部署但没有发布窗口预检命令

- **标签**：`shanhai` `windows` `version` `window check` `effective_allowed`
- **现象**：环境状态和 Pod 命令能正常执行，`window check` 却返回「未知命令」。这是客户端功能缺失，不代表发布窗口放行或拒绝。
- **处理**：执行 `shanhai version`（子命令，不是 `--version`）核对实际二进制，按绝对路径使用来源和校验和已确认、支持 `window check` 的 CLI。以预检的 `effective_allowed` 为准；不可用时使用官方平台预检，不省略窗口检查。
- **验证**：2026-12-04，旧版 `b83fe67` 缺该命令；已校验的 `20261118-window-table` 成功读取测试环境窗口，之后构建与部署成功，4 个新副本通过健康检查。

### 182. RapidOCR 3.4.2 使用旧日志参数会在模型加载前失败

- **标签**：`RapidOCR` `ONNX Runtime` `Global.print_verbose` `Global.log_level` `OCR`
- **现象**：传 `Global.print_verbose` 实例化时，报 `ValueError: Global.print_verbose is not a valid key.`，未进入本地识别。
- **处理**：核对已安装版本的 `rapidocr/config.yaml`，3.4.2 使用 `Global.log_level: error`（或其列出的级别）；不要误判为模型文件、中文识别或运行时问题。
- **验证**：2026-12-04，3.4.2 + ONNX Runtime CPU 修改参数后完成 8 张本地原图测试。OCR 仍可能交错相邻文字或误读数字，需回原图核验。

### 183. Windows Vitest 广域回归中保存回执单跑通过、批量偶发失败

- **标签**：`windows` `vitest` `WebCrypto` `UV_THREADPOOL_SIZE` `setImmediate` `canvas`
- **现象**：画布 511 文件回归等待基础保存回执或标记回绑未及时满足，两个测试文件单跑通过。仅降低 Vitest fork 数后失败点改变。
- **排查与处理**：对照未合并的同范围基线，检查等待是否用固定次数 `setImmediate` 轮询而实际路径还依赖 Node WebCrypto 异步摘要。可对该次进程设置 `UV_THREADPOOL_SIZE=16` 后原样执行完整门禁；这只是调度对照，不能单凭一次成功判定根因或放宽断言。
- **验证**：2026-12-04，合并候选完整自动门禁 7,197 项通过、0 失败、4 项既有 TODO。真实场景仍列未验；未改用例、门禁、依赖或项目配置。

### 184. Windows Vite 依赖预构建写盘被拒绝，ready 后仍退出

- **标签**：`windows` `vite` `esbuild` `deps_temp` `Access is denied` `dev-server`
- **现象**：Vite 已打印 ready，但 esbuild 写 deps_temp 文件时报 Access is denied，进程随后退出；单独迁移 cacheDir 仍复现。
- **处理**：仅本地用 createServer 覆盖 cacheDir 到可写临时目录下的 `node_modules/.vite`，并设置 `optimizeDeps.esbuildOptions.write=false`，用 onEnd 让 Node 写回 esbuild 的绝对路径输出。依赖扫描的虚拟 `<stdout>` 必须跳过。不要修改共享依赖、ACL 或项目配置。
- **验证**：2026-12-07 本地 3015 保持监听，画布页、修改后的历史模块和其预构建 JS 均返回 200，启动错误日志为空；不据此判定业务端到端通过。

### 185. DSH 发给网关的最后一个消息不一定等于调用方原始正文

- **标签**：`DSH` `NewAPI` `fixture` `system` `tool_call_id`
- **现象**：本地 NewAPI 夹具按最后一条消息和原始问题全文严格比较，断言失败被网关适配包装成服务异常。依据 `role` 检查后，实际问题仍在请求中。
- **处理**：测试按角色定位用户正文和系统约束，再以 `tool_call_id` 精确匹配工具回执并校验结构化内容；不要断言无关的消息顺序或完整包装文本。不要为夹具改生产提示封装。
- **验证**：实际 DSH 通过本地 NewAPI 夹具发送画布帮助规则和用户问题，执行一次只读帮助调用并返回对应回执；无线上流量。

### 186. 画布默认会话的空响应不能用从未打开过的画布构造

- **标签**：`canvas-agent` `default-session` `TestClient` `smoke`
- **现象**：发布后四个容器均健康，但隔离冒烟把首次进入的画布当成空会话，四个容器都在 `session is None` 断言失败。
- **处理**：首次调用会自动绑定预留会话。用临时 SQLite 先激活会话、再删除最后一个会话，随后再次调用才得到空响应；两种响应都校验能力字段，不访问实际会话数据，也不用重新部署来修夹具。
- **验证**：山海测试任务 93493 的四个副本均通过修正后的隔离检查，实际服务的未登录请求仍返回 401。

### 187. 一次性场景暂缓已消费，外层 PowerShell JSON 解析仍可能失败

- **标签**：`PowerShell 5.1` `ConvertFrom-Json` `UTF-8` `canvas` `staged` `deferral`
- **现象**：正式画布门禁返回成功并写入暂缓审计，外层 PowerShell 解析 stdout 却报 JSON 无效；同一记录的长路径在 PowerShell 诊断中出现断行。仅换掉 `Out-String` 未解决，具体转码或断行环节未确认。
- **处理**：单独保留门禁进程退出码。解析失败后先读取 Git 私有目录中原生脚本写入的 UTF-8 自动结果与消费审计，核对暂存树、两个父提交、指纹、未验项和 `deferred` 状态；不要再次消费授权或登记实景通过。需要自动解析时用 Node 直接捕获 UTF-8 stdout 或读取原生记录，避免把 PowerShell 的显示文本当机器输出。
- **验证**：用 Node 解析已落盘的原生记录，确认合并树和父提交一致、7,801 项自动用例通过、31 项实景仍为暂缓；未重跑一次性门禁。

### 188. 合并画布测试时，详情夹具不能只返回 document

- **标签**：`canvas-web` `merge` `Vitest` `CanvasDetailResponse` `fixture`
- **现象**：合并后 `save-while-pending` 独立复现 `Cannot read properties of undefined (reading 'canvas_uid')`，栈指向 `getCanvasDocumentDetail`；全量重跑或调整线程池不能补出响应字段。
- **根因**：一侧新加入的 `/canvas/detail` 夹具只返回 `{ document }`，另一侧的画布运行观测经详情 API 读取 `canvas.canvas_uid`。测试走的是生产响应解析器，两个分支的夹具与消费者契约需一并适配。
- **处理**：以 `CanvasDetailResponse` 约束夹具，返回测试画布的 UID、保存版本和实际捕获的已保存文档。不为 mock 放宽生产解析，不改行为断言。
- **验证**：故障文件 120 项通过；重跑 `canvas-full` 两批共 7,878 项通过、0 失败、4 项既有 TODO，32 项真实浏览器场景仍未验。

### 189. 测试导出与登记两个异步阶段时不要共用释放闸

- **标签**：`Vitest` `canvas` `deferred` `export` `registration`
- **现象**：同步测试先释放导出，再读取目标卡的 `topEditPending`，却读到 `undefined`，无法证明登记中的运行拦截。
- **根因**：延迟导出和模拟 `/canvas/upload/save` 共用一个 Promise；放行导出时也放行了后续登记，两段异步可能在下一次观察前全部结束。
- **处理**：分别延迟导出与登记，用真实媒体待登记事实断言拦截，独立放行登记后再核对正式快照与唯一提交；在 `finally` 中释放两道测试闸，避免遗留异步任务。
- **验证**：提取元素用例覆盖导出、登记和可提交三个阶段，两种未就绪阶段均无运行请求；相关 357 项通过。

### 192. Git worktree 不会继承原工作区的 Node ESM 依赖

- **标签**：`git worktree` `Node.js` `ESM` `ERR_MODULE_NOT_FOUND` `junction`
- **现象**：在隔离 worktree 运行 `.mjs` 校验脚本时，原工作区已安装依赖，但新 worktree 仍找不到包。
- **根因**：未跟踪的 `node_modules` 不随 worktree 切换；Node 的 ESM 解析不使用 `NODE_PATH` 查找包。
- **处理**：先核对两个工作区的依赖清单及锁文件一致，且原目录确有对应依赖。Windows 可在临时 worktree 建指向既有 `node_modules` 的 junction 后直接运行 `node`。不要在共享依赖上运行安装或清理命令。锁文件不一致则在独立目录安装。
- **验证**：同一合并树的 Node 适配器和本地进程集成检查通过，原工作区依赖未变。

### 193. 山海核验要区分镜像全名、标签和监控文本

- **标签**：`shanhai` `image_tag` `MCP` `PromQL` `BestEffort`
- **现象**：任务成功且 Pod 就绪，逐 Pod 脚本仍误报镜像不符；监控工具返回 `isError=false`，但将正文直接当 JSON 解析失败。
- **根因**：任务的 `image_tag` 可能是完整镜像引用，Pod 可能使用内网 registry；MCP 的对象详情与监控工具可采用不同的文本格式。
- **处理**：任务与环境核对镜像引用；逐 Pod 对照 tag 并使用源码摘要或可用的镜像 digest 核实内容，勿以 registry 地址或 tag 单独判断。MCP 先检查 `isError`，再按具体工具解析 JSON 或 Markdown。资源配置为空还要核对实际 Pod QoS 与容器 cgroup，避免遗漏集群默认资源策略。
- **验证**：逐副本镜像标签及源码摘要一致；Kubernetes QoS 指标确认所有目标 Pod 均为 `BestEffort`，cgroup 无 CPU、内存上限。

### 194. 同域 ALB 的 API 前缀需验证实际路由优先级

- **标签**：`shanhai` `ALB` `Ingress` `HTTPS` `WSS` `proxy_pass`
- **现象**：平台已保存 API Ingress，MCP 也显示与 Web 共用一个 ALB，但公网 API 仍返回 `404 text/plain`；平台 Ingress 详情的 `status` 为空。
- **处理**：核对两条实际规则的 ALB、HTTPS 监听、后端 Service 与优先级。在本例仅调整新增 API 规则的 order、443 监听和 HTTP 后端，保留 Web 根路由。代理上游为同域时使用不含路径或尾斜杠的 origin；从公网和现有 Web Pod 分别验证确实到达 API，避免根路由兜底或潜在回环。
- **验证**：公网与 Web Pod 的匿名认证接口均返回 `401`，公网响应为 API JSON；根路径 `200`，WSS 握手后匿名被拒（`401`／`4401`）。这不代表新 Web 镜像已上线或真实登录已通过。

### 195. DSH 不支持单个参数关键字时，整组工具都可能消失

- **标签**：`dsh` `defineTool` `minimum` `browser_tools` `NewAPI`
- **现象**：Agent 接收消息并回复，但模型说没有画布工具。版本、连接、模型响应均正常；真实 DSH 的 loopback 网关捕获到出站请求没有 `tools`。
- **根因**：除了 #124 的顶层形状限制，DSH 的字段声明也只支持有限关键字。新增工具的 `occurrence: { type: 'integer', minimum: 0 }` 编译失败，使共享插件里的整个工具组不可用，连先登记的工具也不出现在请求中。
- **处理**：核查实际 Web 声明，用 DSH 支持的类型和描述表达参数，在权威执行路径保留范围校验。验收必须检查包含实际新工具的出站名单，不能只检查初始化、文本回复或精简版探针。
- **验证**：部署镜像内用本机夹具对照，原声明的工具数为 0，移除不支持的关键字后同一份探针恢复 6 项。实际修正后的 Web 声明经 DSH 编译，负数和小数仍由执行路径拒绝；未调用真实模型或写真实画布。
- **兼容旧产物**：若 Web 必须与 `master` 完全一致，在 Agent 交给 DSH 的声明副本中仅转换 `canvas_await_image_action.occurrence.minimum: 0`，不要改浏览器协议或参数校验器。用带原字段的夹具复现注册失败，再核对修复后的出站名单和只读工具回执，并验证负数、小数、布尔值及超范围序号不创建操作。

### 196. PowerShell 5.1 的原生命令管道不能校验 Git 对象的原始字节

- **标签**：`powershell` `git` `hash-object` `badTreeSha1` `管道`
- **现象**：在 PowerShell 5.1 中通过 `git cat-file` 将提交传给 `git hash-object -t commit --stdin`，健康的对象也报 `badTreeSha1`。
- **根因**：PowerShell 把原生命令输出解码成文本再写入下游，可能改动行结束符或编码；下游输入不是 Git 原始字节。
- **处理**：比较已存在的引用用 `git rev-parse` 或 `git ls-remote`。如确需检验对象字节，使用 `cmd.exe /d /c 'git cat-file commit <sha> | git hash-object -t commit --stdin'`，让同一原生管道传输数据。
- **验证**：同一提交在原生管道得到与 `git rev-parse HEAD` 一致的完整 SHA，无需写对象或修改仓库配置。

### 197. 容器内隔离 Python 夹具须显式切换到本地角色

- **标签**：`shanhai` `pod exec` `dataclasses.replace` `AGENT_ROLE` `SQLite` `fixture`
- **现象**：新副本探针正常，但在容器内把 Agent 缓存探针的 `data_dir` 指向临时目录并清空凭据后，`Settings.__post_init__` 报缺少分布式依赖，尚未执行缓存测试。
- **根因**：`Settings()` 从运行环境继承分布式 `role`，`dataclasses.replace` 重跑校验，单改数据目录或清空密钥不会改变角色。
- **处理**：仅在夹具实例中同时指定 `role='local'`、临时 `data_dir` 和空的数据库、Redis、凭据配置。若 `pod exec --json` 返回非零退出码，先从 JSON 的 `exit_code` 和脱敏 `stderr` 判断是探针还是部署异常；不要修改工作负载配置或重新发布。
- **验证**：测试环境两个容器内用独立临时 SQLite 和合成图验证原图复用、账号隔离和 72 小时清理，未访问业务数据或外部模型。

### 198. SQLAlchemy 结果适配器缺少 rowcount，清理异常覆盖成功返回

- **标签**：`MySQLStore` `SQLAlchemy` `rowcount` `finally` `502`
- **现象**：前端原图来源交付 HTTP 200，后端也记录原图下载和编码成功；内部工具却返回 502，视觉分析未开始。本地直接用 SQLite 的读取用例未发现问题。
- **根因**：共享状态机在 `finally` 中根据 UPDATE 的 `rowcount` 判断是否发超时事件。SQLite 原生游标支持此字段，MySQL 的 SQLAlchemy 结果包装没有转发字段；即使 UPDATE 没命中，访问也抛出 `AttributeError` 并覆盖待返回的成功结果。
- **处理与验证**：用真实 SQLAlchemy 游标配合生产结果包装在隔离内存库复现，转发底层 `rowcount`；断言已交付的读取保留成功状态，未交付的读取重复收尾也只记一次超时。117 项后端用例及本地 NewAPI/DSH 夹具通过；线上定位仅读取脱敏状态、计数和耗时。

### 199. 滚动发布任务成功后，Pod 列表可能尚未满足验收条件

- **标签**：`shanhai` `RollingUpdate` `pod list` `发布回读`
- **现象**：发布任务已 `success`，工作负载副本计数已达标，紧接着的 Pod 列表却未通过副本数量或状态检查。单次列表结果不能判断发布失败。
- **处理与验证**：保留同一任务，重新只读检查工作负载和 Pod 列表；收敛后再验证实际镜像源码、探针和隔离冒烟。Agent 测试发布随后回读到预期两副本、零重启，并通过逐副本验收，未重发发布任务。首次列表失配的具体字段未记录。

### 200. 浏览器原图下载成功不代表 Agent 的视觉请求未超限

- **标签**：`Agent` `原图下载` `Base64` `Content-Length` `NewAPI` `413`
- **现象**：浏览器能保存原图、确认接口返回 200，但 Agent 报 `media_unavailable`。原图超过旧下载上限时，即使签名有效也会失败；成功下载字节数为零不是上游拒绝的证据。
- **处理**：分开核对原图下载预算和网关实际 UTF-8 JSON 请求体预算，Base64 体积约为原图的 4/3。为下载超限和网关超限返回独立错误码；不要靠重发同一原图解决，也不要把下载端的不限大小传播到网关。
- **验证**：隔离 HTTP/DSH 夹具中，6.3 MB 原图在 32 MiB 网关预算下完整送达；50 MiB 原图能通过下载，在 32 MiB 下发送前被拦截，在更高额度的本地夹具中校验字节完全一致。不等同于真实网关支持更高额度。

### 201. 生产视觉开关与测试环境不同，裁剪冒烟仍须覆盖独立网关地址

- **标签**：`Agent` `shanhai` `AGENT_VISION_ENABLED` `DSH` `loopback`
- **现象**：生产发布任务成功且副本健康，照搬测试环境的验收却因视觉开关默认关闭而失败；只调用读图子夹具时，仅覆盖 `api_base` 也未通过。
- **处理**：逐项区分发布代码、字节预算和功能开关。按生产既有变量组验证开关，不为通过探针改生产变量。缩小隔离夹具时同时显式设置 `api_base` 和 `newapi_chat_url` 为本地夹具、使用假密钥、本地角色和临时数据目录；不能只改 Agent 内部 HTTP 地址。
- **验证**：同一生产任务的八副本均通过源码、健康及运行配置核验，生产视觉保持关闭；独立 loopback 夹具验证 6.3 MB 合成图字节一致。没有重发发布任务或启用真实视觉请求。

### 202. Chrome 中取消图片解码可能得到 EncodingError

- **标签**：`Chrome` `HTMLImageElement.decode` `AbortSignal` `EncodingError`
- **现象**：取消时移除正解码图片的 `src`，`decode()` 可能先以 `EncodingError` 拒绝，成功路径上的取消检查不会执行。
- **处理**：在解码错误分支也检查 `signal.throwIfAborted()`，保留真正未取消时的解码错误；统一清理对象 URL 和监听器。
- **验证**：隔离 Chrome 使用合成 GIF 验证立即取消明确返回 `AbortError`，未取消时转码与像素检查通过。

### 203. 山海 pod exec 的单个参数最多 4096 字节

- **标签**：`shanhai` `pod exec` `4096` `base64` `Python`
- **现象**：短命令能正常执行，Base64 封装的多行 Python 诊断命令在 CLI 层退出，未返回 Pod 执行 JSON。
- **处理**：先用短命令确认 Pod 可执行，并核对 CLI 的脱敏错误。对授权的只读探针先压缩源码再 Base64 编码，并确认单个参数不超过 4096 字节；不修改工作负载配置，不在参数或日志中携带凭据。
- **验证**：同一测试副本的 1000 字节参数成功，4500 字节参数被 CLI 明确拒绝；压缩后的诊断脚本正常执行。

### 204. httpx.MockTransport 的预加载响应不能作为原始下载流

- **标签**：`httpx` `MockTransport` `AsyncByteStream` `StreamConsumed` `aiter_raw`
- **现象/根因**：用 `httpx.Response(200, content=payload)` 模拟下载，响应体在构造时已读完；即使调用方通过 `AsyncClient.stream` 打开响应，`aiter_raw()` 仍会抛出 `StreamConsumed`。
- **处理**：夹具用 `stream=` 返回每次请求新建的 `httpx.AsyncByteStream`，由 `__aiter__` 产生原始字节。保留生产下载流及大小检查，不为夹具切换到预加载读取。
- **验证**：最小夹具对照复现预加载异常，流式构造逐字节匹配；隔离 DSH 的上一阶段原图续接夹具本地和部署镜像内均通过。

### 205. 新增画布用例必须登记到测试地图

- **标签**：`canvas-test-map` `Vitest` `--staged` `未归属测试`
- **现象**：新增测试文件单跑通过，正式暂存门禁却在开始回归前报「未归属测试」。生产源码的区域通配符不能替代测试的显式归属。
- **处理**：在 `scripts/canvas-test-map.json` 对应功能区域的 `tests` 列表登记路径，同时暂存测试与地图，再重跑正式门禁。
- **验证**：图片准备测试登记到 `AG01` 后，源分支和合并树的正式暂存自动门禁均通过。

### 206. DSH 可选参数必须省略 required

- **标签**：`dsh` `defineTool` `required` `UNSUPPORTED_SCHEMA`
- **现象**：把整组定位工具的旧 `by` 参数改成可选后，`defineTool` 报 `parameters.by.required must be true when present`，出站网关请求丢失整组工具（见 #195）。
- **处理**：DSH `0.2.2-rc.1` 属性字段的 `required` 出现时只能是 `true`；可选字段完全省略该键，不写 `false` 或显式 `undefined`。实际参数组合继续在执行端校验。
- **验证**：实际 DSH loopback 验证出站工具声明、`targets` 调用及 12 张原图按顺序一次交付；无真实模型或业务流量。

### 207. 画布助手发送按钮可见不代表对话已终结

- **标签**：`Playwright` `canvas-agent` `turn` `completed` `aria-expanded`
- **现象**：等待发送按钮可见立即返回，但新消息对应的 turn 仍在运行，生成准备操作甚至仍为 `claimed`；紧接着点击下一条时可能定位到视口外的发送按钮。页面刷新后盲点助手开关也可能关掉正在恢复的面板。
- **处理**：从消息提交的 HTTP 202 取准确的 turn ID，在原会话以读取接口或 WebSocket 快照有界等待终态，再核对对应操作回执、画布和运行数；不要把按钮出现当成成功。重载后先等助手开关挂载，再检查 `aria-expanded`，只在关闭时打开。重复历史消息选择最后一条，并核对下一次提交仍在同一会话。
- **验证**：本地新画布对照捕获按钮可见而 turn 仍为 `running`；用真实终态确认待生成卡已保存且零运行，并在刷新后恢复原会话、继续完成一轮只读对话。

### 208. Playwright 异步 WebSocket 路由的连接方法不需要 await

- **标签**：`Playwright` `async_api` `route_web_socket` `connect_to_server` `tldraw`
- **现象**：在异步路由回调中 `await socket.connect_to_server()` 报 `ServerWebSocketRoute can't be used in 'await' expression`；另有独立的离线字体或翻译请求错误，不代表 Agent 回执协议失败。
- **处理**：在回调内直接调用 `socket.connect_to_server()`；保留路由注册与页面等待的 `await`。用现行控件的可访问名称等待连通；隔离环境仍阻断外部请求，并将可能出现的 `en`、`zh-cn` 翻译资源都指向本地（若报 `Failed to fetch`，先读堆栈确认是否来自 `fetchTranslation`）。
- **验证**：隔离 Chromium 通过原 WebSocket 连接本地 Agent，截断运行请求后收尾、刷新保留未知状态；模拟正常受理、结果回填及一次自动续接通过，无页面异常或真实业务流量。

### 209. 山海应用事件可核对副本拉取的镜像标签

- **标签**：`shanhai` `env events` `pod list` `Pulled`
- **现象**：`pod list --wide --json` 的 `containers` 为空，集群级工作负载接口返回 403，旧 CLI 无 `pod describe`；不能只拿环境镜像字段当作副本证据。
- **处理**：使用应用级 `env events <app> <env> --json`，把当前就绪 Pod 名和 `Pulled` 事件中的应用镜像标签逐一关联。区分权限 init 和主容器镜像；再用已授权的 Pod 检查运行源码与预期 Git 提交匹配。无需集群级权限。
- **验证**：测试发布两副本均从应用事件匹配新标签，实际运行源码摘要与合并提交一致。

### 210. 通用连通烟测不能把旧标签页名当作当前画布身份

- **标签**：`Playwright` `default-session` `canvas_uid` `WebSocket`
- **现象**：刷新同一测试标签页后，助手显示已连接，但 `default-session` 探针按上次夹具画布 ID 过滤，未捕获当前激活响应。标签页名和路由相同不保证仍在同一画布。
- **处理**：若只验证新版连通，使用本次当前画布的真实激活响应，并将返回的会话 ID 与同一次 WebSocket 连接对应。若验收指定画布的恢复，仍须逐一核对原画布、会话和历史；通用连通证据不能替代恢复证据。
- **验证**：已登录浏览器确认能力声明、新版模块及同次激活对应的 WebSocket，未提交生成或发送新消息。

### 211. DSH sdk-minimal 的环境提示词已经在出站消息里

- **标签**：`DSH` `NewAPI` `DSH_SYSTEM_PROMPT` `system` `resume`
- **现象**：为了让提示词编辑器直达网关，在适配器的 `options.system` 再写一次 `DSH_SYSTEM_PROMPT`，同一份文本实际发成两条 `role=system`，只检查包含文本会漏掉重复。
- **处理**：保留 sdk-minimal 对环境值的现有投影，不在适配器再注入一次；以序列化后真正发给网关的 `messages` 为核对边界，按角色比较系统消息的完整数组。历史轮没有出站记录时明确缺项，不把当前配置倒填为历史证据。
- **验证**：真实 DSH + loopback NewAPI 夹具验证保存后的同会话续轮，两次网关请求均只发送一条与最新配置完全一致的 `system`；前一轮仍保留原版本。

### 212. Agent 对话记录到终态时 DSH 可能尚未退出

- **标签**：`AgentService` `DSH` `resume` `shutdown` `HTTP 409`
- **现象**：本地连续对话夹具一读到 `completed` 就立刻在同一会话发下一轮，偶发 `409`（该会话运行时尚未关闭）。同一夹具低并发时可能通过。
- **处理**：终态回执和运行时关闭是两个边界。进程内端到端夹具先断言终态，再有限等待该轮退出 `AgentService.tasks`，然后发送新请求；外部调用方可识别这条明确的 409，等原会话关闭后再用同一消息 ID 提交。不要用扩大超时、删除会话保护或重放已受理的轮次代替检查。
- **验证**：真实 DSH + 本地 NewAPI 夹具连续验证普通问答、帮助调用及更新 system 后续轮；原会话跨进程恢复，未改变产品会话保护。

### 213. 山海主任务进度为 0 不代表构建没有推进

- **标签**：`shanhai` `MainTask` `AppTask` `progress` `RollingUpdate`
- **现象**：主任务多次返回 `running`、进度 0，旧副本仍健康；同一查询的应用子任务实际已推进到 81%，任务日志已有条目。
- **处理**：按当前任务 ID 同时核对主任务、目标 `app_tasks` 的提交/状态/进度和实际副本。仅凭主任务进度不重发部署；日志查询只输出需要的脱敏摘要。待任务成功后再核对镜像、就绪状态与容器源码。
- **验证**：同一个测试发布随后返回 `success`、进度 100，两副本就绪且源码对应预期，未重复提交部署。

### 214. 山海发布后 Ingress 全响应摘要变化不等于路由变化

- **标签**：`shanhai` `Ingress` `ALB` `JSON` `发布回读`
- **现象**：主任务与子任务成功、提交和镜像匹配，验收脚本仍因 Ingress 完整 JSON 的摘要变化报错。没有留存发布前的字段投影，不能确定哪个字段变化，也不能断言只是状态字段。
- **处理**：发布前后分别比较明确的配置字段，如 Ingress ID、控制器类别、域名、路径、后端服务及监听和优先级注解；再以实际请求检查路由和认证约束。全响应摘要仅作辅助诊断，不能据此重发任务或改路由。
- **验证**：测试环境两副本的镜像事件和源码匹配，预期路径与 ALB 注解回读一致，观察页和静态资源返回 200，匿名观察 API 返回 401。

### 215. Agent 观察台页面返回 200 也可能只是 Web 首页

- **标签**：`agent-observer` `Ingress` `SPA` `HTTP 200` `AGENT_OBSERVER_TOKEN`
- **现象**：观察页路径返回 `200 text/html`，内容却与 Web 首页相同；观察 API 返回 `404`「调用追踪未开启」。
- **处理**：分别核对页面与静态资源的实际内容、Agent 观察 API 路由及运行副本的功能开关。仅将观察页前缀指向 Agent Service，并使用环境独立的运维令牌；测试环境的内网入口不能直接等同于生产公网入口。只输出状态与摘要，不输出令牌或追踪内容。
- **验证**：经授权接入生产 HTTPS 后，页面与 JS/CSS 内容匹配发布源码，匿名和无效令牌返回 `401`，授权元信息和追踪列表返回 `200`，8 个副本就绪。
