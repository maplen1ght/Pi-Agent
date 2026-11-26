# 实践课2：组织建仓与源码分析

> 本人重点分析模块：`ai`、`durable`、`coding-agent`
> 分析所依据的提交：`c3cc91632d0a1950fb122605b190233f2aa0006e`

---

## 一、源码获取

**小组组织**：`astudytissue`
**小组仓库**：<https://github.com/astudytissue/pi-hunnu-2026>
**本人 clone 地址**：

```
https://github.com/astudytissue/pi-hunnu-2026.git
```

### clone 后的仓库信息（S1）

```
Path
----
D:\pi-work\pi-hunnu-2026

origin  https://github.com/astudytissue/pi-hunnu-2026.git (fetch)
origin  https://github.com/astudytissue/pi-hunnu-2026.git (push)
main
c3cc91632d0a1950fb122605b190233f2aa0006e
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

![本地仓库信息截图](../assets/02/S1.png)

`origin` 指向小组组织仓库，分支为 `main`，提交编号 `c3cc91632d0a1950fb122605b190233f2aa0006e`，工作区干净。

`packages/` 下实际 12 个子包：`agent` `ai` `chord` `codemode` `coding-agent` `durable` `env` `evals` `mcp` `schema` `telemetry` `tui`。

> **与作业表格的差异**：多出的 `evals` 没有 `build` 脚本，也不在根 `scripts.build` 的构建链中，只通过 `devDependencies` 引用 `ai` 与 `coding-agent`，属开发期依赖，不计入下列 11 个模块。

---

## 二、构建顺序

根 `package.json` 第 15 行的 `scripts.build` 用 `&&` 串行：

```
telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent
```

`build:offline`（第 16 行）与之唯一差异在 `ai`：`build` 调 `ai` 的 `build`，`build:offline` 调 `ai` 的 `build:offline`。

---

## 三、模块分析表

| 子文件夹 | 代码主要实现什么功能 | 本模块 build 执行什么、生成什么 | 直接依赖哪些内部模块 | 依据文件或代码位置 |
|---|---|---|---|---|
| `telemetry`<br/>`@earendil-works/pi-telemetry` | 厂商中立的遥测契约：`TelemetryContext` / `TelemetrySpan` 回调接口、`NOOP_TELEMETRY_CONTEXT`、指标 schema 与内存参考实现；不含导出器 | `tsc -p tsconfig.build.json` → `dist/` 的 JS + `.d.ts` + map | 无 | `packages/telemetry/package.json:31`；`README.md:1-6` |
| `schema`<br/>`@earendil-works/pi-schema` | JSON Schema 构建器与**不用 `eval`** 的校验器：schema 一次编译成普通闭包，支持 draft 2020-12 与 draft 7，零运行时依赖 | `tsc -p tsconfig.build.json` → `dist/` | 无 | `packages/schema/package.json`；`README.md:1-8` |
| `chord`<br/>`@earendil-works/chord` | 跨进程对象运行时：对象契约、文档事务与持久化、链接、插件热重载、HTTP 与 worker、Web/终端客户端；`exports` 有 25 个功能子路径 | `tsc -p tsconfig.build.json` → `dist/`，按 `rootDir` 结构产出各子路径 | `pi-schema`、`pi-telemetry` | `packages/chord/package.json`（`dependencies`/`exports`）；`README.md:1-30` |
| `tui`<br/>`@earendil-works/pi-tui` | 终端 UI 框架：差分渲染 + 同步输出（CSI 2026）防闪屏，两套渲染器、视口滚动、括号粘贴、内联图片、补全与内置组件 | `tsc -p tsconfig.build.json` → `dist/`；另有 `build:native:*` 用 C/Objective-C 编平台件，**不在构建链中**（仓库已附 `prebuilds/*.node`） | 无 | `packages/tui/package.json`；`README.md:1-20`；`packages/tui/native/` |
| `codemode`<br/>`@earendil-works/pi-codemode` | 在 QuickJS（WASM）里执行模型写的 JS，唯一能力是调用注入的工具；嵌套工具调用不进入 LLM 上下文 | `tsc -p tsconfig.build.json` → `dist/`，含 `./declarations` `./source` `./portable` `./cloudflare` `./worker` 子路径 | 无（仅外部包 `quickjs-wasi`） | `packages/codemode/package.json`；`README.md:1-12` |
| `mcp`<br/>`@earendil-works/pi-mcp` | 独立的小型 MCP 客户端：传输无关核心、stdio 与 Streamable HTTP 传输、内存测试传输、OAuth；**不依赖官方 MCP SDK** | `tsc -p tsconfig.build.json` → `dist/` | 无（仅外部包 `cross-spawn`） | `packages/mcp/package.json`；`README.md:1-6` |
| `ai`<br/>`@earendil-works/pi-ai` | 统一 LLM API：provider 集合、自动鉴权、token 与成本统计、上下文持久化与中途换模型 | **两步**：`build` = `generate-models` + `build:offline`。<br/>① `generate-models` 联网拉上游模型目录，写 `src/providers/data/*.json`（gitignored）与 `src/models.generated.ts`；<br/>② `build:offline` 校验数据 → `tsc` 编到 `dist/` → 把 JSON 数据拷进 `dist/providers` | `pi-schema`、`pi-telemetry` | `packages/ai/package.json:72,76,77`；`packages/ai/catalog/README.md:1-8`；`catalog/sources/models-dev.ts:6` |
| `durable`<br/>`@earendil-works/pi-durable` | 持久化 agent 运行时（Experimental）：对话、工具调用与状态先提交存储再展示，进程崩溃可续跑；含多种存储后端、工具、Code Mode、热重载 | `tsc -p tsconfig.build.json` → `dist/`，18 个功能子路径 | `chord`、`pi-ai`、`pi-codemode`、`pi-schema`、`pi-telemetry` | `packages/durable/package.json`；`README.md:1-20` |
| `env`<br/>`@earendil-works/pi-env` | 给 `durable` 用的远程执行环境：工具调用投递到远端（通常 SSH）执行，durable 的 worker 与凭据留在本地；含 Rust 写的 daemon | `build` = `tsc` → `dist/`；`build:daemon` = `cargo build`（Rust），**不在构建链中**，须手动执行 | `chord`、`pi-durable` | `packages/env/package.json:26,27`；`README.md:1-12`；`packages/env/daemon/Cargo.toml` |
| `agent`<br/>`@earendil-works/pi-agent-core` | 有状态 agent 核心：维护对话状态、驱动工具执行、抛出事件流；代码量最小（6 个源文件），不含 UI 与 CLI | `tsc -p tsconfig.build.json` → `dist/` | `pi-ai`、`pi-schema` | `packages/agent/package.json`；`README.md:1-6`；`src/{agent,agent-loop,types,stream-fn,proxy}.ts` |
| `coding-agent`<br/>`@earendil-works/pi-coding-agent` | CLI 产品本体，即 `pi` 命令：交互式 TUI、print/JSON 与 RPC 模式、扩展与 Skill 加载、内置工具、MCP 工具接入 | **两步**：`build` = `build:unbundled` + esbuild 打包。<br/>① `tsc` → `dist/`，加可执行位并复制主题/模板等资源；<br/>② `scripts/build-coding-agent-bundle.mjs` 用 esbuild（`format: esm`、`platform: node`）输出 `dist/bundle/cli.js`，即 `bin.pi` 所指入口 | `pi-agent-core`、`pi-ai`、`pi-codemode`、`pi-mcp`、`pi-tui`（**不含** `durable`、`env`） | `packages/coding-agent/package.json:9,10,33,34`；`scripts/build-coding-agent-bundle.mjs:7,14,165,253` |

补充两点：

1. 11 个包中 8 个的 `build` 就是纯 `tsc`；`ai`（联网生成数据）、`coding-agent`（esbuild 打包）、`env`（cargo）另加工序，其中 `env` 与 `tui` 的原生件脚本不在根构建链中。
2. `durable` 对内部包一律走**精确子路径**（`chord/context` 47 次、`chord/json` 34 次、`pi-codemode/declarations` 3 次等），而非整包引用。

---

## 四、依赖关系图

箭头统一为**「使用方 → 被依赖方」**；实线为运行期依赖，虚线为仅开发期依赖；`chord` 的 `peerDependencies`（`esbuild`/`react`/`ws`）是外部包，未画入。

```mermaid
flowchart LR
  subgraph L0["L0 契约层"]
    telemetry["telemetry"]
    schema["schema"]
  end
  subgraph L1["L1 能力与协议层"]
    chord["chord"]
    tui["tui"]
    codemode["codemode"]
    mcp["mcp"]
    ai["ai"]
  end
  subgraph L2["L2 领域与编排层"]
    durable["durable"]
    agent["agent"]
  end
  subgraph L3["L3 应用层"]
    env["env"]
    codingagent["coding-agent"]
  end

  chord --> schema
  chord --> telemetry
  ai --> schema
  ai --> telemetry
  durable --> chord
  durable --> ai
  durable --> codemode
  durable --> schema
  durable --> telemetry
  env --> chord
  env --> durable
  agent --> ai
  agent --> schema
  codingagent --> agent
  codingagent --> ai
  codingagent --> codemode
  codingagent --> mcp
  codingagent --> tui

  evals["evals"]
  evals -. devDependency .-> ai
  evals -. devDependency .-> codingagent
```

**可编辑图源**：`assets/02/deps.mmd`

### 层级划分依据

分层规则为 **层号 = 该模块到"不依赖任何 pi 包者"的最长依赖路径长度**：

- **L0**：`telemetry`、`schema` —— 依赖列表为空，只被依赖。二者职责正交：一个管"怎么上报"，一个管"怎么校验"。
- **L1**：`chord`、`tui`、`codemode`、`mcp`、`ai` —— 各自实现一种能力，**彼此之间没有任何依赖边**，层内完全扁平。
- **L2**：`durable`、`agent` —— 依赖多个 L1 模块，互不依赖，代表两条不同的上层用法。
- **L3**：`env`、`coding-agent` —— 处在各自链末端，不被任何 pi 包依赖。

图不是一棵树，有三条垂直链路：`coding-agent → agent → ai → schema`、`env → durable → chord`、`coding-agent → {ai, codemode, mcp, tui}`。**`coding-agent` 不依赖 `durable` 与 `env`**，后者是独立演进的实验性分支。

---

## 五、三个问题的回答

### Q1 根目录与子模块的 `npm run build` 分别读取什么配置、执行什么工作？

**根目录只做调度，不做编译。** 执行根 `package.json` 的 `scripts.build`（第 15 行），这一行没有任何编译命令，仅是一串 `cd packages/xxx && npm run build` 用 `&&` 连接——前一步失败，整条链中断。根 `package.json` 另有 `engines.node: ">=22.19.0"`（第 69-70 行），这解释了项目能直接用 `node catalog/generate.ts` 跑 TypeScript 而不需 ts-node。

**子模块才是真正编译的地方。** 每个包读取自己的 `scripts.build`，8 个包为 `tsc -p tsconfig.build.json`：

- 读 `packages/<pkg>/tsconfig.build.json`，其 `outDir: ./dist`、`rootDir: ./src`，并 `extends` 根 `tsconfig.base.json`
- 根配置提供 `target: ES2024`、`module: Node16`、`strict` 与 `declaration: true`（第 12 行），因此每个包产物都带 `.d.ts` 与 source map
- 按 `src` → `dist` 的映射编译，产出 JS + `.d.ts` + map

各包配置差异均有原因：`chord`/`durable`/`coding-agent` 加 `files` 纳入手写 `.d.ts` 声明；`durable` 与 `coding-agent` 加 `paths` 指向 `../chord/dist`、`../ai/dist`、`../agent/dist` 的 `.d.ts`；`ai` 把 `module`/`moduleResolution` 覆盖为 `NodeNext`。

**结论**：`npm run build` 没有任何内建流程，npm 只是执行 `package.json` 里写的命令字符串。读哪个 tsconfig、是否联网、是否打包、是否编原生件，完全由项目配置决定。

### Q2 构建顺序和模块依赖的关系？相邻构建的模块一定互相依赖吗？

**不一定。**顺序是依赖 DAG 的一个合法拓扑序，但拓扑序不唯一，实际顺序混入了工程约定排序。

**拓扑约束是硬的**：`durable` 与 `coding-agent` 的 `tsconfig.build.json` 中 `paths` 直接指向 `../chord/dist/*.d.ts`、`../ai/dist/index.d.ts`——tsc 类型检查读的是上游构建产物，上游未构建则编译直接失败。

**但相邻不等于依赖**。逐个验证 10 个相邻对：

| 相邻对 | 真依赖？ | 依据 |
|---|---|---|
| telemetry → schema | ❌ | 两者依赖均为空 |
| schema → chord | ✅ | chord 依赖 pi-schema |
| chord → tui | ❌ | chord 不含 tui |
| tui → codemode | ❌ | 两者均无内部依赖 |
| codemode → mcp | ❌ | 同上 |
| mcp → ai | ❌ | ai 不含 mcp |
| ai → durable | ✅ | durable 依赖 pi-ai |
| durable → env | ✅ | env 依赖 pi-durable |
| env → agent | ❌ | agent 不含 env |
| agent → coding-agent | ✅ | coding-agent 依赖 pi-agent-core |

**10 个相邻对中 6 个不是真依赖。**最典型的是 `tui → codemode → mcp` 这一段：三者互不依赖，它们真正的使用方是排在最后的 `coding-agent`，从拓扑看完全可以挪到最后。顺序中软性的部分是"基础 → 能力 → 领域 → 产品"的阅读约定。

判断是否真依赖，唯一可靠依据是 `package.json` 的 `dependencies` 加源码实际 import，而不是构建命令里的相邻位置。

### Q3 选一条涉及至少三个模块的依赖路径，说明分工

选 `coding-agent → agent → ai → schema`（4 个模块、跨 4 层）：

| 层 | 包 | 职责 | 向上提供 | 向下要求 |
|---|---|---|---|---|
| 产品 | `coding-agent` | **装配层**：唯一声明 `bin.pi` 的包，把各能力拼成可执行程序 | `pi` 命令、交互界面、扩展机制 | 状态机、模型调用、渲染、工具协议 |
| 编排 | `agent` | **状态机 + 事件源**：维护对话状态、驱动工具循环、以事件流输出，不做 UI | 对话状态 + 事件流 | 流式响应、参数校验 |
| 协议 | `ai` | **厂商差异隔离层**：吃掉各家 SDK 差异，管鉴权、流式、token 与成本 | 统一 LLM API | 结构校验 |
| 契约 | `schema` | **信任边界**：schema 编译成闭包，校验模型产出的不可信输入，不用 `eval` 以适配严格 CSP | 零依赖的 Schema 校验 | 无 |

分工逻辑是**逐层收窄关注点**：越往上越贴近用户交互，越往下越抽象稳定。`schema` 被 4 个包依赖、`ai` 被 3 个包依赖——复用度越高、改动代价越大，这正是分层要表达的依赖方向。

另一条可选路径 `env → durable → chord`，分工为"执行位置（在哪跑）← 执行状态（跑到哪了）← 状态载体（存在哪）"。但**这条路径从 `coding-agent` 出发走不到**，因为 `coding-agent` 的 `dependencies` 中既无 `durable` 也无 `env`。
