# Skill 维护说明

本说明用于维护本仓库插件中的 Skills。安装与客户端验证见 [README](README.md)；本文件供维护者使用，无需让每个 Skill 在执行业务时加载。

## 修改范围

- 修改前明确是业务变更、工具适配、结构整理还是展示信息调整。
- 工具适配仅调整工具选择、调用衔接、关键参数规则、返回结果解释及能力缺失处理。保留原有能力、适用场景、业务步骤、确认节点、分析方法和交付要求。
- 工具无法直接提供某项证据时，说明缺口及受影响的结论；不因接口缺失而悄悄删去业务栏目，也不把样本、摘要或模型判断当作完整证据。
- 只有业务范围确实改变时，才相应修改 Skill 的能力说明、触发描述和流程。

## 目录与文件职责

Skill 存放在 `plugins/<plugin-name>/skills/<skill-name>/`。目录名与 `SKILL.md` 中的 `name` 保持一致，使用小写字母、数字和连字符。

名称优先描述业务能力，正文以业务职责和执行步骤说明其行为。每个 Skill 自包含：业务步骤和运行所需参考文档、模板及脚本均位于自身目录内；正文和用例不引用其他 Skill 的名称，也不要求转交或加载其他 Skill。复合任务在自身流程中写明执行步骤与边界。

| 文件或目录 | 职责 | 保留条件 |
|---|---|---|
| `SKILL.md` | 名称、触发描述、输入、业务流程、关键规则和交付要求 | 必需 |
| `references/` | 较长的方法、输出规范或工具使用要点 | 按需；从相关步骤引用并说明阅读时机 |
| `assets/` | 报告模板、样式等交付资源 | 实际用于生成输出时保留 |
| `scripts/` | 本地转换或稳定重复的处理程序 | 有明确用途，并注明依赖和调用方法 |
| `agents/openai.yaml` | 客户端展示名称与可选调用策略 | `interface.display_name` 使用本分支语言的业务名称；保留已有调用策略，调用标识仍使用 `SKILL.md` 的 `name` |
| `evals/` | 业务审核或行为验证用例 | 有维护价值时保留，不作为日常业务输入 |

插件配置统一维护：

- 标准清单：[plugin.json](plugins/patsnap-engineering/plugin.json)使用 Agent Plugins 1.0 schema，自动发现 `skills/` 和 `mcp.json`；与三份兼容清单保持版本、描述及展示信息一致。Codex 兼容格式仍受支持，并非所有 ZIP 都必须具有标准根清单；本仓库同时维护两种格式，打包时完整保留。
- 三份兼容插件清单：[WorkBuddy / CodeBuddy](plugins/patsnap-engineering/.codebuddy-plugin/plugin.json)、[Claude Code](plugins/patsnap-engineering/.claude-plugin/plugin.json)、[Codex](plugins/patsnap-engineering/.codex-plugin/plugin.json)保持版本、Skill 目录和 MCP 配置路径一致，共享 `./skills/` 与 `./.mcp.json`。标准清单、三份兼容清单及对应市场条目统一使用插件标识 `patsnap-engineering-plugin`，标准清单同时维护 `com.doubao` 和 `com.openai` 扩展。
- [标准 MCP 配置](plugins/patsnap-engineering/mcp.json)与[兼容 MCP 配置](plugins/patsnap-engineering/.mcp.json)分别使用 `streamable-http` 和 `http`，两份配置及 `extensions.com.doubao.mcpServers` 均只声明 `patsnap-engineering`，同一分支内两份配置的地址和鉴权策略保持一致。认证由宿主管理；脚本需要独立连接时使用用户或宿主提供的合法认证，不分发 API Key 表单、静态鉴权请求头或真实凭据。新增客户端专用配置时须核对清单优先级和同名服务合并规则；服务要求的 OAuth 元数据须有真实依据，不能猜测端点或客户端 ID。
- 发布时同步更新 `mcp.json` 和 `.mcp.json` 的 `X-Patsnap-Plugin-Version`，确保与四份插件清单的版本一致。两个分支的 `X-Patsnap-Plugin-Id` 均使用 `patsnap-rd-plugin`。手动连接示例不带这两个请求头。
- 三份市场清单：[WorkBuddy / CodeBuddy](.codebuddy-plugin/marketplace.json)、[Claude Code](.claude-plugin/marketplace.json)、[Codex](.agents/plugins/marketplace.json)登记同一插件目录与展示描述，按各自客户端格式维护。

## 描述怎么写

插件的 `description` 说明面向谁、提供哪些主要能力和工作流。插件清单、市场清单及 README 的介绍在能力范围上保持一致，避免将某个底层工具的能力表述为已提供完整 Skill 流程。

