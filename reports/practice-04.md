# Pi Agent 的模型调用与运行流程

> 仓库：<https://github.com/astudytissue/pi-hunnu-2026>
> 提交：`c3cc91632d0a1950fb122605b190233f2aa0006e`
> 个人作业仓库：<https://github.com/maplen1ght/Pi-Agent>

本次实践在实践课 3 已构建完成的 Pi 源码上修改两行日志并重新编译，通过「直接问答」和「读取文件」两个会话，观察 Agent 在什么时机请求模型、工具结果如何进入下一轮对话。

---

## 任务一 给 Agent 循环加两行日志

修改文件：`packages/agent/src/agent-loop.ts`（修改前 952 行，修改后 954 行）。文件中共有两个位置需要插入日志，本次按作业建议先改靠后的模型调用处，再改靠前的工具结果处。

### 1. 模型调用前的日志

在 `streamAssistantResponse` 函数中，`const response = await streamFunction(config.model, llmContext, {` **上方**插入一行：

```ts
console.error("[P4] Agent 即将请求模型"); // 新增
const response = await streamFunction(config.model, llmContext, {
```

插入后该语句位于第 **413** 行，原第 412 行下移为第 414 行。这段代码在每一轮模型调用前执行一次，因此每次出现这条日志，就代表 Agent 又发起了一次模型请求。

![S1 模型调用前的日志](../assets/04/S1.png)

### 2. 工具结果加入上下文的日志

在 `runLoop` 函数的工具结果写入循环中，`currentContext.messages.push(result);` **下方**插入一行。该语句位于 `for` 循环体内，每写入一条工具结果就打印一次：

```ts
for (const result of toolResults) {
    currentContext.messages.push(result);
    console.error("[P4] 工具结果已加入上下文"); // 新增
    newMessages.push(result);
}
```

插入后该语句位于第 **285** 行，`for` 循环位于第 283–287 行。

![S2 工具结果加入上下文的日志](../assets/04/S2.png)

### 3. 代码差异

```diff
diff --git a/packages/agent/src/agent-loop.ts b/packages/agent/src/agent-loop.ts
index 24497b29b..1260cb7d2 100644
--- a/packages/agent/src/agent-loop.ts
+++ b/packages/agent/src/agent-loop.ts
@@ -282,6 +282,7 @@ async function runLoop(
 
 				for (const result of toolResults) {
 					currentContext.messages.push(result);
+					console.error("[P4] 工具结果已加入上下文"); // 新增
 					newMessages.push(result);
 				}
 			}
@@ -409,6 +410,7 @@ async function streamAssistantResponse(
 	const resolvedApiKey =
 		(config.getApiKey ? await config.getApiKey(config.model.provider) : undefined) || config.apiKey;
 
+	console.error("[P4] Agent 即将请求模型"); // 新增
 	const response = await streamFunction(config.model, llmContext, {
 		...config,
 		apiKey: resolvedApiKey,
```

| 序号 | 插入位置 | 修改后行号 | 所在函数 | 触发时机 |
|---|---|---|---|---|
| 1 | `currentContext.messages.push(result);` 下方 | 285 | `runLoop` 的 `for` 循环内 | 每写入一条工具结果 |
| 2 | `await streamFunction(...)` 上方 | 413 | `streamAssistantResponse` | 每次请求模型前 |

两处缩进分别沿用原上下文（5 个制表符、1 个制表符），文件保持原有 LF 行尾与 UTF-8 无 BOM 编码，未引入无关改动。修改后执行 `npx tsc -p tsconfig.build.json --noEmit` 类型检查，退出码为 `0`。

---

## 任务二 重新编译并启动

### 1. 重新编译

在项目根目录执行 `npm run build`。根 `package.json` 的 `scripts.build` 用 `&&` 串起 11 个子包的构建，前一步失败则后续不执行。

![S3a 构建命令与构建开头](../assets/04/S3a.png)

构建按 `telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent` 顺序执行。其中 `ai` 包先运行 `generate-models` 拉取模型目录数据，再离线编译；`coding-agent` 包先用 `tsc` 编译，再用 esbuild 打包成 bundle。

构建结束时输出：

```
Built packages\coding-agent\dist\bundle (84 files, 9.4 MiB)
```

![S3b 构建尾部与退出码 0](../assets/04/S3b.png)

构建结束后立即查询 `$LASTEXITCODE`，结果为 **0**，说明整条构建链全部成功。

