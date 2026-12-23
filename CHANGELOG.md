# 更新记录

## 1.1.2（未发布）

- 新增 DeepCost 工程降本，支持产品成本分析、BOM 分级、降本方案生成与评估。
- 新增工程可行性分析，支持方案评估、报告生成与优化建议。
- TRIZ 创新方案生成由 `triz-solution-engine` 升级为 `triz-solution-apps`，支持组件模型确认、因果链分析和方案证据检索。
- 插件由 3 个技能扩展至 5 个，MCP 工具由 10 个增加至 36 个，其中 1 个仅供 App 使用。

升级后，如曾在提示词中指定旧技能名，请改用 `triz-solution-apps`。若 `patsnap-rd` 显示未连接，请登录智慧芽并授权，然后新建会话。

## [1.1.1](https://github.com/patsnap/engineering-plugin/releases/tag/v1.1.1-cn)

- 新增四个演示案例，采用 [Apache-2.0 许可证](LICENSE)。
- 更新市场介绍、插件图标和 Codex 示例提示，补充 MCP 手动连接说明。
- 明确三个技能的适用范围和方案生成的 1,000 字符上限。安装标识和业务流程保持不变。

## 1.1.0

三个技能统一使用一个研发 MCP 服务，共提供十个工具。
