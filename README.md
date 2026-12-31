<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
  <img src="assets/logo-light.svg" alt="Patsnap" height="48">
</picture>

# Patsnap Value Engineering

### R&D and value engineering

Explore new design concepts, assess feasibility and reduce product costs with TRIZ, DFMA, patent insights and engineering case studies.<br>
Includes five guided skills and the Patsnap Value Engineering Connector, with no separate connector setup needed.

<p>
  <a href="#installation"><img src="https://img.shields.io/badge/Install_in-Claude_Code-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Install in Claude Code"></a>
  <a href="#installation"><img src="https://img.shields.io/badge/Install_in-Codex-1F2328?style=for-the-badge" alt="Install in Codex"></a>
</p>

<p>
  <a href="https://open.patsnap.com/?from=github"><img src="https://img.shields.io/badge/website-open.patsnap.com-0A5BFF" alt="Website"></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/version-1.1.5-0A5BFF" alt="Version 1.1.5"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-555" alt="Apache License 2.0"></a>
  <a href="https://github.com/patsnap/engineering-plugin/tree/release-cn"><img src="https://img.shields.io/badge/docs-Chinese-555" alt="Chinese documentation"></a>
</p>

[Where it helps](#where-it-helps) · [Examples](#see-it-in-action) · [Install](#installation) · [Skills](#which-skill-should-i-use) · [FAQ](#faq) · [TRIZ & DFMA](#triz-dfma-and-value-engineering) · [Data & trust](#data--trust) · [Troubleshooting](#troubleshooting)

</div>

<br>

**Quickest way to install:** open Claude Code or Codex and paste this:

```
Install Patsnap Value Engineering from https://github.com/patsnap/engineering-plugin, then help me sign in to Patsnap.
```

You need a Patsnap account. New accounts get 10,000 free credits for 14 days, no credit card needed. For other ways to install, see [Installation](#installation).

## Where it helps

| Your task | What the plugin does |
|-|-|
| <img src="https://api.iconify.design/lucide/scale.svg?color=%230A5BFF&height=18" width="18" alt="" align="top"> **Resolve a design trade-off.** Better cooling adds noise. A stiffer part adds weight. | Uses TRIZ, a method for resolving engineering trade-offs, to generate concepts that take your constraints into account. |
| <img src="https://api.iconify.design/lucide/piggy-bank.svg?color=%230A5BFF&height=18" width="18" alt="" align="top"> **Reduce cost without losing function.** | Uses DFMA (design for manufacturing and assembly) to suggest parts, fasteners and steps to remove or combine, starting from the functions you need to keep. |
| <img src="https://api.iconify.design/lucide/wrench.svg?color=%230A5BFF&height=18" width="18" alt="" align="top"> **Look for alternatives to a tool change.** | Gives you other approaches to compare before you commit, including a more conservative one. |
| <img src="https://api.iconify.design/lucide/users.svg?color=%230A5BFF&height=18" width="18" alt="" align="top"> **Find new ideas for a cost review.** | Finds cost reduction cases for similar parts, and TRIZ cases from other industries. |

**When to use it:** before a design or cost review, before paying for a tool change, or when a fix has failed and the team needs another direction.

**In value engineering (VA/VE) work,** the plugin helps you propose concepts and find cases. Your team still does the costing and makes the decision.

## How it works

```mermaid
graph LR;
  A["Describe your task"] --> B["Your AI picks a skill"];
  B --> C["Generate solution concepts"];
  C --> D["Compare the concepts"];
  D --> E["Open one for details and suggested tests"];
  B --> F["Search cases"];
  F --> G["Compare the original and improved designs"];
  G --> H["Adapt what fits your part"];
```

## See it in action

### Generate solution concepts

> These three examples come from an earlier version. They have not been rerun with the current version or reviewed by an engineer.

Describe a problem and compare the concepts. Then open one for the details.

#### Cool a 1,000 W chip without clogging the cold plate

<p align="center"><img src="assets/example-cold-plate.png" alt="What the plugin did for a cold plate that clogs: found the conflict, applied TRIZ principle 1, found a related patent and set the first test. Top concept of 3: branch the channels" width="800"></p>

#### Two more examples

| Fix a warped housing without changing the mold | Find where to save 15% on a street light |
|-|-|
| <img src="assets/example-housing.png" alt="One of 10 concepts: cool the housing in a cradle" width="400"> | <img src="assets/example-street-light.png" alt="Top idea of 64: trim the extra fins" width="400"> |
| Hold the flange slightly bent the other way while it cools, so shrinkage pulls it flat. | Remove fins the lamp may not need. Thicken the base to spread the heat. |
| **Test first:** how far to bend it | **Test first:** LED and driver temperatures in the hottest conditions |

<details>
<summary><b>Questions, TRIZ ideas and related patents for all three</b></summary>

<br>

| | Cold plate | Warped housing | Street light |
|-|-|-|-|
| **Question** | *Our cold plate can't keep up at 1,000 W per chip. Finer channels help, but they clog. What are our options?* | *Our glass-filled nylon housing bows 0.8 mm across the gasket flange. What can we try before changing the tool?* | *We need to take 15% out of a 100 W LED street light and keep it IP66. Where would you start?* |
| **TRIZ idea** | Segmentation (principle 1) | Prior Counteraction (principle 9) | Parameter Changes (principle 35) and Local Quality (principle 3) |
| **Related patent** | US20260293042A1, a cooling block with branching flow paths. It was designed for clean coolant, so clogging needs its own test. | The top-ranked concept was a different one: swap some round glass fibers for flat ones. It cites CN122958850A, which uses both in nylon 6. The run assumed nylon 66. | EP4852635A1, a heat sink for vehicle electronics. The idea may carry over, but its sizes and temperatures do not. |
| **Also suggested** | Tapered pin fins with wider gaps, or a filter with a bypass at the inlet | Fill the mold with less shear, or flatten the flange in a heated fixture | Let the driver do the job of the photocell, or choose a smaller driver |

</details>

<sub>Real runs from December 2026, shortened. No engineer has reviewed or tested these concepts. The 15% is a target, not a confirmed saving. Another run may rank concepts differently.</sub>

### Search cost reduction cases

Name a part and what it has to do, then compare designs before and after the change. We searched for a compressor base plate that isolates vibration. The search returned 5 cases, and the closest was from a refrigerator:

| | Before | After |
|-|-|-|
| **Design** | Stamped steel tray with a separate drip tray | One molded part with the drip tray built in |
| **Material** | 1 mm mild steel | Polyurethane reinforced with woven glass fiber |
| **Weight** | About 1.3 kg | About 0.95 kg |

<sub>Real search from December 2026, shortened. This case comes from a patent. The weights describe the patented design, not a product we measured.</sub>

### How to check the results

- **Related patent:** each concept you open cites one. Read it and compare its conditions with yours.
- **What is unproven:** the details say what still needs proof and what to test first.
- **Where a case applies:** cost reduction cases describe the conditions the design was made for. Check them against your part.

## Installation

**Upgrading from the previous ID?** Disable `patsnap-rd-plugin`, remove the old `patsnap-rd-plugins` marketplace and add the marketplace again as described below. Disable any duplicate manual `patsnap-rd` connection.

The quickest way is to [paste one prompt](#patsnap-value-engineering) and let your AI install it. To do it yourself, follow the steps for your client.

### Before you start

- Create a Patsnap account at [open.patsnap.com](https://open.patsnap.com/?from=github). The tools you can use depend on your organization and member permissions.
- Results come back in English by default. Ask for another language if you need one. Quotes from original sources stay in their own language.

### <img src="https://cdn.simpleicons.org/claude" width="18" alt="" align="top"> Claude Code

**In the Claude desktop app**

1. Open **Customize → Plugins → Discover**, then click **＋ (Add marketplace) → Add from a repository**.
2. Enter `patsnap/engineering-plugin` as the URL and click **Sync**.
3. Under **Personal → patsnap-engineering-plugins**, find the plugin published by **Patsnap** and click **Install**.

**In the terminal**

```bash
claude plugin marketplace add patsnap/engineering-plugin
claude plugin install patsnap-engineering-plugin@patsnap-engineering-plugins --scope user
```

**Sign in:** open the plugin details and select **Connectors → patsnap-engineering**. If it shows **Not connected**, click **Connect** and sign in to Patsnap in your browser. In the terminal, run `/mcp` and choose `patsnap-engineering`. When it shows **Connected**, start a new session.

### <img src="https://api.iconify.design/logos/openai-icon.svg?height=18" width="18" alt="" align="top"> Codex

Works in the Codex app, the Codex CLI and Codex mode in the ChatGPT desktop app.

**In the app**

1. Open **Plugins → Add → Add a marketplace**.
2. Enter `patsnap/engineering-plugin` as the **Source**, leave **Git ref** and **Sparse paths** blank, and click **Add marketplace**.
3. Open **Patsnap Engineering Plugins**, select **Patsnap Value Engineering** and click **Install**.

**In the terminal**

```bash
codex plugin marketplace add patsnap/engineering-plugin
codex plugin add patsnap-engineering-plugin@patsnap-engineering-plugins
```

**Sign in:** follow the sign-in prompt in your browser. If it doesn't open, go to the plugin details, find **MCP servers → patsnap-engineering**, click the gear and then **Authenticate**. Then start a new chat.

### WorkBuddy AI

Add `https://github.com/patsnap/engineering-plugin.git` as a plugin marketplace, then install **patsnap-engineering-plugin**.

### <img src="https://api.iconify.design/lucide/blocks.svg?color=%231F2328&height=18" width="18" alt="" align="top"> Other AI clients

If your client can't install plugins, connect it to **Patsnap Value Engineering Connector**, the MCP server behind this plugin. The table lists 36 tools, including one reserved for the App. A separate `readme` tool provides usage instructions. A direct connection omits the five skills. The plugin already includes this server, so don't add both.

**Claude.ai and ChatGPT:** add a custom connector with this URL.

```
https://connect.patsnap.com/cfbe24/logic-mcp
```

**Cursor, VS Code, Windsurf and other MCP clients:** add this to the client's MCP configuration.

```json
{
  "mcpServers": {
    "patsnap-engineering": {
      "type": "http",
      "url": "https://connect.patsnap.com/cfbe24/logic-mcp"
    }
  }
}
```

### <img src="https://api.iconify.design/lucide/circle-check.svg?color=%231F2328&height=18" width="18" alt="" align="top"> Check it works

Start a new chat and send:

```
Confirm that patsnap-engineering-plugin is enabled and its skills are loaded, then call list_triz_search_terms to check the connection. If I need to sign in, tell me and continue afterwards.
```

### Update or remove

```bash
claude plugin update patsnap-engineering-plugin@patsnap-engineering-plugins      # restart Claude Code to apply
claude plugin uninstall patsnap-engineering-plugin@patsnap-engineering-plugins
```

## Which skill should I use?

Describe the task in your own words and your AI picks the skill. You can also name one.

| I want to… | Skill | Try this | You get |
|-|-|-|-|
| See how similar parts were made cheaper | `engineering-cost-case-search` | *Find cost reduction cases for a compressor base plate that supports the unit and isolates vibration.* | Structure, materials and processes before and after. You can filter by industry, product category or method |
| See how other industries solved a similar problem | `engineering-triz-case-search` | *Find TRIZ cases for isolating vibration in the support platform of heavy rotating equipment.* | TRIZ cases, with what may transfer and what still needs testing |
| Reduce the cost of a product or part | `engineering-cost-reduction` | *Use DeepCost to reduce fan assembly costs while preserving airflow and service life.* | Concepts for fewer parts, simpler assembly or a different process |
| Solve a technical problem without giving something else up | `engineering-triz-concept-generation` | *Compare TRIZ concepts for keeping long hair out of a robot vacuum roller shaft.* | Concepts to compare, then full details for the one you choose |
| Assess an existing proposal | `engineering-feasibility-assessment` | *Assess whether a 300 W heater can heat 1 kg of water from 20 °C to 60 °C in five minutes.* | Calculations, constraints and a feasibility verdict |

For new TRIZ concepts, first check the component model. After you confirm it, the plugin traces causes and asks you to choose the key problems. It then searches patent evidence and compares designs. Select a concept for details. To skip the analysis, explicitly ask for concepts directly.

For cost reduction, confirm the cost baseline first. Both case libraries show the search criteria.

<details>
<summary><b>36 engineering tools</b></summary>

<br>

| Purpose | Tools |
|---|---|
| TRIZ concepts | `analyze_components`, `analyze_causal_chain`, `search_solution_evidence`, `generate_concept_solutions`, `generate_solution_detail` |
| App-only image access | `read_export_image` |
| Cost baseline | `upload_file`, `map_component_costs`, `standardize_bom` |
| Design and process alternatives | `three_dimensional_cross_industry_benchmark`, `three_dimensional_extreme_subtraction`, `three_dimensional_function_search`, `three_dimensional_system_architecture_reconstruction`, `three_dimensional_material_selection`, `three_dimensional_manufacturing_process_selection`, `three_dimensional_fastening_process_selection` |
| TRIZ trimming | `triz_analyze_trimming`, `triz_retrieve_patents`, `triz_generate_solutions` |
| Cost analysis and reporting | `value_engineering`, `first_principles`, `evaluate_solutions`, `generate_report`, `generate_solution_image` |
| Engineering feasibility | `decompose_engineering_problem`, `assess_solution_feasibility`, `generate_feasibility_report`, `generate_optimized_solution` |
| Supporting evidence | `search_patent`, `search_literature`, `build_patent_boolean_query` |
| Cost reduction cases | `search_cost_cases`, `render_cost_cases` |
| TRIZ cases | `search_triz_case`, `list_triz_search_terms` |

</details>

## FAQ

**Can't my AI do this without the plugin?**<br>
It can suggest ideas, and it probably knows what TRIZ is. The plugin adds a related patent for each concept you open, suggested tests, and searchable libraries of cost reduction and TRIZ cases. See [how to check the results](#how-to-check-the-results).

**Do I need to know TRIZ?**<br>
No. Describe the problem in your own words. If a TRIZ term in the results is new to you, see [TRIZ terms](#triz-dfma-and-value-engineering).

**Can it read my CAD files or drawings?**<br>
DeepCost accepts Excel BOMs and PDF, PNG, JPEG or WebP drawings. For native CAD, provide a redacted drawing in a supported format or describe the parts and constraints.

**How much does it cost?**<br>
The plugin is free to install. Generating concepts, opening their details and searching cases use Patsnap credits. New accounts get 10,000 free credits for 14 days, no credit card needed. After that, $100 buys 10,000 credits valid for 1 year. There is no subscription. [See pricing](https://open.patsnap.com/pricing?from=github)

## TRIZ, DFMA and value engineering

| Method | The question it asks | How the plugin helps |
|-|-|-|
| **TRIZ** (theory of inventive problem solving) | How can we improve one thing without making another worse? | Generates concepts for the trade-off and finds TRIZ cases from other industries |
| **DFMA** (design for manufacturing and assembly, or DFM plus DFA) | Which parts, fasteners or steps can we remove or simplify? | Reviews the design you describe and suggests what to trim, combine or make differently |
| **Value engineering** (VA/VE or VAVE) | What does this part need to do, and can it cost less? | Gives you concepts and before-and-after cases to bring to the session. Your team still does the costing and makes the decision |

<details>
<summary><b>TRIZ terms in plain words</b></summary>

<br>

TRIZ grew out of studying large numbers of patents. The main finding is that problems in different industries often share the same conflict, and the same patterns can solve them. You don't need these terms to use the plugin, but you will see them in the results.

| Term | What it means | Example |
|-|-|-|
| **Technical contradiction** | Improving one thing makes another worse | Finer cooling channels remove more heat but clog more easily |
| **Physical contradiction** | One part needs two opposite properties | Channels should be narrow to remove heat, but wide to let particles through |
| **Separation** | Give each property its own place, time or condition | Use narrow channels only over the chip and wide ones everywhere else |
| **40 inventive principles** | A standard list of patterns for resolving contradictions | Segmentation (principle 1): split one long channel into several short ones |
| **Function analysis** | Map what each part does to the others, and find what is harmful, weak or missing | The outer fins may add weight without removing useful heat |
| **Trimming** | Remove a part and let another one take over its job | Remove the photocell and let the driver switch the lamp on and off |

**Already use TRIZ?** Name the parameter you want to improve and the one that gets worse, or an inventive principle. Your AI can search TRIZ cases with them.

</details>

## Tips for better results

- Say what the product is, what is wrong today and what you want to improve.
- List what must stay the same, such as size, sealing, strength or existing tooling.
- Give a number to aim for, such as a temperature, noise level or cost target.
- For cost reduction, include the main parts, materials, processes and yearly volume.
- Preserve the goal, operating conditions and constraints while removing confidential details.

## Data & trust

- The plugin connects to one Patsnap MCP server: `https://connect.patsnap.com/cfbe24/logic-mcp`. When your client calls a tool, it sends your problem description or search terms over HTTPS. Concept runs are processed by Patsnap Eureka RD.
- **Do not submit trade secrets, material under NDA or export-controlled information.** Describe the problem in general terms instead.
- You sign in with your Patsnap account in the browser. The plugin stores no credentials.
- The skills are Markdown instructions. The plugin has no scripts or hooks.
- For details about how Patsnap handles data, see the [Trust Center](https://trust.patsnap.com/) and [privacy policy](https://www.patsnap.com/legal/privacy-policy/).

## Limitations

- Concepts and savings estimates are starting points for engineering review, not verified results. Test them before you change a design.
- A related patent is a reference. It does not prove that the concept works for your part, or that you are free to use it. Check patent risk separately.
- Case searches return the closest matches. The number returned is not the size of the library.

## Troubleshooting

| Problem | What to do |
|-|-|
| Tools don't show up | Restart your AI client after installing, and check that the MCP server is enabled. |
| Can't connect | Check that the MCP URL matches the one under [Other AI clients](#-other-ai-clients) and that your network allows it. |
| `Network access to "github.com" is blocked by egress settings.` | The Claude desktop app can't reach GitHub to sync. Install from the terminal. |
| The plugin is missing from the desktop app after a terminal install | Restart the desktop app and start a new session, using the same system user. |
| The same tools appear twice | An older or manual connection is still active. Check where it came from, then turn off the duplicate. |
| Sign-in failed | Open the patsnap-engineering connector in your client, click **Connect** or **Authenticate** again, and finish signing in from the browser. |
| A skill is missing | Check that the plugin is enabled, update the marketplace and the plugin, then start a new chat. |
| The problem description is rejected | Check the current tool’s input requirements and preserve essential constraints when shortening the text. |
| A run stops partway through | Ask your AI to continue the same run. Starting a new one uses more credits. |
| Out of credits | Add credits at [open.patsnap.com/pricing](https://open.patsnap.com/pricing?from=github). |

## About Patsnap

[Patsnap](https://www.patsnap.com/) is the AI-native innovation intelligence company for IP and R&D teams. For patent work such as novelty or FTO searches, see the [Patsnap IP Plugin](https://github.com/patsnap/ip-plugin).

## Support

- Open an [issue](https://github.com/patsnap/engineering-plugin/issues) for bugs and requests.
- To package, test or release the plugin, see [Skill maintenance](SKILL_MAINTENANCE.md#package-and-release).
- To report a security issue, follow the [private reporting instructions](SECURITY.md).
- [Help center](https://help.patsnap.com/hc/en-us) · [Privacy policy](https://www.patsnap.com/legal/privacy-policy/) · [Terms](https://eureka.patsnap.com/terms-of-service/) · [Changelog](CHANGELOG.md)

## License

[Apache License 2.0](LICENSE)

---

<p align="center">If Patsnap Value Engineering helps your work, please star this repository.</p>
