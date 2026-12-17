# Pi Agent 源码泛读与功能定位

> 仓库：<https://github.com/astudytissue/pi-hunnu-2026>
> 提交：`c3cc91632d0a1950fb122605b190233f2aa0006e`
> 个人作业仓库：<https://github.com/maplen1ght/Pi-Agent>
> 环境：Windows / Node v24.18.0 / Pi v1.5.2（本地构建 `packages/coding-agent/dist/cli.js`）
> 模型：`deepseek-v4-pro`（provider `deepseek`，api `openai-completions`）

本次实践从一次真实操作回到源码，梳理「用户输入 → Agent 循环 → 模型请求 → 工具执行 → 结果回填 → 再次请求模型 → 界面显示」的完整调用路径，并对照「恢复旧会话」与「新建会话」两种情况下发给模型的消息差异。

---

## A. 单轮交互与工具调用

### 1. 准备工作

在 Pi 项目工作目录中创建 `handoff.txt`，写入两行。启动命令中的标识为随机生成的 `river-9wu4`：

```text
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile river-9wu4
```

文件位置：`D:\pi-work\pi-hunnu-2026\handoff.txt`。

### 2. 启动本地构建并提问

```powershell
cd D:\pi-work\pi-hunnu-2026
node .\packages\coding-agent\dist\cli.js --tui-mode regular
```

在新会话里输入（提问中不透露启动命令）：

> 请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。

### 3. 实际观察

- 界面先显示用户提问，随后出现一次 `read D:/pi-work/pi-hunnu-2026/handoff.txt` 工具调用；
- 模型据此给出两行原文：待办「补充 README 的启动说明」，启动命令 `npm run demo -- --profile river-9wu4`；
- 会话记录（`~/.pi/agent/sessions/--D--pi-work-pi-hunnu-2026--/2026-12-17T07-32-43-365Z_*.jsonl`）确认：**本轮发生 2 次模型调用、1 次 `read` 工具调用**。第 1 次模型调用返回 `toolCall: read`，第 2 次模型调用在上下文中带上 `toolResult` 后返回最终文本。

![A 阶段单轮交互：read 调用与最终回复](../assets/05/S1-A-ask.png)

### 4. 图 1：单轮工具调用的代码级时序图

按作业要求用五条生命线：**用户、交互与会话层、Agent 执行层、模型请求层、read 工具**。箭头和注释写真实的函数或语句。

![图1 单轮工具调用的代码级时序图](../assets/05/fig1.png)

图源（可编辑）：[`assets/05/fig1.mmd`](../assets/05/fig1.mmd)；矢量版：[`assets/05/fig1.svg`](../assets/05/fig1.svg)。

### 5. 源码依据与调用路径说明

