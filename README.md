# Patsnap Plugins

A plugin marketplace for R&D teams. Use the Patsnap R&D Plugin to generate concepts for engineering challenges and find cost reduction and cross-industry TRIZ cases.

## Repository structure

```text
engineering-plugin/
├── .codebuddy-plugin/marketplace.json # WorkBuddy / CodeBuddy marketplace
├── .claude-plugin/marketplace.json    # Claude Code marketplace
├── .agents/plugins/marketplace.json   # Codex marketplace
├── plugins/
│   └── patsnap-rd/
│       ├── plugin.json                  # Agent Plugins manifest
│       ├── mcp.json                     # Standard MCP configuration
│       ├── .codebuddy-plugin/plugin.json
│       ├── .claude-plugin/plugin.json
│       ├── .codex-plugin/plugin.json
│       ├── .mcp.json                    # Compatibility MCP configuration
│       └── skills/
│           ├── cost-case-apps/           # R&D Cost-Reduction Case Library
│           ├── triz-solution-engine/     # TRIZ Solution Engine
│           └── patsnap-triz-case-library/ # TRIZ Case Library
├── .gitignore
├── SKILL_MAINTENANCE.md
└── README.md
```

The plugin ID is `patsnap-rd-plugin` and the marketplace ID is `patsnap-rd-plugins` across clients. Version **1.1.0** is available in English (`release-en`) and Chinese (`main`). Install one edition per client.

## MCP connection

All three skills share one server. [mcp.json](plugins/patsnap-rd/mcp.json) uses `streamable-http` and [.mcp.json](plugins/patsnap-rd/.mcp.json) uses `http` for compatibility. The host handles authentication. Use the runtime tool schemas for parameters.

| Server | Endpoint |
|---|---|
| `patsnap-rd` | `https://connect.patsnap.com/cfbe24/logic-mcp` |

## Skills

### R&D Cost-Reduction Case Library

A skill for retrieving product-development and cost-reduction cases. Search semantically by function, component, or current design; filter by industry, product category, and cost-reduction method; and return before-and-after structures, materials, manufacturing and fastening processes, applicability boundaries, and source information. It helps R&D agents quickly identify transferable cost-reduction references backed by traceable sources. [`cost-case-apps`](plugins/patsnap-rd/skills/cost-case-apps/SKILL.md)

### TRIZ Solution Engine

Generate TRIZ or DFMA concepts for engineering improvements or cost targets. Track the job, compare candidates, and retrieve full details after selecting an idea. [`triz-solution-engine`](plugins/patsnap-rd/skills/triz-solution-engine/SKILL.md)

### TRIZ Case Library

Find cross-industry patent cases by technical contradiction, functional relationship, technical or scientific effect, or keyword. Identify transferable mechanisms and cite their sources. [`patsnap-triz-case-library`](plugins/patsnap-rd/skills/patsnap-triz-case-library/SKILL.md)

### Files and deliverables

- The Agent Plugins 1.0 manifest discovers `skills/` and `mcp.json`. The three compatibility manifests reference `./skills/` and `./.mcp.json`.
- A `SKILL.md` defines scenarios, inputs, workflow, tools, and delivery. Detailed methods may live in `references/`. `assets/` holds templates and `scripts/` holds local processors. The skill directory and frontmatter `name` are invocation identifiers. `agents/openai.yaml` supplies localized display names and prompts. Any `evals/` files support maintenance checks.

| Skill | Deliverable |
|---|---|
| `cost-case-apps` | Actual search criteria, selected cases, before-and-after comparisons, and sourced case displays |
| `triz-solution-engine` | Candidate concepts and comparisons, followed by details for the selected concept |
| `patsnap-triz-case-library` | Problem mapping, representative cases, TRIZ annotations, transferable mechanisms, and traceable sources |

## Installation

