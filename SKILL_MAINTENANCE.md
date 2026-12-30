# Skill maintenance

Use this guide to maintain the plugin's skills. Use the [README](README.md) for installation and client verification.

## Scope changes

Identify whether the change affects business behavior, tool integration, file organization, or display. For tool updates, revise tool choice, handoffs, parameter rules, interpretation, and handling of unavailable capabilities. Preserve supported scenarios, workflow steps, user confirmations, method, and deliverables. When tools cannot supply evidence, identify affected findings and coverage gaps while keeping required fields. Treat samples, summaries, and model judgment according to their actual evidence scope. Revise skill descriptions and triggers when the supported capability changes.

## Files and ownership

Skills live in `plugins/<plugin-name>/skills/<skill-name>/`. The lowercase directory name uses letters, digits, and hyphens and matches the `name` in `SKILL.md`. Name each skill for its capability and describe its responsibilities and steps. Keep runtime workflows, references, templates, and scripts self-contained. Define multipart workflows and boundaries inside the skill that performs them.

| File or directory | Responsibility |
|---|---|
| `SKILL.md` | Required name, trigger description, inputs, workflow, rules, and deliverables |
| `references/` | Detailed methods, delivery specs, and tool guidance, linked where needed |
| `assets/` | Templates, styles, and other resources used to create deliverables |
| `scripts/` | Local conversions and repeatable operations with documented dependencies and commands |
| `agents/openai.yaml` | Localized display name and optional invocation policy. The `SKILL.md` name stays the invocation ID |
| `evals/` | Business review and behavior tests used for maintenance |

- The [standard manifest](plugins/patsnap-engineering/plugin.json) uses Agent Plugins 1.0 and discovers `skills/` and `mcp.json`. Keep its version, description, and display fields in sync with the compatibility manifests. This repository distributes both standard and compatibility formats in its full plugin package.
- The [WorkBuddy / CodeBuddy](plugins/patsnap-engineering/.codebuddy-plugin/plugin.json), [Claude Code](plugins/patsnap-engineering/.claude-plugin/plugin.json), and [Codex](plugins/patsnap-engineering/.codex-plugin/plugin.json) manifests share `./skills/` and `./.mcp.json`. Use `patsnap-engineering-plugin` across manifests and marketplace entries. The standard manifest maintains both `com.doubao` and `com.openai` extensions.
- [Standard MCP](plugins/patsnap-engineering/mcp.json) uses `streamable-http`, while [compatibility MCP](plugins/patsnap-engineering/.mcp.json) uses `http`. Declare only `patsnap-engineering` in both files and in `extensions.com.doubao.mcpServers`. Match the endpoint and authentication policy across both configurations within each branch. Use established host authentication or an authorized connection supplied by the host or user for standalone scripts. Keep credentials and API key forms out of distributed files. When adding client settings, check manifest precedence and same-name merge rules. Verify any OAuth metadata against the actual service.
- Maintain the same plugin directory and description in the [WorkBuddy / CodeBuddy](.codebuddy-plugin/marketplace.json), [Claude Code](.claude-plugin/marketplace.json), and [Codex](.agents/plugins/marketplace.json) marketplaces using each client's format.

## Write descriptions

State the audience, primary capabilities, and workflows in the plugin description. Align the scope among marketplace manifests, plugin manifests, and the README. Describe full workflows only when provided by the skills.

A skill description states what the skill does and when to use it. Put methods and execution rules in the skill body or references. Keep the description aligned with the capability when adapting tools.

Use `agents/openai.yaml` for business display names in the branch language. The README presents localized names and descriptions and can include invocation IDs. Document plugin names, service URLs, or MCP constraints in a skill only where they affect the workflow.

## Language editions and deliverables

Use 智慧芽 in Chinese and Patsnap in English, including for authored report branding. The English marketplace is **Patsnap Engineering Plugins** and the plugin is **Patsnap Engineering Plugin**. The publisher is **Patsnap**. Keep plugin IDs, directory names, tool names, and protocol fields such as `APP_ID`. Use verified service URLs for each branch.

Use `main` for English and `release-cn` for Chinese. Explicit output-language requests take precedence. Localize dialogue, authored prose, headings, template labels, chart legends, accessibility strings, and the HTML `lang`. Determine search languages and jurisdictions independently. Preserve original evidence, terms, and source locations, and label translations. Keep native UI labels and accepted aliases where needed to follow actual client menus or use existing configurations. Keep the service's required locale header independent of authored output.

Keep capabilities, workflow rules, deliverable formats, sections, fields, template structure, styles, tool schemas, and version aligned across branches. Allowed edition differences are language defaults, localization, and verified service URLs. Within each branch, keep standard and compatibility settings in sync. Shared changes land in `main` and are then synchronized to `release-cn`. Check both editions with equivalent source records. Compare sections, fields, delivery files, and the branch diff before release. Keep installation and maintenance guidance aligned in both editions.