| 步骤 | 源码位置 | 说明 |
|---|---|---|
| 输入入口 | `packages/coding-agent/src/modes/interactive/interactive-mode.ts` `defaultEditor.onSubmit`（3325 行） | 异步处理输入；普通消息走 `pendingUserInputs.push(text)`（3519 行），主循环 `getUserInput()`（1294 行）取出后调 `this.session.prompt(userInput)`（1296 行） |
| 会话层 | `packages/coding-agent/src/core/agent-session.ts` `prompt()`（2175 行）→ `_startRun()`（1956 行）→ `this.agent.prompt(messages)`（1982 行） | 做扩展命令、输入钩子、模板展开等预处理，随后把消息交给 Agent |
| Agent 执行层 | `packages/agent/src/agent.ts` `prompt()`（382 行）→ `runPromptMessages()`（445 行）→ `packages/agent/src/agent-loop.ts` `runAgentLoop()`（111 行）→ `runLoop()`（172 行） | `runLoop` 内层 while：先请求模型，再判断是否需要执行工具 |
| 第 1 次模型请求 | `agent-loop.ts` `streamAssistantResponse()` 内 `streamFunction(config.model, llmContext, { ... })`（414 行） | 上下文包含系统消息、用户消息与工具定义 |
| 模型请求层 | `packages/ai/src/compat.ts` `streamSimple()`（278 行）→ `packages/ai/src/providers/deepseek.ts`（`baseUrl: https://api.deepseek.com`、`api: openAICompletionsApi()`）→ `packages/ai/src/api/openai-completions.ts` `createClient()`（357 行）→ `client.chat.completions.create(params, requestOptions).withResponse()`（385 行） | 向远端模型发出流式请求（SSE），返回 `AssistantMessage`，其中含 `toolCall: read` |
| 事件显示 | `agent-loop.ts` `emit({ type: "message_update" ... })`（447 行）、`emit({ type: "message_end" ... })`（466 行）→ `packages/agent/src/agent.ts` `processEvents()`（575 行，逐个 await 监听器）→ `agent-session.ts` `_handleAgentEvent()`（1166 行）→ `_emit()`（1211 行）→ `interactive-mode.ts` `session.subscribe`（3526 行）/`handleEvent()`（3531 行） | 界面在 `message_update`（3649 行）流式刷新 `streamingComponent.updateContent()`，在 `message_end`（3685 行）做最终更新 |
| 执行工具 | `agent-loop.ts` 提取 `toolCall`（268 行）→ `executeToolCalls()`（279、520 行）→ `executePreparedToolCall()` 内 `prepared.tool.execute(...)`（837 行） | 这一轮只有一个 read 工具调用，按并行分支执行也只有一个 |
| read 工具 | `packages/coding-agent/src/core/tools/read.ts` `execute()`（245 行）→ `resolveReadPathAsync()`（267 行）→ `ops.access()`（270 行）→ `detectImageMimeType()`（272 行） | 文本分支（301–308 行）：默认 `ops.createReadStream` 存在，且 offset/limit 为流式可处理范围，因此调用 `selectLinesFromStream()`（142 行） |
| 文件读取方式 | `read.ts` 默认 `defaultReadOperations`（68–73 行）→ `createReadStream: readLocalFileChunks`（70 行）；`readLocalFileChunks()`（81 行）内 `fsOpen(path, "r")`（82 行）→ `handle.createReadStream({ end, autoClose: false })`（88 行） | **实际走流式读取**，不是把整个文件一次性 `fs.readFile` 进缓冲区；只有在没有 `createReadStream`（如远程操作）或 offset/limit 为非整数等特殊范围时才回退到 `selectLinesFromBuffer()`（308 行） |
| 结果回填与第 2 次请求 | `agent-loop.ts` `currentContext.messages.push(result)`（284 行），`hasMoreToolCalls = !executedToolBatch.terminate`（281 行），内层 while 继续 | 第 2 次进入 `streamAssistantResponse()`，再次 `await streamFunction(...)`（414 行），此时 `llmContext` 多了一条 `toolResult` |
| 最终回复显示 | 第 2 次返回纯文本 `AssistantMessage`，经 `message_update` / `message_end` 回到 `interactive-mode.ts` 的 `handleEvent()`（3649、3685 行） | 用户看到最终回复；随后 `turn_end`、`agent_end` 由 `runLoop` 发出（297、330 行） |

---

## B. 恢复旧会话，继续写 README

### 1. 恢复原会话（`-c`）

退出 Pi 后，在同一个项目目录用本地启动命令加上 `-c` 重新打开：

```powershell
node .\packages\coding-agent\dist\cli.js -c
```

终端里能看到 A 阶段的完整聊天记录（用户提问、`read` 调用、工具结果、A 的回复）。会话记录也显示这次是在**同一个会话文件**（`.../2026-12-17T07-32-43-365Z_01a282ea-eae4-73b7-a8bf-5ae55229c3b8.jsonl`）中继续追加消息。

![恢复原会话后能看到 A 阶段聊天记录](../assets/05/S2-resume.png)

### 2. 在恢复的会话里继续提问

> 接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。

实际结果：

- 回复中包含完整启动命令 `npm run demo -- --profile river-9wu4`；
- 本轮**没有调用任何工具**（会话记录里该轮 assistant 消息的内容只有 `thinking` 和 `text`，没有 `toolCall`）。

这支持结论：模型回答时使用的是恢复出的会话历史，而不是重新读取文件。

![恢复会话后继续提问：回答带出 A 阶段的完整命令，且未调用工具](../assets/05/S3-B2-question.png)