本次修改被正确写入产物，可在编译结果中直接查到：

```powershell
Select-String -Path .\packages\agent\dist\agent-loop.js -Pattern '\[P4\]'
# 第 175 行  console.error("[P4] 工具结果已加入上下文");
# 第 277 行  console.error("[P4] Agent 即将请求模型");
```

打包产物 `dist/bundle/chunks/chunk-5DPGLN3R.js` 中同样包含这两条日志（中文以 `\uXXXX` 转义形式内联，属 esbuild 正常行为）。

### 2. 启动编译产物

```powershell
cd D:\pi-work\pi-hunnu-2026
node .\packages\coding-agent\dist\cli.js --tui-mode regular
```

启动附加 `--tui-mode regular` 仅改变终端渲染模式（主屏幕逐行输出，而非全屏备用屏幕），目的是让启动命令与界面能在同一屏内同时可见，不影响 Agent 循环与模型调用行为。

![S4 启动编译产物与 Pi 界面](../assets/04/S4.png)

界面显示版本 `v1.5.2`，状态栏工作目录为 `D:\pi-work\pi-hunnu-2026 (main)`，当前模型 `deepseek-v4-pro • high`。

启动后，`[P4]` 日志由 `console.error` 输出到 stderr，与 Pi 的交互界面混在同一个终端中。

---

## 任务三 对比两次运行

### 前置准备

在项目根目录创建 `practice4.txt`，写入一行自定实验代号：

```
P4-CODE-7X9K2
```

两个会话使用同一模型 `deepseek-v4-pro`，每次通过 `/new` 开启新会话。

### 会话 A：直接问答

输入指令：

```
请直接用一句话解释什么是 Git 分支。
```

![S5 会话 A 与 [P4] 日志](../assets/04/S5.png)

实际出现的 `[P4]` 日志（按顺序）：

```
[P4] Agent 即将请求模型
```

最终回复：

> Git 分支是一个指向某个提交对象的可移动指针，让你能在不影响主线的情况下并行开发。

记录：

| 项目 | 实际结果 |
|---|---|
| 是否调用工具 | 否，界面中没有出现任何工具调用块 |
| `[P4] Agent 即将请求模型` | 1 条 |
| `[P4] 工具结果已加入上下文` | 0 条 |
| 进入的模型调用轮数 | **1 轮** |

### 会话 B：读取文件

输入指令（指令中只给文件名，不提供代号）：

```
请用 read 工具读取当前目录的 practice4.txt，并告诉我文件中的实验代号。
```

![S6 会话 B 的 read 调用与 [P4] 日志](../assets/04/S6.png)

界面中出现工具调用记录 `read practice4.txt:1`，Pi 返回：

> 文件中的实验代号是：P4-CODE-7X9K2

实际出现的 `[P4]` 日志（按顺序）：

```
[P4] Agent 即将请求模型
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
```

记录：

| 项目 | 实际结果 |
|---|---|
| 是否调用工具 | 是，调用 `read` 一次，读到 `practice4.txt` 第 1 行 |
| `[P4] Agent 即将请求模型` | 2 条 |
| `[P4] 工具结果已加入上下文` | 1 条 |
| 进入的模型调用轮数 | **2 轮** |

### 两次会话对比

| 对比项 | 会话 A（直接问答） | 会话 B（读取文件） |
|---|---|---|
| 输入指令 | 请直接用一句话解释什么是 Git 分支。 | 请用 `read` 工具读取当前目录的 `practice4.txt`，并告诉我文件中的实验代号。 |
| 是否调用工具 | 否 | 是，调用 `read` 一次 |
| `[P4]` 日志条数 | 1 条 | 3 条 |
| 日志顺序 | 即将请求模型 | 即将请求模型 → 工具结果已加入上下文 → 即将请求模型 |
| 模型调用轮数 | 1 轮 | 2 轮 |
| 最终回复 | Git 分支是指向提交对象的可移动指针…… | 文件中的实验代号是：P4-CODE-7X9K2 |

会话 A 的指令不依赖任何本地信息，模型一次回答即可结束，所以只走一轮「请求模型 → 得到回复」的循环。会话 B 必须先获得文件内容，模型第一轮无法直接回答，于是产出一个工具调用请求，Agent 执行工具后把结果写回上下文，再发起第二轮模型请求，模型拿到文件内容后才给出答案。

### 问题一：谁实际读取了文件？