## Required tools

Before release, compare both endpoints with the table below. Check schemas, visibility and data passed between steps. Only the App may call `read_export_image`. Skip MCP `readme` when the skill is loaded. Test installation and upgrades in Codex, Claude Code, CodeBuddy, WorkBuddy and Doubao.

| Skill | Required tools |
|---|---|
| `engineering-cost-reduction-case-search` | `search_cost_cases`, `render_cost_cases` |
| `engineering-triz-case-search` | `list_triz_search_terms`, `search_triz_case` |
| `engineering-triz-concept-generation` | `analyze_components`, `analyze_causal_chain`, `search_solution_evidence`, `generate_concept_solutions`, `generate_solution_detail`, `read_export_image` |
| `engineering-cost-reduction` | `upload_file`, `map_component_costs`, `standardize_bom`, `three_dimensional_cross_industry_benchmark`, `three_dimensional_extreme_subtraction`, `three_dimensional_function_search`, `three_dimensional_system_architecture_reconstruction`, `three_dimensional_material_selection`, `three_dimensional_manufacturing_process_selection`, `three_dimensional_fastening_process_selection`, `triz_analyze_trimming`, `triz_retrieve_patents`, `triz_generate_solutions`, `value_engineering`, `first_principles`, `evaluate_solutions`, `generate_report`, `generate_solution_image` |
| `engineering-feasibility-assessment` | `decompose_engineering_problem`, `assess_solution_feasibility`, `search_patent`, `search_literature`, `build_patent_boolean_query`, `web_search`, `generate_feasibility_report`, `generate_optimized_solution` |

## Document tool use

Before changing a tool call, inspect the current MCP tool list and definitions for inputs, outputs, and limits. Keep runtime instructions inside the skill. Update the skill's references when routing changes. Base tool capabilities on current declarations, and use narrow actual calls when needed to verify a behavior.

Keep handoffs, parameter combinations that affect results, and field semantics needed later. Examples include Boolean and semantic search constraints, publication versus family counts, hits versus returned results, company versus applicant, and draft expressions versus executable queries. Let runtime definitions govern full parameter lists, defaults, pagination, enums, and response shapes.

Distinguish source tool results, user materials, and derived values. Missing values stay unknown. Track which linked sources were actually read, and assess conclusions using evidence.

Keep short tool rules in the relevant step. Put longer rules shared across steps in `references/tool-usage.md` or another focused reference. Maintain one source of truth for each rule and link to it at the point of use. The [Cost Reduction Case Library](plugins/patsnap-engineering/skills/engineering-cost-reduction-case-search/SKILL.md) keeps search rules in its workflow, while longer rules are kept in dedicated references as needed.

## Add, remove, and organize skills

Check the business scope and resources before adding a directory with `SKILL.md`. For archive imports, unpack the skill once and remove redundant nesting, caches, temporary outputs, and unrelated files.

Before removing a file, check links, text paths, script dependencies, templates, and eval inputs. Remove duplicates and obsolete snapshots when another file serves their purpose. Keep maintained methods, templates, scripts, and valid test cases with active value. After a rename or deletion, update the README structure, workflow description, verification prompts, and all references. Manifest-based discovery avoids a separate skill registry.

Document current capabilities, usage, and maintenance. Keep detailed history, individual test runs, and temporary troubleshooting in version control or task records.

## Confirmation and evaluation

Preserve user confirmation, manual selection, and professional review at their defined points. Change them only when the business requirement changes.

Evaluate invocation, confirmation, missing inputs, tool execution, and delivery separately. Properly waiting for confirmation counts as a valid stage result. Tests that reach later tool calls need usable prior confirmation or multi-turn interaction. Do not generate confirmation on the user's behalf or treat silence or time as agreement. Record limits, tool errors, and business waits independently.

## Verify changes

- **Structure and references**. Parse YAML frontmatter and JSON. Check `name`, `description`, directory names, relative links, anchors, and assets.
- **Workflow scope**. Compare scenarios, steps, confirmation points, analysis, and deliverables. Check that unavailable tools are handled with actual capability and evidence.
- **Tool use**. Compare tool names and handoffs with runtime schemas. Validate important parameter combinations and result, sample, family, and local counting rules.
- **Resources**. Run representative inputs for changed scripts, inspect generated outputs for template changes, and exercise affected review rules. To check localization, inspect all distributed text, document language, headings, labels, controls, navigation, and source references. Classify any remaining original-language strings by their purpose.
- **Client behavior**. Before release, follow the README to verify skill discovery, tool loading, and affected workflows on target clients. Record what was verified with the real service.

