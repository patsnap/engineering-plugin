# Changelog

## 1.1.5 (unreleased)

- Shortened the Cost Reduction Case Library skill ID to `engineering-cost-case-search`. Update direct references in scripts and saved prompts after upgrading. MCP tool names are unchanged.
- Standardized YAML quoting and removed image references from skill metadata. Plugin and connector icons remain available.

## 1.1.4 (unreleased)

- Renamed the plugin to Patsnap Value Engineering Plugin. The plugin ID and connection URL remain unchanged.
- Feasibility assessments now search only patents and academic literature. Web search has been removed from the workflow.
- Added OAuth dynamic client registration settings for OpenAI. Follow the sign-in and authorization prompts when you first connect.

## 1.1.3 (unreleased)

- Renamed the MCP connector to Patsnap Value Engineering Connector. Existing connection settings still work.

## 1.1.2 (unreleased)

- Added DeepCost to analyze product costs, classify bill of materials (BOM) items by cost, and generate and evaluate cost reduction proposals.
- Added engineering feasibility assessments, reports, and recommendations for improving a design.
- Replaced `triz-solution-engine` with `triz-solution-apps` for TRIZ concept generation. You can now confirm the component model, analyze causal chains, and search for supporting evidence.
- Expanded the plugin from 3 to 5 skills and the MCP service from 10 to 36 tools. One tool is available only to the app.

After upgrading, replace `triz-solution-engine` with `triz-solution-apps` in any prompts that use the old name. If `patsnap-rd` shows **Not connected**, sign in to Patsnap, authorize the connection, and start a new session.

## [1.1.1](https://github.com/patsnap/engineering-plugin/releases/tag/v1.1.1-en)

- Added four example workflows and adopted the [Apache-2.0 license](LICENSE).
- Updated marketplace descriptions, plugin icons, Codex prompts and manual MCP setup instructions.
- Clarified skill selection and the 500-character limit for concept requests. Installation IDs and workflows are unchanged.

## 1.1.0

Consolidated the three skills on one R&D MCP server with ten tools.
