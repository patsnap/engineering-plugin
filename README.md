# 智慧芽插件市场

面向研发团队的插件市场，提供研发创新、产品降本、案例检索与情报简报工作流。

## 目录结构

```text
engineering-plugin/
├── .codebuddy-plugin/marketplace.json # WorkBuddy / CodeBuddy 市场
├── .claude-plugin/marketplace.json    # Claude Code 市场
├── .agents/plugins/marketplace.json   # Codex 市场
├── plugins/
│   └── patsnap-rd/
│       ├── plugin.json              # 标准插件清单，供 ZIP 上传及兼容客户端读取
│       ├── mcp.json                 # 标准 MCP 配置
│       ├── .codebuddy-plugin/plugin.json # WorkBuddy / CodeBuddy 插件清单
│       ├── .claude-plugin/plugin.json    # Claude Code 插件清单
│       ├── .codex-plugin/plugin.json     # Codex 插件清单
│       ├── .mcp.json                 # 兼容客户端的 MCP 配置
│       └── skills/
│           ├── cost-case-apps/  # 研发降本案例库
│           ├── triz-solution-engine/  # TRIZ概念方案生成
│           ├── patsnap-triz-case-library/  # TRIZ案例库
│           └── eureka-pulse/  # 情报简报生成与解读
├── .gitignore
├── SKILL_MAINTENANCE.md              # Skill 编写、工具适配与维护规则
└── README.md
```

插件标识统一为 `patsnap-rd-plugin`。

## MCP 说明

`plugins/patsnap-rd/mcp.json` 与兼容配置 `.mcp.json` 定义相同的四个研发服务，分别使用 `streamable-http` 和 `http` 传输标识，连接地址保持一致：

| 服务 | 连接地址 |
|---|---|
| `cost-case-apps` | `https://connect.zhihuiya.com/5b1725/mcp` |
| `triz-solution-engine` | `https://connect.zhihuiya.com/c18800/mcp` |
| `patsnap-triz-case-library` | `https://connect.zhihuiya.com/37b2d2/mcp` |
| `eureka-pulse` | `https://connect.zhihuiya.com/665f62/mcp` |

客户端所在网络需要能够访问这些服务。Skills 围绕降本案例检索、TRIZ 方案生成、跨领域案例检索和情报简报工具定义工作流程；工具参数以实际暴露的 schema 为准。情报服务 `eureka-pulse` 固定发送 `X-Site-Lang: CN`，认证由宿主管理，不分发真实凭据。

## Skill 说明

MCP 提供工具能力，Skill 定义调用流程，两者由 `plugin.json` 关联并随插件一起分发。

当前插件版本 **1.0.0**。
`main` 分支提供中文版。

### cost-case-apps：研发降本案例库

文件：[SKILL.md](plugins/patsnap-rd/skills/cost-case-apps/SKILL.md)

围绕功能、零部件或现有设计检索降本案例，比较优化前后的结构、材料和制造工艺，提供可借鉴点、适用边界与来源。

### triz-solution-engine：TRIZ概念方案生成

文件：[SKILL.md](plugins/patsnap-rd/skills/triz-solution-engine/SKILL.md)

根据研发创新或产品降本目标，生成 TRIZ／DFMA 概念方案，跟踪任务进度，展示候选方案并查询选定方案详情。

### patsnap-triz-case-library：TRIZ案例库

文件：[SKILL.md](plugins/patsnap-rd/skills/patsnap-triz-case-library/SKILL.md)

按技术矛盾、功能关系、技术功效、科学效应或关键词检索跨领域专利案例，整理可迁移的创新机制与证据。

### eureka-pulse：情报简报生成与解读

文件：[SKILL.md](plugins/patsnap-rd/skills/eureka-pulse/SKILL.md)

围绕公司、技术或产品创建与管理个人情报跟踪，读取周期解读与历史资料，生成有来源、可独立打开的 HTML 简报。

### 文件职责

- 根目录 `plugin.json` 使用 Agent Plugins 1.0 格式，自动发现 `skills/` 和 `mcp.json`。三份客户端兼容清单共享 `./skills/` 与 `./.mcp.json`，使用相同的四个服务。
- 每个`SKILL.md`说明业务场景、输入、流程、工具选择和交付要求。简短的工具规则直接放入对应步骤；较详细的规则按需放在`references/tool-usage.md`，不要求每个Skill提供独立工具参考文件。完整接口定义以运行时工具声明为准。
- `references/`保存业务方法和输出规范，`assets/`保存模板，`scripts/`保存本地转换程序。
- Skill 目录名与 `SKILL.md` 中的 `name` 保持一致，作为调用标识；`agents/openai.yaml` 的 `interface.display_name` 配置本分支语言的展示名称，并按需保留调用策略。`evals/` 保存业务审核用例，不参与正常报告生成。
- 情报简报的本地脚本负责完整响应交接、统计与 HTML 渲染，需要 Python 3.11+，依赖见 `plugins/patsnap-rd/skills/eureka-pulse/requirements.txt`；原始响应与本地分析字段分存。

