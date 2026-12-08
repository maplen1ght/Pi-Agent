# Pi Agent 源码获取、依赖安装与本地编译

> 仓库：<https://github.com/astudytissue/pi-hunnu-2026>
> 提交：`c3cc91632d0a1950fb122605b190233f2aa0006e`

本次实践侧重建立本地源码开发环境。以下按原作业顺序记录实验过程与结果。

---

## 任务一 实验准备：检查和安装开发工具

### 1. 检查现有环境

打开 PowerShell，逐条执行：

```powershell
node --version
npm --version
git --version
```

本机结果：

```
v24.18.0
11.16.0
git version 2.55.0.windows.2
```

![S1](../assets/03/S1.png)

| 工具 | 本次用途 | 本机版本 |
|---|---|---|
| Node.js | 运行 JavaScript 程序和项目开发脚本 | `v24.18.0` |
| npm | 安装依赖、执行项目脚本 | `11.16.0` |
| Git for Windows | 下载和管理源码，并提供 Git Bash | `2.55.0.windows.2` |
| 文本编辑器 | 查看和编辑源码 | VS Code |

根项目声明 `>=22.19.0`，本次使用的 Node.js 24 满足该要求；npm 为 Node.js 官方安装程序一并安装的版本，项目根配置没有指定固定 npm 版本。

---

## 任务二 下载课程仓库源码

### 1. 建立实验目录并下载源码

```powershell
git clone --branch main https://github.com/astudytissue/pi-hunnu-2026.git
cd pi-hunnu-2026
```

项目位于全英文路径 `D:\pi-work\pi-hunnu-2026`。

### 2. 确认源码来源和版本

```powershell
cd D:\pi-work\pi-hunnu-2026
Get-Location
git remote -v
git branch --show-current
git rev-parse HEAD
git status --short
```

![S2](../assets/03/S2.png)

结果：

```
Path
----
D:\pi-work\pi-hunnu-2026

origin  https://github.com/astudytissue/pi-hunnu-2026.git (fetch)
origin  https://github.com/astudytissue/pi-hunnu-2026.git (push)
main
c3cc91632d0a1950fb122605b190233f2aa0006e
```

`origin` 指向小组组织仓库，当前分支为 `main`，完整提交编号为 `c3cc91632d0a1950fb122605b190233f2aa0006e`，`git status --short` 无输出，工作区无未提交改动。后续所有安装和构建命令均在该仓库根目录执行。

---

## 任务三 阅读配置，确认安装与编译的依据

用编辑器打开仓库根目录，查看以下文件：

| 文件或目录 | 观察到的内容 |
|---|---|
| `README.md` | `Development` 中提供 `npm install --ignore-scripts`、`npm run build`、`npm run build:offline`、`npm run check`、`./test.sh`、`./pi-test.sh` |
| `package.json` | `engines`、`workspaces`、`scripts`、`devDependencies` |
| `package-lock.json` | 锁定依赖版本和依赖关系，`lockfileVersion` 为 3 |
| `packages/` | 同一仓库中的 12 个子包 |
| `packages/coding-agent/package.json` | 构建脚本和 `bin` 入口 |

根 `package.json` 中：

```json
"engines": {
  "node": ">=22.19.0"
}
```

`packages/coding-agent/package.json` 中：

```json
"bin": {
  "pi": "dist/bundle/cli.js"
}
```

![S3](../assets/03/S3.png)

该仓库使用 npm workspaces 管理多个包，因此从根目录安装依赖、按根目录脚本顺序构建，未给每个子包分别创建依赖锁定文件。

### 问题一：Node.js 版本要求在哪里？

写在仓库根目录 `package.json` 的 `engines` 字段中，第 69–71 行，值为 `>=22.19.0`。该字段声明项目要求的运行环境，npm 安装时据此做兼容性检查。

### 问题二：`npm run build` 实际从哪里读取命令？

读取当前目录 `package.json` 的 `scripts.build` 字段，即根 `package.json` 第 15 行。npm 本身没有内建编译流程，它只执行这一字段里写的命令字符串。

该字段的内容是一串 `cd packages/xxx && npm run build`，用 `&&` 连接，前一步成功才继续下一步。因此调用关系是三层的：

```
根 scripts.build  →  各子包的 scripts.build  →  子包内部的 tsc / esbuild / 生成脚本
```

根脚本只做调度，逐个进入 `telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent`，真正编译的是各子包自己的 `scripts.build`。所以同一个 `npm run build` 在不同项目里执行的工作可以完全不同。

---

## 任务四 安装项目依赖

### 1. 执行安装

```powershell
cd D:\pi-work\pi-hunnu-2026
npm install --ignore-scripts
```

![S4](../assets/03/S4.png)

安装结果：

```
npm warn Unknown project config "min-release-age-exclude". This will stop working in the next major version of npm.
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
npm warn deprecated prebuild-install@7.1.3: No longer maintained.

added 332 packages, and audited 355 packages in 1h

found 0 vulnerabilities
```

该命令完成的工作：

- 根据 `package.json` 和 `package-lock.json` 解析、下载并安装依赖；锁文件与声明一致时使用锁定版本。
- 在本地建立 `node_modules` 等依赖目录，并关联工作区中的本地包。
- 安装项目需要的库和开发工具，例如编译器、打包工具。
- `--ignore-scripts` 跳过安装阶段自动触发的生命周期脚本，例如 `postinstall` 和 `prepare`；不影响后续主动执行 `npm run build`。

命令中没有 `-g`，安装的是当前项目的依赖，不会把本地修改后的 Pi 自动安装成全局 `pi` 命令。

本次 `node_modules` 约 399 MB，`.bin` 中共 84 个可执行命令（含 `tsc`、`esbuild`、`biome`），`@earendil-works/` 下建立了 17 个指向仓库内子包的链接。