[Doubao](#doubao) · [WorkBuddy](#workbuddy-domestic-edition) · [WorkBuddy AI](#workbuddy-ai-international-edition) · [Codex](#codex-chatgpt-desktop) · [Claude Code](#claude-code)

The English edition defaults to English dialogue and deliverables and honors explicit language requests. Search language is independent of delivery language. Keep original evidence and identify translated passages.

Run terminal examples on macOS, Linux, or Git Bash and replace `/absolute/path/engineering-plugin` with the path to your clone. Clone the English edition with `git clone --branch release-en https://github.com/patsnap/engineering-plugin.git`. Client installation and authentication are verified in the target environment.

### Doubao

From a clone on `release-en`, package the plugin using the standard manifest, MCP configuration, skills, and icon.

```bash
cd /absolute/path/engineering-plugin
git switch release-en
cd plugins/patsnap-rd
zip -r ../../patsnap-rd-plugin-1.1.0-en-doubao.zip plugin.json mcp.json skills com.doubao -x '*/.DS_Store' '*/__pycache__/*' '*.pyc'
```

Upload the ZIP using Doubao's plugin import and authorize the connections as prompted.

### WorkBuddy domestic edition

1. Switch your local clone to `release-en` and run `pwd` at the repository root.
2. Open **专家·技能·连接器 → 技能 → 套件 → 添加市场** (Add Marketplace).
3. Enter the repository root in **市场源** (Marketplace Source) and click **提交** (Submit).
4. In `patsnap-rd-plugins`, install and enable `patsnap-rd-plugin` and start a new task.

For GitHub installation, use `https://github.com/patsnap/engineering-plugin.git` as the source. This uses the repo's default branch. Use a local checkout to select the English edition.

### WorkBuddy AI international edition

1. Switch your local clone to `release-en` and run `pwd` at the repository root.
2. Open **Experts · Skills · Connectors → Skills → Plugins → Add Marketplace**.
3. Enter the repository root in **Marketplace Source** and click **Submit**.
4. In `patsnap-rd-plugins`, install and enable `patsnap-rd-plugin` and start a new task.

For GitHub installation, use `https://github.com/patsnap/engineering-plugin.git` as the source. This uses the repo's default branch. Use a local checkout to select the English edition.

### Codex ChatGPT desktop

The English marketplace and plugin appear as **Patsnap Plugins** and **Patsnap R&D Plugin**.

#### Local marketplace

1. Switch the local clone to `release-en`. Open **Plugins → Add → Add a marketplace**.
2. In **Source**, enter the absolute path to the repository root containing `.agents/plugins/marketplace.json`. Use `release-en` in **Git ref** to match the checkout.
3. Click **Add marketplace**, select **Patsnap Plugins**, and install **Patsnap R&D Plugin**.
4. Follow connection prompts and start a new chat.

CLI equivalent:

```bash
cd /absolute/path/engineering-plugin
git switch release-en
codex plugin marketplace add "$(pwd)"
codex plugin add patsnap-rd-plugin@patsnap-rd-plugins
```

Restart the desktop app and start a new chat after installation.

#### GitHub marketplace

In **Plugins → Add → Add a marketplace**, set **Source** to the GitHub URL shown below and **Git ref** to `release-en`. Add the marketplace, install the plugin, finish connection prompts, and start a new chat.

```bash
branch=release-en
codex plugin marketplace add 'https://github.com/patsnap/engineering-plugin.git' --ref "$branch"
codex plugin add patsnap-rd-plugin@patsnap-rd-plugins
```

#### Codex plugin ZIP

From the repository root, export the plugin directory after the target branch contains the committed manifest and MCP configuration. `git archive` reads the committed tree.

```bash
branch=release-en
git archive --format=zip --output="../patsnap-rd-$branch.zip" "$branch:plugins/patsnap-rd"
```

The ZIP root includes both supported formats. Agent Plugins uses `plugin.json`, `mcp.json`, and `skills/` with an Agent Plugins 1.0 schema declaration. The Codex compatibility manifest in `.codex-plugin/plugin.json` references `skills/` and `.mcp.json`. Repository marketplace manifests are outside the ZIP.

In a workspace that allows plugin archives and custom MCP servers, open **Plugins → Add → Upload plugin archive**. Select `patsnap-rd-release-en.zip`, click **Add plugin**, then verify installation and connect MCP before starting a new chat.

### Claude Code

#### Local development and installation

For a single terminal session, load the source directory directly.

```bash
cd /absolute/path/engineering-plugin
git switch release-en
claude --plugin-dir "$(pwd)/plugins/patsnap-rd"
```

For subsequent sessions, add the marketplace and install the plugin.

```bash
cd /absolute/path/engineering-plugin
git switch release-en
claude plugin marketplace add "$(pwd)"
claude plugin install patsnap-rd-plugin@patsnap-rd-plugins --scope user
```

Open **Claude desktop → Code** as the same system user. Start a local project session and follow the connection prompts.

#### GitHub marketplace

The repository sync in Claude desktop requires outbound access to `github.com` from the sync environment. The desktop UI uses the default branch. To install the English branch explicitly, use the CLI or the plugin ZIP.

1. In **Claude desktop → Code**, open **+ → Add plugins → Directory → Plugins**.
2. Use **Add marketplace → Add from a repository**.
3. In **Search GitHub or paste a repository URL**, select `https://github.com/patsnap/engineering-plugin.git` and click **Sync**.
4. Select `patsnap-rd-plugin` from `patsnap-rd-plugins`, install, connect MCP, and start a new Code session.

An error reading `Network access to "github.com" is blocked by egress settings.` indicates that the sync environment blocked the request. A local CLI with GitHub access or an allowed plugin ZIP can install separately.

To install over HTTPS from the English branch:

```bash
branch=release-en
claude plugin marketplace add "https://github.com/patsnap/engineering-plugin.git#$branch"
claude plugin install patsnap-rd-plugin@patsnap-rd-plugins --scope user
```

#### Plugin ZIP

Use the archive command in [Codex plugin ZIP](#codex-plugin-zip) to export the committed plugin directory. For account installation, use **Claude desktop → Customize → Plugins → Add → Upload plugin**. In Cowork, open **Cowork → Customize**. Upload `patsnap-rd-release-en.zip`, enable it, then open a new Code session under the same account and verify MCP connections. Code sync requires v2.1.273 or later, sign-in, and organization permission. Verify plugin loading in the target session.

For a single terminal session, transfer the ZIP to the install machine and load it directly.

```bash
branch=release-en
claude --plugin-dir "/absolute/path/packages/patsnap-rd-$branch.zip"
```

## Verification and maintenance

1. Verify that `patsnap-rd-plugin` is enabled and its installed version matches `plugin.json`. Marketplace installations should show `patsnap-rd-plugins` as the source.
2. After upgrading, refresh the plugin and authorize `patsnap-rd` if prompted. Start a new chat. Confirm that this plugin exposes one server at the endpoint above and all three skills. If legacy connections remain, check their source before disabling any manual duplicates.
3. Verify that all 10 tools listed in [Skill maintenance](SKILL_MAINTENANCE.md#required-tools) come from this server. Test both innovation and cost reduction, including streaming and retrieval of the selected idea.

> Use cost-case-apps to find examples for this component and function. Compare designs before and after cost reduction and keep the sources.

> Use triz-solution-engine to generate concepts for my engineering problem. When I select a concept, retrieve its details using the original job and idea IDs.

> Use patsnap-triz-case-library to find cross-industry cases for my technical contradiction. Explain the actual search criteria, transferable mechanisms, and applicability limits.

Check actual tool parameters and source traceability. Distinguish returned count from corpus-wide results. Verify solution branches and IDs. Include sources, dates, and viewed scope for supplementary web material.

For marketplace issues, verify the repository root or access to the GitHub repository and branch. If skills are missing, verify the manifest and enabled status, refresh the marketplace, and start a new chat or restart the client. For connection failures, check the actual configured service and network access.

Keep compatibility manifests and MCP config pairs synchronized. Update skill reference files when their workflows or outputs change. Register any new plugin in all three marketplaces. Shared changes land in `main` before synchronization to `release-en`. Update all four manifest versions together and keep each edition's docs and delivery contracts consistent. [Skill maintenance](SKILL_MAINTENANCE.md)

## Release tags

For each GitHub release, push an annotated tag to `patsnap/engineering-plugin` using the version from all four plugin manifests. Use `v1.1.0-en` for English (`release-en`) and `v1.1.0-cn` for Chinese (`main`) for version 1.1.0. Summarize the changes in the annotation. Keep [published tags](https://github.com/patsnap/engineering-plugin/tags) immutable.

## Package a tagged release

For formal distribution, tag the release commit after the version, release notes, and docs are ready. Export that fixed tree and include its checksum.

```bash
release_tag=v1.1.0-en
mkdir -p outputs/releases
git archive --format=zip --output="outputs/releases/patsnap-rd-$release_tag.zip" "$release_tag:plugins/patsnap-rd"
(cd outputs/releases && shasum -a 256 "patsnap-rd-$release_tag.zip" > "patsnap-rd-$release_tag.zip.sha256")
unzip -t "outputs/releases/patsnap-rd-$release_tag.zip"
```

The ZIP contains the standard manifest, three compatibility manifests, two MCP configurations, and three skills at the expected plugin paths. Distribute the ZIP with its SHA-256 file.

## References

- [WorkBuddy plugins](https://www.workbuddy.cn/docs/workbuddy/Plugins)
- [WorkBuddy AI quickstart](https://www.workbuddy.ai/docs/workbuddy/Quickstart)
- [Codex plugin structure and marketplaces](https://developers.openai.com/plugins/build/plugins)
- [Codex plugin interface](https://learn.chatgpt.com/docs/plugins)
- [Codex and ChatGPT plugin permissions](https://learn.chatgpt.com/docs/enterprise/apps-and-connectors)
- [Codex developer commands](https://learn.chatgpt.com/docs/developer-commands)
- [Claude desktop plugin installation](https://code.claude.com/docs/en/desktop#install-plugins)
- [Claude plugin upload and account sync](https://support.claude.com/en/articles/13837440-use-plugins-in-claude)
- [Claude Code plugins and private marketplaces](https://code.claude.com/docs/en/plugins/install)
- [Claude Code hosted marketplaces](https://code.claude.com/docs/en/plugins/host-marketplace)
- [Claude Code CLI reference](https://code.claude.com/docs/en/plugins/cli-reference)
- [Git archive](https://git-scm.com/docs/git-archive)