Skill 的 `description` 说明该 Skill 做什么、何时使用；详细方法和调用规则放在正文或参考文件。工具适配不应顺带改写其业务定位。

展示名称通过各 Skill 的 `agents/openai.yaml` 配置：中文分支使用中文名，英文分支使用英文名。README 仅展示本分支语言的业务名称和简介，可保留调用标识；展示名称不替代目录名及 `name`。

Skill 通常无需反复提及插件名称、服务地址、MCP 兼容性或“只能使用指定 MCP”。围绕实际可用工具编写执行规则即可；确有依赖或限制影响业务执行时，在相关步骤说明。

### 语言版本与交付契约

品牌展示按文本和交付语言统一：中文使用“智慧芽”，英文使用“Patsnap”；双语文档按段落语言处理，报告中的品牌文字随交付语言调整。插件标识、目录名、工具名、URL 和 `APP_ID` 等连接参数保留原值。

插件正式展示名为“智慧芽价值工程专家插件”，开发者／作者为“Patsnap”。市场名为“智慧芽研发工程插件市场”。

`main` 默认英文，`release-cn` 默认中文。用户明确指定的交付语种优先。对话、正文、模板标签、表头、图例与网页 `lang` 随交付语种调整。检索语种和法域独立确定，保留证据原文与定位，必要时标注译文。

两个分支的能力、执行规则、交付格式、章节、字段、模板结构、样式、工具配置及版本保持一致。分支差异限于默认语种、翻译、本地化文案和 MCP 服务地址。每个分支内的标准与兼容配置使用同一地址。共同改动先进入 `main`，再同步到 `release-cn`。发布前用相同证据验证两个语种的章节、字段及文件清单，并逐项核对分支差异。README 和维护说明的规则同步，正文可按分支语种本地化。

## 必需工具

发布前核对两个端点的工具清单、参数、可见范围和步骤间数据传递。`read_export_image` 仅供 App 调用。加载技能后跳过 MCP 的 `readme`。在 Codex、Claude Code、CodeBuddy、WorkBuddy 和豆包中验证全新安装和升级。

| Skill | 必需工具 |
|---|---|
| `engineering-cost-case-search` | `search_cost_cases`, `render_cost_cases` |
| `engineering-triz-case-search` | `list_triz_search_terms`, `search_triz_case` |
| `engineering-triz-concept-generation` | `analyze_components`、`analyze_causal_chain`、`search_solution_evidence`、`generate_concept_solutions`、`generate_solution_detail`、`read_export_image` |
| `engineering-cost-reduction` | `upload_file`、`map_component_costs`、`standardize_bom`、`three_dimensional_cross_industry_benchmark`、`three_dimensional_extreme_subtraction`、`three_dimensional_function_search`、`three_dimensional_system_architecture_reconstruction`、`three_dimensional_material_selection`、`three_dimensional_manufacturing_process_selection`、`three_dimensional_fastening_process_selection`、`triz_analyze_trimming`、`triz_retrieve_patents`、`triz_generate_solutions`、`value_engineering`、`first_principles`、`evaluate_solutions`、`generate_report`、`generate_solution_image` |
| `engineering-feasibility-assessment` | `decompose_engineering_problem`、`assess_solution_feasibility`、`search_patent`、`search_literature`、`build_patent_boolean_query`、`generate_feasibility_report`、`generate_optimized_solution` |

## 工具使用说明保留到什么程度

修改工具调用前，读取目标 MCP 的当前工具列表和相关工具定义，核对输入、输出及限制。执行所需规则保存在各 Skill 自身的参考文档中；路由变更时同步相关内置文档，运行时不依赖目录外的公共文件。不要凭旧工具名、历史回执或其他服务的接口推断当前能力。仅在验证具体调用行为确有必要时执行范围明确的检索。

Skill 中保留三类内容：

1. **调用衔接**：何时调用、先后顺序，以及前一步的结果如何传给下一步。
2. **关键参数规则**：会改变业务结果或容易误用的组合，例如布尔检索与其他策略不能混用、公开件与同族折叠口径的选择。
3. **必要字段含义**：后续分析依赖的字段，例如命中总量与本页返回数量、公司身份与申请人身份、参考表达式与可执行查询的区别。

完整参数列表、类型、默认值、分页上限、语言枚举和返回结构以运行时工具定义为准。无需将接口文档或工具列表快照复制进 Skill；也不维护不存在的旧字段或历史工具别名。

工具返回、用户材料和 Skill 自行计算的报告字段要明确区分。缺失字段不能当作零值；链接不等于已读内容；工具执行成功不等于分析结论成立。

## 是否需要独立工具参考文件

独立工具参考文件不是必需配置。按内容决定：