### 交付格式

| Skill | 交付产物 |
|---|---|
| `cost-case-apps` | 真实检索条件、精选案例及优化前后对比，附案例展示与来源。 |
| `triz-solution-engine` | 候选概念方案与比较；用户选定后交付该方案的详细结果。 |
| `patsnap-triz-case-library` | 问题映射、代表案例、TRIZ 标注、跨领域借鉴点和可追溯来源。 |
| `eureka-pulse` | 有来源的独立 HTML 周报、月报或历史比较报告，以及来源校验回执。 |

## 安装方式

[豆包](#豆包) · [WorkBuddy](#workbuddy国内版) · [WorkBuddy AI](#workbuddy-ai国际版) · [Codex（ChatGPT 桌面端）](#codexchatgpt-桌面端) · [Claude Code（CC）](#claude-codecc)

- 当前版本使用 `main`，对话和交付默认中文；用户明确指定语种时优先。检索语言和证据原文独立保留。
- 同一客户端选择一种方式安装同一插件，避免重复加载。
- 本地安装使用已有仓库目录；示例中的 `/absolute/path/...` 替换为实际路径。从 GitHub 获取中文版可运行 `git clone --branch main https://github.com/patsnap/engineering-plugin.git`。
- 命令在终端执行，示例适用于 macOS / Linux / Git Bash。本地开发打包方式见下文；真实客户端安装与认证需在目标环境验证。

# 豆包

## ZIP 安装

在插件目录中打包豆包 ZIP，使用同一份标准清单、MCP 配置、Skills 和图标，插件标识统一为 `patsnap-rd-plugin`：

```bash
cd /absolute/path/engineering-plugin/plugins/patsnap-rd
zip -r ../../patsnap-rd-plugin-1.0.0-doubao.zip plugin.json mcp.json skills com.doubao -x '*/.DS_Store' '*/__pycache__/*' '*.pyc'
```

在支持插件 ZIP 导入的豆包入口上传 `patsnap-rd-plugin-1.0.0-doubao.zip`，按提示完成服务连接与授权。情报服务连接保留 `X-Site-Lang: CN`。仅安装插件不会创建监控或定时任务。

# WorkBuddy（国内版）

## 本地安装

### 界面：Marketplace → 插件

在已有仓库中选择当前分支：

```bash
cd /absolute/path/engineering-plugin
branch=main
git switch "$branch"
pwd
```

1. 打开 **专家·技能·连接器 → 技能 → 套件 → 添加市场**。
2. 在 **市场源** 填入 `pwd` 输出的仓库根目录，点击 **提交**。
3. 选择 `patsnap-rd-plugins → patsnap-rd-plugin → 安装`，启用后新建任务。

## GitHub 安装

### 界面：Marketplace → 插件

1. 打开 **专家·技能·连接器 → 技能 → 套件 → 添加市场**。
2. 在 **市场源** 填入以下仓库地址，点击 **提交**。
3. 选择 `patsnap-rd-plugins → patsnap-rd-plugin → 安装`，启用后新建任务。

```text
https://github.com/patsnap/engineering-plugin.git
```

该方式安装仓库默认分支；选择指定版本时，在本地切换分支后添加目录。

# WorkBuddy AI（国际版）

## 本地安装

### 界面：Marketplace → 插件

在已有仓库中选择当前分支：

```bash
cd /absolute/path/engineering-plugin
branch=main
git switch "$branch"
pwd
```

1. 打开 **Experts · Skills · Connectors → Skills → Plugins → Add Marketplace**。
2. 在 **Marketplace Source** 填入 `pwd` 输出的仓库根目录，点击 **Submit**。
3. 选择 `patsnap-rd-plugins → patsnap-rd-plugin → Install`，启用后新建任务。

## GitHub 安装

### 界面：Marketplace → 插件

1. 打开 **Experts · Skills · Connectors → Skills → Plugins → Add Marketplace**。
2. 在 **Marketplace Source** 填入以下仓库地址，点击 **Submit**。
3. 选择 `patsnap-rd-plugins → patsnap-rd-plugin → Install`，启用后新建任务。

```text
https://github.com/patsnap/engineering-plugin.git
```

该方式安装仓库默认分支；选择指定版本时，在本地切换分支后添加目录。

# Codex（ChatGPT 桌面端）

## 本地安装

### 界面：Marketplace → 插件

市场和插件分别显示为 **智慧芽插件市场**、**智慧芽研发专家套件**。

在已有仓库中选择当前分支：

```bash
cd /absolute/path/engineering-plugin
branch=main
git switch "$branch"
pwd
```

1. 打开桌面端 **Plugins / 插件 → Add / 添加 → Add a marketplace / 添加市场**。
2. 在 **Source / 来源** 中填写 `pwd` 输出的仓库根目录绝对路径。该目录须包含 `.agents/plugins/marketplace.json`。
3. 在 **Git ref / 分支** 中填写 `main`，与上方切换的本地分支保持一致。
4. 点击 **Add marketplace / 添加市场**，等待市场加载完成。
5. 在市场列表选择 **智慧芽插件市场**，找到 **智慧芽研发专家套件**，点击 **＋ / Install** 安装。
6. 完成连接提示，确认插件已安装并启用，然后新建对话。

### CLI：Marketplace → 插件

```bash
cd /absolute/path/engineering-plugin
branch=main
git switch "$branch"
codex plugin marketplace add "$(pwd)"
codex plugin add patsnap-rd-plugin@patsnap-rd-plugins
```

安装完成后重启桌面端并新建对话。

## GitHub 安装

### 界面：Marketplace → 插件

1. 打开 **Plugins / 插件 → Add / 添加 → Add a marketplace / 添加市场**。
2. 在 **Source / 来源** 中填写以下 GitHub 仓库地址。
3. 在 **Git ref** 中填写 `main`。
4. 点击 **Add marketplace / 添加市场**，等待市场加载完成。
5. 选择 **智慧芽插件市场 → 智慧芽研发专家套件 → ＋ / Install**，完成连接提示后新建对话。

```text
https://github.com/patsnap/engineering-plugin.git
```

### CLI：Marketplace → 插件

```bash
branch=main
codex plugin marketplace add 'https://github.com/patsnap/engineering-plugin.git' --ref "$branch"
codex plugin add patsnap-rd-plugin@patsnap-rd-plugins
```

安装完成后重启桌面端并新建对话。

## ZIP 安装

### 界面：上传单插件 ZIP

在仓库根目录打包单插件。目标分支须已提交所需的插件清单和 MCP 配置；`git archive` 不包含暂存区或未提交修改。

```bash
cd /absolute/path/engineering-plugin
branch=main
git archive --format=zip --output="../patsnap-rd-$branch.zip" "$branch:plugins/patsnap-rd"
```

本仓库同时保留两种受支持的格式：Agent Plugins 格式使用根目录 `plugin.json`、`mcp.json` 和 `skills/`；Codex 兼容格式使用 `.codex-plugin/plugin.json` 引用 `skills/` 和 `.mcp.json`。前者的根清单须声明 Agent Plugins 1.0 schema；兼容格式不要求额外的根清单。打包整个插件目录即可，无需包含仓库级 Marketplace 清单，也无需手动解压。

1. 打开桌面端 **Plugins / 插件 → Add / 添加 → Upload plugin archive / 上传插件压缩包**。
2. 选择生成的 `patsnap-rd-main.zip`，点击 **Add plugin / 添加插件**。
3. 上传完成后，在插件详情中安装或确认已安装，按提示连接 MCP，然后新建对话。

工作空间需允许上传插件及包含自定义 MCP 的插件。

# Claude Code（CC）

## 本地安装

### CLI：直接加载插件（开发调试）

在已有仓库中切换分支，直接加载插件目录，无需添加 Marketplace：

```bash
cd /absolute/path/engineering-plugin
branch=main
git switch "$branch"
claude --plugin-dir "$(pwd)/plugins/patsnap-rd"
```

插件仅在本次终端会话生效，不会持久安装到桌面端。

### CLI：安装插件（供后续本地会话使用）

此方式通过本地 Marketplace 安装，需要先登记市场，再安装插件：

```bash
cd /absolute/path/engineering-plugin
branch=main
git switch "$branch"
claude plugin marketplace add "$(pwd)"
claude plugin install patsnap-rd-plugin@patsnap-rd-plugins --scope user
```

安装后打开 **Claude 桌面应用 → Code**，在同一系统用户下新建本地项目会话，按提示连接 MCP。

## GitHub 安装

### 界面：从仓库安装插件

此方式先同步仓库中的 Marketplace，再选择插件安装。同步环境需能访问 `github.com`。此入口使用仓库默认分支 `main` 安装中文版。

1. 打开 **Claude 桌面应用 → Code**，点击输入框旁 **＋ → Add plugins**，进入 **Directory → Plugins**。
2. 点击 **Filter by** 右侧的 **＋（Add marketplace）**，选择 **Add from a repository**。
3. 展开 **URL / Select a repository**，在 **Search GitHub or paste a repository URL** 中粘贴以下 GitHub 仓库地址，并选中该地址：

   ```text
   https://github.com/patsnap/engineering-plugin.git
   ```

4. 点击 **Sync**，等待市场同步完成；此页面没有单独的分支选择字段。
5. 在插件目录中搜索 `patsnap-rd-plugin`，确认来源为 `patsnap-rd-plugins`，点击 **＋ / Install**，按提示完成安装。
6. 完成 MCP 连接提示后，在 **Code** 页新建会话。

若 **Sync** 提示出站网络受限，请检查同步环境对 `github.com` 的访问权限，也可使用下方的 CLI 或 ZIP 安装方式。

### CLI：从 GitHub 安装插件

在能访问 GitHub 的终端中，先登记中文版市场，再安装插件。

```bash
branch=main
claude plugin marketplace add "https://github.com/patsnap/engineering-plugin.git#$branch"
claude plugin install patsnap-rd-plugin@patsnap-rd-plugins --scope user
```

安装后打开 **Claude 桌面应用 → Code**，在同一系统用户下新建本地项目会话，按提示连接 MCP。

## ZIP 安装

### 界面：上传单插件 ZIP

在仓库根目录打包单插件，无需打包或添加 Marketplace。目标分支须已提交 `.claude-plugin/plugin.json`、Skills 和 MCP 配置；`git archive` 不包含未提交修改。

```bash
cd /absolute/path/engineering-plugin
branch=main
git archive --format=zip --output="../patsnap-rd-$branch.zip" "$branch:plugins/patsnap-rd"
```

1. 打开 **Claude 桌面应用 → Customize → Plugins → Add → Upload plugin**；在 Cowork 布局中先选择 **Cowork**，再打开 **Customize**。
2. 选择 `patsnap-rd-main.zip`，按提示完成上传并启用插件。
3. 在同一 Claude 账号下启动新的 Code 会话，确认插件已同步并可用，再按提示连接服务。

此入口将插件保存到 Claude 账号。同步到 Claude Code 需 v2.1.273 或更高版本、使用 Claude 账号登录，且组织允许插件同步。上传成功不等于已在 Code 中加载，需在目标会话确认。

### CLI：直接加载插件 ZIP（仅当前会话）

在仓库根目录打包单插件。目标分支须已提交 `.claude-plugin/plugin.json`、Skills 和 MCP 配置；`git archive` 不包含未提交修改。

```bash
cd /absolute/path/engineering-plugin
branch=main
git archive --format=zip --output="../patsnap-rd-$branch.zip" "$branch:plugins/patsnap-rd"
```

将 ZIP 手动传到安装机器，在终端直接加载，无需解压或添加 Marketplace：

```bash
branch=main
claude --plugin-dir "/absolute/path/packages/patsnap-rd-$branch.zip"
```

插件仅在本次终端会话生效，不会持久安装到桌面端。

# 验证与维护

## 验证

安装后检查插件、Skills 和 MCP 工具是否可用。

### 安装与能力加载

1. 在插件管理中确认`patsnap-rd-plugin` 已安装并启用，版本与仓库中的 `plugin.json` 一致；通过 Marketplace 安装时，来源为 `patsnap-rd-plugins`。
2. 新建对话，确认上述四个 Skill 均可被发现，并确认本插件提供的 MCP 工具已加载。
3. 检查实际调用的工具来源、服务地址与连接状态，确认使用的是本插件提供的 MCP。

### MCP 与 Skill 联动

分别验证四个流程：

> 使用 cost-case-apps，为我提供的零部件和功能寻找可借鉴的降本案例，比较优化前后的设计并保留来源。

> 使用 triz-solution-engine，针对我提供的工程问题生成创新或降本候选方案；我选定方案后再展开详情，复用原任务与方案 ID。

> 使用 patsnap-triz-case-library，根据我提供的技术矛盾寻找跨领域案例，说明检索条件、可迁移机制与适用边界。

> 使用 eureka-pulse，读取我指定的已有监控并生成上一个完整自然月的 HTML 简报；需要创建监控或持续跟踪时，另按实际请求执行。

检查技能是否加载、工具调用与参数是否正确、证据是否可追溯。案例检索应区分实际返回数量与全库命中量；方案生成应保留任务分支及 ID；情报简报应核对周期、来源与语言 Header。宿主缺少定时任务能力时说明限制，继续当前可独立执行的报告步骤，不宣称已创建任务。补充网页材料须记录来源、时点和实际读取范围。

### 常见问题

- **市场添加失败**：确认本地路径指向仓库根目录，或确认 GitHub 仓库地址和分支可访问。
- **Skill 未加载**：检查插件启用状态及 `plugin.json` 中的 `skills` 路径；刷新市场、更新插件后重新打开对话，仍未加载时重启客户端。
- **MCP 连接或调用失败**：检查 MCP 配置中的服务地址与网络连通性，依据实际错误定位问题。

## 维护

客户端适配在同一个分支内共存，不为 Codex 或 Claude Code 长期拆分发布分支。当前 `main` 默认中文；后续增加英文分支时保持相同交付契约。

Skill 的目录组织、工具适配、文件清理和检查要求见 [Skill 维护说明](SKILL_MAINTENANCE.md)。

- **修改 MCP**：同步编辑 `plugins/patsnap-rd/mcp.json` 和 `.mcp.json`，保持服务名称、地址及连接参数一致。
- **修改 Skill**：编辑 `plugins/patsnap-rd/skills/<skill-name>/SKILL.md` 及其引用资源，更新工具使用流程和结果要求。
- **新增插件**：在 `plugins/` 下创建独立插件目录，并在 `.codebuddy-plugin/marketplace.json`、`.claude-plugin/marketplace.json` 和 `.agents/plugins/marketplace.json` 中同步登记。
- **发布更新**：同步更新标准清单和三份兼容清单的版本号。共同改动先进入 `main`；后续增加英文分支时同步共同改动，并维护对应 README 的安装说明和交付规则。提交并推送后，再让用户刷新市场、更新插件。

## 发布标签

每次向 GitHub 发布插件更新，都在对应语种的发布提交上创建附注标签，并将标签推送到 `patsnap/engineering-plugin`。标签中的版本号取自该提交的 `plugins/patsnap-rd/plugin.json`，与三份客户端清单一致。附注中简述本次更新，方便查阅[版本记录](https://github.com/patsnap/engineering-plugin/tags)。

| 发布版本 | 标签格式 | 示例 |
|---|---|---|
| 中文版（`main`） | `v<版本号>-cn` | `v0.10.5-cn` |
| 英文版（发布时） | `v<版本号>-en` | `v0.10.5-en` |

中英文分别在各自发布时打标签。已发布的标签始终指向原提交，后续更新使用新版本号。

## 按发布标签打包

从对应语种的发布标签导出单插件。以下以中文版 `v1.0.0-cn` 为例。

```bash
release_tag=v1.0.0-cn
mkdir -p outputs/releases
git archive --format=zip --output="outputs/releases/patsnap-rd-$release_tag.zip" "$release_tag:plugins/patsnap-rd"
(cd outputs/releases && shasum -a 256 "patsnap-rd-$release_tag.zip" > "patsnap-rd-$release_tag.zip.sha256")
unzip -t "outputs/releases/patsnap-rd-$release_tag.zip"
```

ZIP 根目录包含标准清单、三份隐藏客户端清单、两份 MCP 配置及四个 Skill；不包含仓库市场清单、发布文档或工作区临时文件。将 ZIP 和 `.sha256` 校验文件一起分发。上文按分支打包的方式适合本地开发，正式发布使用此处的标签包。

## 参考

- [WorkBuddy：插件](https://www.workbuddy.cn/docs/workbuddy/Plugins)
- [WorkBuddy AI：快速开始](https://www.workbuddy.ai/docs/workbuddy/Quickstart)
- [Codex（ChatGPT 桌面端）：插件结构与本地市场](https://developers.openai.com/plugins/build/plugins)
- [Codex（ChatGPT 桌面端）：插件界面](https://learn.chatgpt.com/docs/plugins)
- [Codex / ChatGPT：插件上传权限](https://learn.chatgpt.com/docs/enterprise/apps-and-connectors)
- [Codex：CLI 命令](https://learn.chatgpt.com/docs/developer-commands)
- [Claude Code：桌面端插件安装](https://code.claude.com/docs/en/desktop#install-plugins)
- [Claude：上传插件与账号同步要求](https://support.claude.com/en/articles/13837440-use-plugins-in-claude)
- [Claude Code：插件安装与私有市场](https://code.claude.com/docs/en/plugins/install)
- [Claude Code：托管插件市场](https://code.claude.com/docs/en/plugins/host-marketplace)
- [Claude Code：CLI 参考](https://code.claude.com/docs/en/plugins/cli-reference)
- [Git：git archive](https://git-scm.com/docs/git-archive)