### 3. 新建会话（`/new`），问完全相同的话

在恢复的会话里输入 `/new`，接着输入与上一步完全相同的提问（同一个项目目录、同一个模型）。界面显示 `✓ New session started`，会话记录中新建了另一个会话文件（`.../2026-12-17T08-09-01-252Z_*.jsonl`）。

实际结果：

- 回复明确说明「这次会话里没有任何交接单或启动命令的信息」，**没有**出现 `river-9wu4` 命令；
- 本轮同样**没有调用任何工具**。

原因：新会话的聊天历史为空，模型拿不到 A 阶段通过 `read` 得到的命令。

![新会话提问：历史为空，无法给出启动命令](../assets/05/S4-B3-new-session.png)

### 4. 两次对照

| 对比项 | 恢复旧会话（`-c`） | 新建会话（`/new`） |
|---|---|---|
| 启动/创建方式 | `node .\packages\coding-agent\dist\cli.js -c` | 会话内输入 `/new` |
| 会话文件 | 沿用 A 阶段的同一文件并追加 | 新建一个空会话文件 |
| 聊天历史 | 恢复 A 阶段的用户提问、`read` 调用、工具结果、A 的回复 | 空，没有 A 阶段的任何消息 |
| 发给模型的消息 | 恢复出的历史消息 + 本次提问 | 仅本次提问 |
| 回复里的启动命令 | 包含 `npm run demo -- --profile river-9wu4` | 没有，并说明缺少交接单信息 |
| 是否调用工具 | 未调用 | 未调用 |

### 5. 对应到源码

**恢复旧会话**：

- `packages/coding-agent/src/cli/args.ts` 解析 `--continue` / `-c`（111 行）；
- `packages/coding-agent/src/main.ts`：`if (parsed.continue) return SessionManager.continueRecent(cwd, sessionDir);`（479–481 行）；
- `packages/coding-agent/src/core/session-manager.ts` 的 `continueRecent()`（1811 行）：找到该目录最近的会话文件，用它构造 `SessionManager`（1816 行），随后把文件中的历史消息重新加载到会话上下文；
- 用户输入后仍走 `session.prompt()` → `Agent.prompt()` → `runAgentLoop()`，此时 `llmContext` 同时包含恢复出的历史消息和这次提问。

**新建会话**：

- `interactive-mode.ts` 的 `onSubmit` 拦截 `/new`（3429–3433 行）→ `handleClearCommand()`（7117 行）→ `await this.runtimeHost.newSession()`（7120 行），结束后显示 `✓ New session started`；
- `agent-session-runtime.ts` 的 `newSession()`（226 行）调用 `SessionManager.create(...)`（238–240 行）创建新会话；
- `session-manager.ts` 的 `newSession()`（1065 行）把 `fileEntries` 重置为只含会话头（1079 行），`leafId = null`（1083 行），因此新会话的历史为空；
- 之后同样走 `session.prompt()` → `Agent.prompt()` → `runAgentLoop()`，`llmContext` 只有本次提问。

### 6. 图 2：恢复旧会话和新建会话的对照图

两条分支都从「A 阶段已结束，Pi 已经读到并回答了启动命令」开始，说明两种情况下 Pi 会把哪些聊天消息发给模型。

![图2 恢复旧会话与新建会话的对照图](../assets/05/fig2.png)

图源（可编辑）：[`assets/05/fig2.mmd`](../assets/05/fig2.mmd)；矢量版：[`assets/05/fig2.svg`](../assets/05/fig2.svg)。

---

## 提交信息

- 实验报告：`reports/practice-05.md`
- 图 1：`assets/05/fig1.png`（源文件 `assets/05/fig1.mmd`、`assets/05/fig1.svg`）
- 图 2：`assets/05/fig2.png`（源文件 `assets/05/fig2.mmd`、`assets/05/fig2.svg`）
- 运行截图：`assets/05/S1-A-ask.png`、`S2-resume.png`、`S3-B2-question.png`、`S4-B3-new-session.png`
- Issue 名称：`实践课5：Pi Agent工具调用与会话恢复 [姓名拼音]`