Use skill validation tools where available and run `git diff --check`. Match checks to the change. Update all manifest versions for a release, verify marketplace descriptions against the README and actual content, and use the repository's release process. Routine local edits do not require a version bump. Keep personal client settings and credentials out of the repository.

## Local installation

### WorkBuddy

1. Switch your local clone to `main` and run `pwd` at the repository root.
2. Open **Experts · Skills · Connectors → Skills → Plugins → Add Marketplace**.
3. Enter the repository root in **Marketplace Source** and click **Submit**.
4. In `patsnap-engineering-plugins`, install and enable `patsnap-engineering-plugin` and start a new task.

### Codex

1. Switch the local clone to `main`. Open **Plugins → Add → Add a marketplace**.
2. In **Source**, enter the absolute path to the repository root containing `.agents/plugins/marketplace.json`. Use `main` in **Git ref** to match the checkout.
3. Click **Add marketplace**, select **Patsnap Engineering Plugins**, and install **Patsnap Engineering**.
4. Follow connection prompts and start a new chat.

CLI equivalent:

```bash
cd /absolute/path/rd-plugin
git switch main
codex plugin marketplace add "$(pwd)"
codex plugin add patsnap-engineering-plugin@patsnap-engineering-plugins
```

Restart the desktop app and start a new chat after installation.

### Claude Code

For a single terminal session, load the source directory directly.

```bash
cd /absolute/path/rd-plugin
git switch main
claude --plugin-dir "$(pwd)/plugins/patsnap-engineering"
```

For subsequent sessions, add the marketplace and install the plugin.

```bash
cd /absolute/path/rd-plugin
git switch main
claude plugin marketplace add "$(pwd)"
claude plugin install patsnap-engineering-plugin@patsnap-engineering-plugins --scope user
```

Open **Claude desktop → Code** as the same system user. Start a local project session and follow the connection prompts.

## Verification and maintenance

1. Verify that `patsnap-engineering-plugin` is enabled and its installed version matches `plugin.json`. Marketplace installations should show `patsnap-engineering-plugins` as the source.
2. After upgrading, refresh the plugin and authorize `patsnap-engineering` if prompted. Start a new chat. Confirm that this plugin exposes one server at the configured endpoint and all five skills. If legacy connections remain, check their source before disabling any manual duplicates.
3. Verify the `readme` tool and the 36 engineering tool definitions and their visibility. Check concept selection, baseline confirmation and report handoff.

> Use engineering-cost-reduction-case-search to find examples for this component and function. Compare designs before and after cost reduction and keep the sources.

> Use engineering-triz-concept-generation to compare concepts and expand the one I select.

> Use engineering-cost-reduction to establish the cost baseline for a fan assembly and wait for confirmation.

> Use engineering-feasibility-assessment to assess my design and report the limiting conditions.

> Use engineering-triz-case-search to find cross-industry cases for my technical contradiction. Explain the actual search criteria, transferable mechanisms, and applicability limits.

Check actual tool parameters and source traceability. Distinguish returned count from corpus-wide results. Verify that the selected concept and its evidence are preserved. Include sources, dates, and viewed scope for supplementary web material.

For marketplace issues, verify the repository root or SSH access and branch publication. If skills are missing, verify the manifest and enabled status, refresh the marketplace, and start a new chat or restart the client. For connection failures, check the actual configured service and network access.

## Package and release

### Directory submission

- Use **Patsnap Engineering Plugin** for Claude and **Patsnap Engineering** for ChatGPT. Submit **Patsnap Value Engineering Connector** separately. Use the tags Engineering Innovation, Product Cost Reduction and Engineering Cases.
- Select `Productivity` for ChatGPT, `Productivity` and `Data & analytics` for Claude, and `R&D-Innovation` for the Open marketplace. Use `#0A3DFF` in light mode and `#0FCC7A` in dark mode for ChatGPT.
- Copy the three examples in order from the Codex manifest’s `defaultPrompt`. Check the 512×512 light and dark icons, installation screenshots and reviewer account before submission.

### Build archives

After testing the release commit on `main`, build the single-plugin archive from its matching tag at the repository root.

```bash
tag=v1.1.3-en
mkdir -p dist
git archive --format=zip -o "dist/patsnap-engineering-$tag.zip" "$tag:plugins/patsnap-engineering"
unzip -t "dist/patsnap-engineering-$tag.zip"
shasum -a 256 "dist/patsnap-engineering-$tag.zip"
```

Create the GitHub Release for `v1.1.3-en` and attach the single-plugin ZIP. WorkBuddy needs the full repository archive generated by GitHub for that tag. Coordinate with `v1.1.3-cn`, verify every README download and test a clean install before announcing the release.
