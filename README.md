<div align="center">

<img src="assets/logo.png" alt="智慧芽" height="72">

# 智慧芽价值工程专家插件

### 研发与价值工程

结合专利和工程案例，帮助研发和工程团队解决设计难题、评估方案可行性、降低产品成本。<br>
插件内置 5 个技能和智慧芽价值工程连接器，无需单独配置连接器。

<p>
  <a href="#安装"><img src="https://img.shields.io/badge/安装到-Claude_Code-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="安装到 Claude Code"></a>
  <a href="#安装"><img src="https://img.shields.io/badge/安装到-Codex-1F2328?style=for-the-badge" alt="安装到 Codex"></a>
</p>

<p>
  <a href="https://open.zhihuiya.com/?from=github"><img src="https://img.shields.io/badge/官网-open.zhihuiya.com-0A5BFF" alt="官网"></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/版本-v1.1.5--cn-0A5BFF" alt="版本 v1.1.5-cn"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/许可证-Apache--2.0-555" alt="Apache 2.0 许可证"></a>
  <a href="https://github.com/patsnap/engineering-plugin"><img src="https://img.shields.io/badge/docs-English-555" alt="English"></a>
</p>

[适用场景](#适用场景) · [效果演示](#效果演示) · [安装](#安装) · [选择 Skill](#如何选择-skill) · [常见问题](#常见问题) · [TRIZ 和 DFMA](#trizdfma-和价值工程) · [数据与安全](#数据与安全) · [故障排查](#故障排查)

</div>

<br>

**最快的安装方法：** 打开 Claude Code 或 Codex，将以下内容发送给 AI：

```
帮我安装 https://github.com/patsnap/engineering-plugin 的中文版（release-cn 分支），然后引导我登录智慧芽账号。
```

使用前需注册智慧芽账号。其他安装方式见[安装](#安装)。

## 适用场景

| 适用任务 | 插件提供的帮助 |
|-|-|
| <img src="https://api.iconify.design/lucide/scale.svg?color=%230A5BFF&height=18" width="18" alt="" align="top"> **解决相互冲突的性能要求。** 例如，加强散热会增大噪声，提高刚度会增加重量。 | 用 TRIZ（一套解决工程矛盾的方法）分析冲突，结合你给出的设计约束生成候选方案。 |
| <img src="https://api.iconify.design/lucide/piggy-bank.svg?color=%230A5BFF&height=18" width="18" alt="" align="top"> **在保留必要功能的前提下降本。** | 用 DFMA（面向制造和装配的设计）分析必须保留的功能，提出可以取消或合并的零件、紧固件和工序。 |
| <img src="https://api.iconify.design/lucide/wrench.svg?color=%230A5BFF&height=18" width="18" alt="" align="top"> **在改模之前评估其他方案。** | 提供多种可比较的技术路线，包括更保守的备选方案。 |
| <img src="https://api.iconify.design/lucide/users.svg?color=%230A5BFF&height=18" width="18" alt="" align="top"> **为降本评审寻找新思路。** | 检索同类零部件的降本案例，以及其他行业的 TRIZ 案例。 |

**适合使用的阶段：** 设计评审或成本评审前、投入改模前，或已有改进措施未达到预期、需要重新寻找方向时。

**在价值工程（VA/VE）工作中，** 插件辅助提出方案、查找案例。成本核算和最终决策仍由团队完成。

## 使用流程

```mermaid
graph LR;
  A["描述任务"] --> B["AI 选择合适的 Skill"];
  B --> C["生成解决方案"];
  C --> D["比较候选方案"];
  D --> E["选定方案，查看详情和验证建议"];
  B --> F["检索案例"];
  F --> G["比较优化前后的设计"];
  G --> H["借鉴适用的做法"];
```

## 效果演示

### 生成解决方案

> 以下三个示例来自旧版，尚未用当前版本复测，也未经工程师评审。

描述问题，比较候选方案，再选定一个查看详情。

#### 1,000 W 芯片冷板：提高散热能力，降低堵塞风险

<p align="center"><img src="assets/example-cold-plate.png" alt="冷板堵塞，插件的分析过程：识别矛盾，应用 TRIZ 第 1 条原理，查找相关专利，给出优先验证项。3 个方案中的首选：采用分支流道" width="800"></p>

#### 另外两个示例

| 不改模具，改善外壳翘曲 | 100 W 路灯降本 15% |
|-|-|
| <img src="assets/example-housing.png" alt="10 个方案之一：使用托架冷却外壳" width="400"> | <img src="assets/example-street-light.png" alt="64 个候选中的首选：取消冗余翅片" width="400"> |
| 冷却时对法兰施加少量反向预弯，利用收缩抵消翘曲。 | 加厚底座以分散热量，并取消可能冗余的散热翅片。 |
| **优先验证：** 合适的反向预弯量 | **优先验证：** 最高温工况下 LED 和驱动电源的温度 |

<details>
<summary><b>三个示例的完整提问、TRIZ 思路和相关专利</b></summary>

<br>

| | 冷板 | 外壳 | 路灯 |
|-|-|-|-|
| **提问** | *单颗芯片功耗 1,000 W，现有冷板散热能力不足。减小流道宽度可以改善散热，但容易堵塞，有哪些解决方案？* | *玻纤增强尼龙外壳的密封法兰翘曲 0.8 mm，修改模具之前可以尝试哪些方案？* | *100 W LED 路灯要降本 15%，同时保持 IP66 防护等级，应从哪里入手？* |
| **TRIZ 思路** | 分割（第 1 条原理） | 预先反作用（第 9 条原理） | 参数变化（第 35 条原理）和局部质量（第 3 条原理） |
| **相关专利** | US20260293042A1，一种采用分支流道的冷却块。该设计针对洁净冷却液，堵塞风险需要另行测试。 | 排名第一的是另一个方案：用扁平玻纤替代部分圆形玻纤。该方案引用 CN122958850A，专利在尼龙 6 中混用两种玻纤，而本次分析假设外壳材料为尼龙 66。 | EP4852635A1，一种车载电子设备的散热器。思路可能适用，但尺寸和温度参数不能直接套用。 |
| **其他建议** | 采用锥形针翅，使间隙向翅尖方向逐渐增大；或在入口增设带旁路的过滤器 | 降低充模过程中的剪切，或用加热夹具校平法兰 | 由驱动电源承担光控功能，或选用更小规格的驱动电源 |

</details>

<sub>以上为 2026 年 12 月以英文提问得到的实际结果，此处为中文摘要。方案尚未经过工程师评审或测试。15% 为降本目标，不代表已实现的降幅。重新生成时，方案排名可能不同。</sub>

### 检索降本案例

说明零部件及其功能，比较优化前后的设计。以压缩机隔振底板为例，检索返回 5 个案例，其中最接近的来自冰箱：

| | 优化前 | 优化后 |
|-|-|-|
| **设计** | 冲压钢托盘，接水盘为独立零件 | 整体模塑成型，集成接水盘 |
| **材料** | 1 mm 低碳钢板 | 玻纤织物增强聚氨酯 |
| **重量** | 约 1.3 kg | 约 0.95 kg |

<sub>以上为 2026 年 12 月以英文检索得到的实际结果，此处为中文摘要。该案例来自专利，重量数据描述的是专利中的设计，并非我们对产品的实测值。</sub>

### 如何核对结果

- **相关专利：** 每个方案的详情都会引用一件相关专利。可以查阅原文，对比其适用条件与你的设计。
- **尚未证实的内容：** 方案详情会说明哪些内容仍需证实，以及优先验证项。
- **案例的适用条件：** 降本案例会说明原设计的使用条件，借鉴前请与你的零件核对。

## 安装

**从旧版迁移**　如果已安装 `patsnap-rd-plugin`，先停用旧插件，移除旧市场 `patsnap-rd-plugins` 后按下方步骤重新添加。若曾手动连接 `patsnap-rd`，请停用重复连接。

最快的方法是[将安装提示发送给 AI](#智慧芽价值工程专家插件)，由它完成安装。如需手动安装，请按所用客户端的步骤操作。

### 开始之前

- 注册智慧芽账号。
- 可用工具取决于所在组织和成员权限。
- 中文版在 `release-cn` 分支，英文版在 `main` 分支。同一个客户端只安装一个版本。
- 对话和结果默认使用中文，需要其他语言时可在提问中说明。引用的原文保留原语言。

### <img src="https://cdn.simpleicons.org/claude" width="18" alt="" align="top"> Claude Code

**在 Claude 桌面应用中**

1. 打开 **Customize → Plugins → Discover**，点击 **＋（Add marketplace）→ Add from a repository**。
2. 在 **URL** 中填入 `patsnap/engineering-plugin#release-cn`，点击 **Sync**。
3. 在 **Personal → patsnap-engineering-plugins** 中找到发布者为 **Patsnap** 的插件，点击 **Install**。

如果安装后显示的是英文版，请改用下面的终端命令。

**在终端中**

```bash
claude plugin marketplace add "patsnap/engineering-plugin#release-cn"
claude plugin install patsnap-engineering-plugin@patsnap-engineering-plugins --scope user
```

**登录：** 打开插件详情 **Connectors → patsnap-engineering**。如果显示 **Not connected**，点击 **Connect**，在浏览器中登录智慧芽并授权。在终端中，运行 `/mcp`，选择 `patsnap-engineering`。看到 **Connected** 后新建会话。

### <img src="https://api.iconify.design/logos/openai-icon.svg?height=18" width="18" alt="" align="top"> Codex

Codex 应用、Codex 命令行和 ChatGPT 桌面端的 Codex 模式均可使用。

**在应用中**

1. 打开 **Plugins → Add → Add a marketplace**。
2. 在 **Source** 中填入 `patsnap/engineering-plugin`，**Git ref** 填 `release-cn`，**Sparse paths** 留空，点击 **Add marketplace**。
3. 打开 **智慧芽研发工程插件市场**，选择**智慧芽价值工程专家插件**，点击 **Install**。

**在终端中**

```bash
codex plugin marketplace add patsnap/engineering-plugin --ref release-cn
codex plugin add patsnap-engineering-plugin@patsnap-engineering-plugins
```

**登录：** 按提示在浏览器中登录并授权。如果没有自动打开，在插件详情页找到 **MCP servers → patsnap-engineering**，点击设置齿轮，再点 **Authenticate**。完成后新建对话。

### WorkBuddy

1. 打开 **专家·技能·连接器 → 技能 → 套件 → 添加市场**。国际版入口为 **Experts · Skills · Connectors → Skills → Plugins → Add Marketplace**。
2. 将中文版 ZIP 链接（`https://github.com/patsnap/engineering-plugin/archive/refs/heads/release-cn.zip`）粘贴到 **市场源** 并提交。
3. 在 `patsnap-engineering-plugins` 中安装并启用 `patsnap-engineering-plugin`。
4. 打开 **连接器 → 自定义连接器 → 我的 MCP**，找到 `patsnap-engineering`，点击**连接**并在浏览器中授权，然后新建任务。

### 其他 AI 客户端

如果客户端不支持安装插件，可以直接连接插件使用的 MCP 服务「**智慧芽价值工程连接器**」。下表列出 36 个业务工具，其中 1 个仅供 App 使用，另有 `readme` 提供使用说明。直接连接不包含 5 个 Skill。插件已内置该服务，安装插件后无需重复添加。

**Claude.ai 和 ChatGPT：** 在 connector 设置中添加自定义 connector，填入以下地址：

```
https://connect.zhihuiya.com/cfbe24/logic-mcp
```

**其他 MCP 客户端**（Cursor、VS Code、Windsurf 等）：在客户端的 MCP 配置中添加：

```json
{
  "mcpServers": {
    "patsnap-engineering": {
      "type": "http",
      "url": "https://connect.zhihuiya.com/cfbe24/logic-mcp"
    }
  }
}
```

### <img src="https://api.iconify.design/lucide/circle-check.svg?color=%231F2328&height=18" width="18" alt="" align="top"> 验证安装

新建一个对话，发送：

```
请确认 patsnap-engineering-plugin 已启用、Skill 已加载，并调用 list_triz_search_terms 验证连接；如果需要登录，请提示我，登录后继续验证。
```

### 更新和卸载

```bash
claude plugin update patsnap-engineering-plugin@patsnap-engineering-plugins      # 更新后重启 Claude Code 生效
claude plugin uninstall patsnap-engineering-plugin@patsnap-engineering-plugins
```

## 如何选择 Skill

描述任务后，AI 会自动选择合适的 Skill，也可以在提问中指定。

| 任务 | Skill | 提问示例 | 获得的结果 |
|-|-|-|-|
| 了解同类零部件的降本方法 | `engineering-cost-case-search` | *为压缩机底板找降本案例，它负责承载机组并隔离振动。* | 优化前后的结构、材料和工艺对比，可按行业、产品品类或降本方法筛选 |
| 借鉴其他行业的解决方法 | `engineering-triz-case-search` | *找重型旋转设备支撑平台隔离振动的 TRIZ 案例。* | TRIZ 案例，以及可借鉴的内容和仍需验证的内容 |
| 降低产品或零部件成本 | `engineering-cost-reduction` | *用 DeepCost 降低风机装配成本，保留风量和使用寿命。* | 减少零件、简化装配或改进工艺的候选方案 |
| 解决技术难题，同时兼顾其他性能 | `engineering-triz-concept-generation` | *用 TRIZ 比较防止扫地机器人滚刷轴端卷入长发的方案。* | 可供比较的候选方案，选定后可查看完整详情 |
| 评估已有方案 | `engineering-feasibility-assessment` | *评估 300 W 加热器能否在 5 分钟内将 1 kg 水从 20 °C 加热到 60 °C。* | 工程核算、关键约束和可行性判断 |

比较新的 TRIZ 方案时，插件先展示组件模型，等你确认后再分析原因。你选定关键问题后，插件会检索专利证据并比较方案。选中方案可查看详情。想跳过分析时，可以明确要求直接生成方案。

工程降本先确认成本基线。两个案例库均展示实际检索条件。

<details>
<summary><b>36 个业务工具</b></summary>

<br>

| 用途 | 工具 |
|---|---|
| TRIZ 创新方案 | `analyze_components`、`analyze_causal_chain`、`search_solution_evidence`、`generate_concept_solutions`、`generate_solution_detail` |
| 仅 App 读取图片 | `read_export_image` |
| 成本基线 | `upload_file`、`map_component_costs`、`standardize_bom` |
| 设计与工艺优化 | `three_dimensional_cross_industry_benchmark`、`three_dimensional_extreme_subtraction`、`three_dimensional_function_search`、`three_dimensional_system_architecture_reconstruction`、`three_dimensional_material_selection`、`three_dimensional_manufacturing_process_selection`、`three_dimensional_fastening_process_selection` |
| TRIZ 裁剪 | `triz_analyze_trimming`、`triz_retrieve_patents`、`triz_generate_solutions` |
| 降本分析与交付 | `value_engineering`、`first_principles`、`evaluate_solutions`、`generate_report`、`generate_solution_image` |
| 工程可行性分析 | `decompose_engineering_problem`、`assess_solution_feasibility`、`generate_feasibility_report`、`generate_optimized_solution` |
| 可行性辅助检索 | `search_patent`、`search_literature`、`build_patent_boolean_query` |
| 降本案例 | `search_cost_cases`、`render_cost_cases` |
| TRIZ 案例 | `search_triz_case`、`list_triz_search_terms` |

</details>

## 常见问题

**与直接向 AI 提问有什么区别？**<br>
通用 AI 也能提出思路，并可能了解 TRIZ。插件的区别在于：方案详情会列出相关专利和优先验证项，还可以检索降本案例和 TRIZ 案例。核对方法见[如何核对结果](#如何核对结果)。

**不了解 TRIZ，可以使用吗？**<br>
可以。用日常的技术语言描述问题即可。结果中的 TRIZ 术语可参见 [TRIZ 概念说明](#trizdfma-和价值工程)。

**可以读取 CAD 文件或图纸吗？**<br>
DeepCost 支持 Excel 物料清单及 PDF、PNG、JPEG、WebP 图纸。原生 CAD 文件请先导出为支持的脱敏图纸，或用文字说明零件和约束。

**如何收费？**<br>
插件可免费安装。生成方案、查看方案详情和检索案例会消耗额度，定价和免费额度以智慧芽官网为准。

## TRIZ、DFMA 和价值工程

| 方法 | 关注的问题 | 插件提供的帮助 |
|-|-|-|
| **TRIZ**（发明问题解决理论） | 如何改善一项性能，同时避免另一项性能下降？ | 针对矛盾生成候选方案，并检索其他行业的 TRIZ 案例 |
| **DFMA**（面向制造和装配的设计，即 DFM 加 DFA） | 哪些零件、紧固件或工序可以取消或简化？ | 根据设计描述，提出可以取消、合并或改进工艺的部分 |
| **价值工程**（VA/VE） | 零件需要实现什么功能，能否以更低成本实现？ | 辅助提出方案、查找案例。成本核算和最终决策仍由团队完成 |

<details>
<summary><b>TRIZ 概念说明</b></summary>

<br>

TRIZ 是从大量专利中总结出的方法。其主要发现是，不同行业的技术问题往往包含相同的矛盾，可以用相同的原理解决。使用插件无需掌握这些术语，但结果中会出现。

| 概念 | 含义 | 示例 |
|-|-|-|
| **技术矛盾** | 改善一项性能，导致另一项性能下降 | 流道越细，散热能力越强，但越容易堵塞 |
| **物理矛盾** | 同一个零件需要具备两种相反的特性 | 流道要窄以利于散热，又要宽以便颗粒通过 |
| **分离原理** | 让两种特性出现在不同的位置、时间或条件下 | 仅在芯片上方采用窄流道，其他位置采用宽流道 |
| **40 个发明原理** | 解决矛盾的一套标准思路 | 分割（第 1 条）：将一条长流道拆分为多段短流道 |
| **功能分析** | 分析零件之间的相互作用，识别有害、不足或缺失的作用 | 外侧翅片可能增加了重量，但散热作用有限 |
| **裁剪** | 取消一个零件，由其他零件承担其功能 | 取消光控器，由驱动电源控制开关灯 |

**熟悉 TRIZ？** 可以在提问中写明需要改善的参数和随之恶化的参数，或指定发明原理，AI 可按这些条件检索案例。

</details>

## 使用技巧

- 说明产品类型、当前问题和改进目标。
- 列出设计约束，例如尺寸、密封、强度或现有模具。
- 给出量化目标，例如温度、噪声或成本。
- 降本任务还需说明主要零件、材料、工艺和年产量。
- 保留目标、工况和约束，去除敏感信息。

## 数据与安全

- 插件连接一个智慧芽 MCP 服务：`https://connect.zhihuiya.com/cfbe24/logic-mcp`。客户端调用工具时，会通过 HTTPS 发送你的问题描述或检索词。方案由智慧芽 Eureka RD 生成。
- **请勿提交商业秘密、受保密协议约束或受出口管制的资料。** 请改用概括性描述。
- 登录在浏览器中通过智慧芽账号完成，插件不保存任何凭证。
- Skill 为 Markdown 格式的说明文件。插件不包含脚本或 hook。
- 智慧芽的数据处理说明见[信任中心](https://trust.patsnap.com/)和[隐私政策](https://www.zhihuiya.com/legal/privacy)。

## 局限

- 方案和降本估算用于支持工程评审，不是已验证的结果。修改设计前请先测试。
- 相关专利仅供参考，不能证明方案适用于你的零件，也不代表可以自由实施。专利风险需要另行排查。
- 案例检索返回的是最接近的结果，返回数量不等于案例库总量。

## 故障排查

| 问题 | 处理方法 |
|-|-|
| 工具未显示 | 安装后重启 AI 客户端，并确认 MCP 服务已启用。 |
| 无法连接 | 检查 MCP 地址是否和[其他 AI 客户端](#其他-ai-客户端)中的一致，以及网络是否允许访问。 |
| 点 **Sync** 时提示网络受限 | Claude 桌面应用无法访问 GitHub。改用终端命令。 |
| 在终端安装后，桌面端未显示插件 | 重启桌面端并新建会话，确认使用同一个系统用户。 |
| 同一工具重复出现 | 仍有旧连接或手动添加的连接。核对来源后，停用重复的连接。 |
| 登录失败 | 在客户端中重新打开 patsnap-engineering 连接，再次点击 **Connect** 或 **Authenticate**，并在浏览器中完成登录。 |
| 找不到 Skill | 确认插件已启用，更新插件市场和插件后新建对话，必要时重启客户端。 |
| 提示问题描述过长 | 按当前工具的输入要求缩短背景描述，保留目标和设计约束。 |
| 生成过程中断 | 让 AI 继续原任务。重新发起会再次消耗额度。 |

## 支持

- 问题反馈和功能建议请提交 [issue](https://github.com/patsnap/engineering-plugin/issues)。
- 打包、测试和发布方法见 [Skill 维护说明](SKILL_MAINTENANCE.md#打包与发布)。
- 报告安全问题请参阅[安全问题报告方式](SECURITY.md)。
- [帮助中心](https://help.zhihuiya.com/help/) · [隐私政策](https://www.zhihuiya.com/legal/privacy) · [服务条款](https://www.zhihuiya.com/legal/terms) · [版本记录](CHANGELOG.md)

## 许可证

[Apache 2.0 许可证](LICENSE)

---

<p align="center">如果智慧芽价值工程专家插件对你有帮助，欢迎为仓库点 Star。</p>