- 规则简短或与主流程高度重复：直接放入 `SKILL.md` 对应步骤。
- 规则较长、涉及多个阶段且有独立阅读价值：放入 `references/tool-usage.md`，链接名称使用“工具使用要点”。
- 同一规则在一个 Skill 中尽量只维护一处；主流程保留调用目的，细节通过链接引用。
- 不为统一目录而给所有 Skill 建立相同文件，也不要求执行时先读全部参考资料。

例如，[研发降本案例库](plugins/patsnap-engineering/skills/engineering-cost-case-search/SKILL.md)将检索和展示规则放在主流程中；较长的规则按需独立保存。

## 新增、删除与整理

新增 Skill 时，先核对业务范围和资源用途，再整理为包含 `SKILL.md` 的目录。导入的 `.skill` 文件如为压缩包，检查目录结构后解包，避免多套一层目录；清理缓存、临时产物和无实际用途的附带文件。

删除文件前检查 Markdown 链接、正文中的路径、脚本依赖、模板引用和用例输入。重复安装说明、独立连接配置、过期接口快照可在用途已由其他文件承接后删除；方法文档、模板、脚本和有效用例不能仅因不在主流程中直接引用就删除。

重命名或删除 Skill 时，同步更新 README 的目录、说明和验证示例，以及其他文件中的引用。插件已通过目录声明加载 Skills 时，无需另建逐个 Skill 的注册清单。

文档描述当前能力、使用方法和维护规则。详细提交历史、测试执行流水和临时排障记录由版本控制或任务记录保存。

## 确认节点与评测

用户确认、人工选择和专业复核是业务流程的一部分。不得为提高自动化用例通过率、增加工具调用或实现单轮完成而取消、前移、后移或改为 Agent 自检。变更这些节点必须有明确的业务需求依据。

评测区分触发、等待确认、等待材料、工具执行和最终交付。命中正确流程后在规定节点等待用户，是有效的阶段结果；该阶段没有工具调用不能单独判为失败。需要验证后续工具调用的用例应提供真实可采用的前序确认或多轮交互，不让 Agent 代造确认、把普通任务请求当作所有节点已批准，或把沉默和超时视为同意。限额、工具故障与业务等待分别记录。

## 修改后的检查

按改动范围检查：

- **结构与引用**：`SKILL.md` 的 YAML 可解析且包含 `name`、`description`；目录与名称一致；JSON 配置有效；链接、路径和资源引用存在。
- **业务范围**：工具适配前后，场景、业务步骤、确认节点、方法和交付要求保持一致；工具缺失的处理不虚构能力或证据。
- **工具使用**：名称与衔接符合当前定义，关键参数组合有效，命中、样本、同族及本地计算口径区分清楚。
- **资源改动**：修改脚本时运行代表性输入；修改模板时检查生成结果；修改审核规则时使用相关业务用例验证。
- **客户端验证**：发布前按 README 检查 Skill 发现、工具加载及受影响流程。文档和格式检查通过不能表述为已完成真实业务联调。

可使用当前环境提供的 Skill 校验工具检查结构，并运行 `git diff --check` 检查补丁格式。验证应针对实际改动；仅修改描述或链接时，无需重跑全部业务检索。

发布时更新插件版本，确认市场描述、README 和实际内容一致，再按仓库发布流程提交并分发。普通本地文档整理无需逐次递增版本；真实凭据和个人客户端配置不提交到仓库。

## 本地安装

### WorkBuddy

在已有仓库中选择当前分支：

```bash
cd /absolute/path/rd-plugin
branch=release-cn
git switch "$branch"
pwd
```

1. 打开 **专家·技能·连接器 → 技能 → 套件 → 添加市场**。
2. 在 **市场源** 填入 `pwd` 输出的仓库根目录，点击 **提交**。
3. 选择 `patsnap-engineering-plugins → patsnap-engineering-plugin → 安装`，启用后新建任务。

### Codex

市场和插件分别显示为 **智慧芽研发工程插件市场**、**智慧芽价值工程专家插件**。

在已有仓库中选择当前分支：

```bash
cd /absolute/path/rd-plugin
branch=release-cn
git switch "$branch"
pwd
```

1. 打开桌面端 **Plugins / 插件 → Add / 添加 → Add a marketplace / 添加市场**。
2. 在 **Source / 来源** 中填写 `pwd` 输出的仓库根目录绝对路径。该目录须包含 `.agents/plugins/marketplace.json`。
3. 在 **Git ref / 分支** 中填写 `release-cn`，与上方切换的本地分支保持一致。
4. 点击 **Add marketplace / 添加市场**，等待市场加载完成。
5. 在市场列表选择 **智慧芽研发工程插件市场**，找到 **智慧芽价值工程专家插件**，点击 **＋ / Install** 安装。
6. 完成连接提示，确认插件已安装并启用，然后新建对话。

#### CLI：Marketplace → 插件