### 2. 安装输出中的三类信息

| 信息 | 含义 | 本次情况 |
|---|---|---|
| `EBADENGINE` | 当前 Node.js 不满足某个包声明的版本要求 | 未出现 |
| `deprecated` | 依赖包已弃用或不再维护的提示，不等同于安装命令必然失败 | 2 条，涉及 `node-domexception@1.0.0`、`prebuild-install@7.1.3` |
| `vulnerabilities` | 本次依赖树的审计结果 | `found 0 vulnerabilities` |

输出中无 error 记录，命令退出码为 `0`。

`found 0 vulnerabilities` 只表示该次审计没有报告已知漏洞，不是构建成功的证明。本次未执行 `npm audit fix --force`，以免改变课程使用的依赖版本。

---

## 任务五 本地编译与构建产物验证

### 1. 首次构建

```powershell
npm run build
```

首次构建需要联网获取模型目录数据。这里的"模型数据"指模型目录、能力等配置数据，不是下载大模型权重；本地客户端构建与模型推理服务是两件事。

本次 `ai` 包在构建中获取模型目录后输出统计：

```
Generated provider catalogs and src/models.generated.ts
Generated JSON model values under src/providers/data/

Model Statistics:
  Total tool-capable models: 1685
  Reasoning-capable models: 1475
```

随后数据校验通过，输出 `Generated model data is valid.`。

### 2. 检查并运行构建产物

```powershell
npm run build:offline
"构建退出码: $LASTEXITCODE"
Test-Path .\packages\coding-agent\dist\bundle\cli.js
node .\packages\coding-agent\dist\bundle\cli.js --version
```

![S5](../assets/03/S5.png)

结果：

```
Built packages\coding-agent\dist\bundle (84 files, 9.4 MiB)
构建退出码: 0
True
1.5.2
```

| 核对项 | 结果 |
|---|---|
| 构建结束的最后一段输出 | `Built packages\coding-agent\dist\bundle (84 files, 9.4 MiB)` |
| 退出码 | `0` |
| 入口文件存在 | `True` |
| 通过本地路径运行得到的版本 | `1.5.2` |

这个入口来自 CLI 包的 `bin.pi` 配置，值为 `dist/bundle/cli.js`。

`dist` 保存构建产物。以后修改程序时应修改 `src` 下的源码再重新构建；直接修改 `dist` 中的文件，可能在下次构建时被覆盖。

### 3. 后续重新构建

模型目录数据已准备好且仍有效后，可使用：

```powershell
npm run build:offline
```

它仍会重新编译相关包，但复用已有模型目录数据，不联网。本次第 2 步即使用该命令，与 `npm run build` 的唯一差异在于 `ai` 包调用的是 `build:offline` 而非 `build`。不能把它当成首次安装或首次数据初始化的替代命令。

---

## 任务六 启动本地源码版本并完成一次会话

### 1. 先验证源码入口

```powershell
.\pi-test.bat --version
```

该脚本名称包含 `test`，但它是运行本地源码的入口，不是执行整个项目测试套件。`.bat` 调用 `.ps1`，`pi-test.ps1` 第 63–64 行将入口指向 `packages/coding-agent/src/cli.ts`，由 Node.js 加载源码解析器运行。

### 2. 启动交互界面

```powershell
.\pi-test.bat
```

本次使用上述命令验证本地源码，未直接输入 `pi`。

本地源码版默认与已安装的 Pi 共用当前用户的配置目录 `~/.pi/agent`，因此第一次实践课已登录且凭据仍有效时，运行后无需再次 `/login`。这表示复用了用户配置，并不表示运行的是全局安装版本。

发送问题：

```text
请用一句话说明源码和编译产物的区别。只回答问题，不修改文件。
```

![S6](../assets/03/S6.png)

实际收到的模型回复：

> 源码是人编写的、可读的原始文本，描述程序逻辑；编译产物是经过编译器转换生成的机器可执行或中间格式文件，供运行时直接执行。

界面状态栏显示 `D:\pi-work\pi-hunnu-2026 (main)`，与源码仓库目录一致。本次本地程序启动与模型调用均正常。

### 问题一：本次如何确保运行的是本地源码？

使用 `.\pi-test.bat` 作为启动入口，而不是 `pi`。

该脚本最终执行 `pi-test.ps1` 第 63–64 行，直接把入口指向仓库内的 `packages/coding-agent/src/cli.ts`，用 `node --import` 加载源码解析器运行该 `.ts` 文件。这条链路不经过 `dist`，也不经过全局安装的 `pi`（全局命令位于 `C:\Users\10742\.pi\agent\bin\pi`）。

此外，本次全局版本与源码版本同为 `1.5.2`，仅凭版本号无法区分两者，因此使用 `.\pi-test.bat` 是必要的区分手段。

### 问题二：源码入口与 `dist/bundle/cli.js` 入口分别适合什么场景？

| 入口 | 运行对象 | 适合场景 |
|---|---|---|
| `.\pi-test.bat` | `packages/coding-agent/src/cli.ts` | 修改代码时验证改动。改完 `src` 立即能跑，无需先构建，反馈快 |
| `dist/bundle/cli.js` | esbuild 打包后的产物 | 发布、分发和日常使用。启动快，不依赖构建工具链 |

源码入口是开发期入口，`dist` 入口是交付期入口。修改流程为：只改 `src`，改完重新执行 `npm run build` 或 `npm run build:offline`，`dist` 随之更新。

---

## 提交信息

- 实验报告：`reports/practice-03.md`
- 截图：`assets/03/S1.png` – `assets/03/S6.png`
- Issue 名称：`实践课3：Pi Agent源码安装与编译 [姓名拼音]`