真正读取文件的是 **Agent 进程里的 `read` 工具**，不是模型。

模型本身只负责生成文本，它在这一轮输出的内容是一个 **工具调用请求**（`toolCall`），即「请去读 `practice4.txt`」这一意图，并不包含文件内容。Agent 循环在 `runLoop` 中检测到 `message.content` 里存在 `toolCall` 后，调用 `executeToolCalls`（`agent-loop.ts` 第 279 行）把请求派发下去，最终由 `prepared.tool.execute(...)`（同文件第 835 行）在本机执行真正的文件读取。

界面里的 `read practice4.txt:1` 这一行就是工具执行的记录，它出现在模型回复之外，是工具层的产物。可以用一个反向证据确认：把指令发给一个不支持工具的模型，或让文件不存在，模型都不会知道文件内容。

### 问题二：下一轮模型请求多带了什么？

多带了一条 **工具结果消息**。

执行完 `read` 后，Agent 在 `for` 循环中执行 `currentContext.messages.push(result)`（第 284 行），把这条 `toolResult` 消息追加进当前上下文，紧接着新增日志打印「工具结果已加入上下文」。这条消息包含工具名、调用参数和**返回的文件内容**（`practice4.txt` 的正文 `P4-CODE-7X9K2`）。

于是第二轮请求模型时，传给 `streamFunction` 的 `llmContext` 比第一轮多出这条 `toolResult` 消息。模型是「看到」了文件内容才答出代号的，而不是凭记忆或猜测。

这也解释了日志顺序为什么必然是「请求模型 → 工具结果已加入上下文 → 请求模型」：第一次请求产生了工具调用意图，工具执行的结果入栈后，才触发第二次请求。

### 运行流程简图

```mermaid
graph LR
  U["用户输入指令"] --> CA
  subgraph CA["coding-agent（CLI 产品层）"]
    TUI["终端交互界面 TUI"] --> LOOPIN["装配上下文与工具集"]
  end
  LOOPIN --> AG
  subgraph AG["agent（编排层 agent-loop.ts）"]
    REQ["第 413 行：请求模型<br/>[P4] Agent 即将请求模型"] --> LOOPCHK{"回复含 toolCall？"}
    LOOPCHK -- "否" --> DONE["结束本轮，返回回复"]
    LOOPCHK -- "是" --> EXEC["executeToolCalls 执行工具<br/>第 279 / 835 行"]
    EXEC --> PUSH["结果写回上下文<br/>第 284 行 [P4] 工具结果已加入上下文"]
    PUSH --> REQ
  end
  REQ --> AI
  subgraph AI["ai（协议层）"]
    PROV["provider 适配 / 鉴权 / 流式响应"]
  end
  PROV --> REMOTE["远程模型服务<br/>（deepseek-v4-pro）"]
  REMOTE -. "流式返回 assistant 消息" .-> REQ
  DONE --> TUI2["界面渲染最终回复"]
```

| 层次 | 包 | 本次实践中的职责 |
|---|---|---|
| 产品层 | `coding-agent` | 提供 `dist/cli.js` 入口与终端界面，接收用户输入、装配工具集与上下文，把 `console.error` 日志与界面一起输出到终端 |
| 编排层 | `agent`（`pi-agent-core`） | `agent-loop.ts` 是循环本体：请求模型、判断是否需要工具、执行工具、把结果写回上下文、决定是否再请求一次；本次两行日志都加在这一层 |
| 协议层 | `ai`（`pi-ai`） | 屏蔽不同 provider 的差异，负责鉴权、流式响应、token 与成本统计 |
| 外部 | 远程模型服务 | 实际执行推理并返回文本或工具调用意图，不接触本地文件 |

一次完整的「读文件」流程是：`coding-agent` 把用户指令变成上下文交给 `agent`；`agent` 通过 `ai` 向远程模型服务请求；模型返回工具调用意图；`agent` 在本机执行 `read` 工具并把结果写回上下文；`agent` 再次通过 `ai` 请求模型，这次多带了工具结果；模型据此生成最终回复，经 `coding-agent` 渲染给用户。

---

## 提交信息

- 实验报告：`reports/practice-04.md`
- 截图：`assets/04/S1.png`、`S2.png`、`S3a.png`、`S3b.png`、`S4.png`、`S5.png`、`S6.png`
- 流程图源文件：`assets/04/flow.mmd`
- Issue 名称：`实践课4：Pi Agent模型调用与运行流程 [姓名拼音]`