```bash
cd /absolute/path/rd-plugin
branch=release-cn
git switch "$branch"
codex plugin marketplace add "$(pwd)"
codex plugin add patsnap-engineering-plugin@patsnap-engineering-plugins
```

安装完成后重启桌面端并新建对话。

### Claude Code

在已有仓库中切换分支，直接加载插件目录，无需添加 Marketplace：

```bash
cd /absolute/path/rd-plugin
branch=release-cn
git switch "$branch"
claude --plugin-dir "$(pwd)/plugins/patsnap-engineering"
```

插件仅在本次终端会话生效，不会持久安装到桌面端。

#### CLI：安装插件（供后续本地会话使用）

此方式通过本地 Marketplace 安装，需要先登记市场，再安装插件：

```bash
cd /absolute/path/rd-plugin
branch=release-cn
git switch "$branch"
claude plugin marketplace add "$(pwd)"
claude plugin install patsnap-engineering-plugin@patsnap-engineering-plugins --scope user
```

安装后打开 **Claude 桌面应用 → Code**，在同一系统用户下新建本地项目会话，按提示连接 MCP。

## 验证

安装后检查插件、Skills 和 MCP 工具是否可用。

### 安装与能力加载

1. 在插件管理中确认 `patsnap-engineering-plugin` 已安装并启用，版本与仓库中的 `plugin.json` 一致；通过 Marketplace 安装时，来源为 `patsnap-engineering-plugins`。
2. 升级后刷新插件，按提示授权 `patsnap-engineering`。新建对话，确认五个 Skill 均可用，且本插件仅连接配置中的一个服务。如仍有旧连接，先核对来源，再停用重复的手动配置。
3. 核对使用说明工具 `readme` 和 36 个业务工具的定义和可见范围，验证概念选择、基线确认与报告数据传递。

### MCP 与 Skill 联动

分别验证五个流程：

> 使用 engineering-cost-case-search，为我提供的零部件和功能寻找可借鉴的降本案例，比较优化前后的设计并保留来源。

> 使用 engineering-triz-concept-generation 比较创新方案，等我选定后再展开详情。

> 使用 engineering-cost-reduction 建立风机总成成本基线，等我确认后再继续。

> 使用 engineering-feasibility-assessment 评估我的方案并报告限制条件。

> 使用 engineering-triz-case-search，根据我提供的技术矛盾寻找跨领域案例，说明检索条件、可迁移机制与适用边界。

检查技能是否加载、工具调用与参数是否正确、证据是否可追溯。案例检索应区分实际返回数量与全库命中量；展开详情时应保留选中的方案与证据。

### 常见问题

- **市场添加失败**：确认本地路径指向仓库根目录，或确认 Git 地址可访问、SSH 权限已配置且文件已推送。
- **Skill 未加载**：检查插件启用状态及 `plugin.json` 中的 `skills` 路径；刷新市场、更新插件后重新打开对话，仍未加载时重启客户端。
- **MCP 连接或调用失败**：检查 MCP 配置中的服务地址与网络连通性，依据实际错误定位问题。

## 打包与发布

### 上架字段

- WorkBuddy 和豆包使用「智慧芽价值工程专家插件」，连接器单独显示为「智慧芽价值工程连接器」。标签选工程创新、产品降本、工程案例。
- ChatGPT 选择 `Productivity`，浅色和深色品牌色分别为 `#0A3DFF` 和 `#0FCC7A`。Claude 选择 `Productivity` 和 `Data & analytics`，Open 市场选择 `R&D-Innovation`。
- 示例提问按 Codex 清单的 `defaultPrompt` 顺序填写。上架前核对 512×512 浅色和深色图标、安装截图及审核账号。插件和独立连接器分开提交。

### 创建发布包

验证 `release-cn` 的发布提交后，在仓库根目录从对应标签生成单插件包和豆包专用包。

```bash
tag=v1.1.5-cn
mkdir -p dist
git archive --format=zip -o "dist/patsnap-engineering-$tag.zip" "$tag:plugins/patsnap-engineering"
unzip -t "dist/patsnap-engineering-$tag.zip"
shasum -a 256 "dist/patsnap-engineering-$tag.zip"
doubao="dist/patsnap-engineering-plugin-${tag#v}-doubao.zip"
git archive --format=zip -o "$doubao" "$tag:plugins/patsnap-engineering" plugin.json mcp.json skills com.doubao assets LICENSE
unzip -t "$doubao"
shasum -a 256 "$doubao"
```

为 `v1.1.5-cn` 创建 GitHub Release，上传两个 ZIP。WorkBuddy 使用完整仓库压缩包，README 指向 release-cn 分支，固定版本可使用对应标签。与 `v1.1.5-en` 同步发布，逐个验证 README 下载链接、全新安装和升级。
