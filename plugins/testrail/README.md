# TestRail plugin for Claude

The [TestRail](https://www.testrail.com/) plugin from Sembi, the company behind TestRail. It gives Claude test-driven workflows that use your existing TestRail test cases as the specification for the code you write, and it connects Claude to your TestRail instance through the TestRail MCP server.

It installs in [Claude Code](https://claude.com/product/claude-code) and in the Claude apps (web chat, the Chat tab in Claude Desktop, and Claude Cowork).

## What it does

| Skill                            | What it does                                                                  |
| -------------------------------- | ----------------------------------------------------------------------------- |
| `/testrail:spec-implementer`     | Implements a feature whose acceptance criteria already exist as test cases    |
| `/testrail:regression-preventer` | Guards a change against breaking behavior that existing test cases protect    |
| `/testrail:change-evaluator`     | Predicts which test cases a code change will pass or fail, before a run       |
| `/testrail:import`               | Imports test cases from a file into a TestRail project, after you review them |

`spec-implementer` reads the live test cases and writes code that satisfies each one. `regression-preventer` works out what a change can reach, reads the cases that guard it, and shows you a guard rail brief to confirm before it writes or repairs code. `change-evaluator` reads the relevant cases and a diff, and reports pass, fail or uncertain for each case.

`import` reads a spreadsheet, CSV, Markdown, XML, plaintext or test-code file, shows you the test cases it found, and creates nothing in TestRail until you confirm. It runs only when you call it by name.

The plugin also includes the `testrail:change-evaluator-isolated` subagent, which runs the change evaluation in its own context with TestRail tools that only read. It works in Claude Code and Claude Cowork, and not in chat.

## Installation

In Claude Code, version 2.1.275 or later, run:

```
/plugin install testrail --marketplace sembi-oss/sembi-iq-plugins
```

In the Claude apps, open **Customize**, go to **Plugins**, and install **TestRail** from the directory.

## Connecting to TestRail

The plugin connects to Sembi's hosted TestRail MCP server at `https://testrail.sembi.com/mcp`. When you connect, you sign in to your own TestRail Cloud instance with OAuth, and Claude then acts with your TestRail user's permissions. No API key is stored in the plugin.

If you already have the TestRail MCP server connected, the plugin uses that connection. Setup help is at [testrail.sembi.com](https://testrail.sembi.com/).

## What it can change

The three development skills and the subagent only read from TestRail. The `import` skill creates test cases and sections in the project you choose, after you confirm.

The TestRail MCP server this plugin connects to offers more than the skills use. With it, Claude can create and update TestRail data, including test cases, sections, suites, runs, plans, results and milestones. It can close or archive runs and plans, which cannot be undone, and change a run's case selection, which removes the left-out tests and their results. It can add and edit users and groups. It has no tools that delete projects, cases or other records. All of this is limited to what your TestRail user is allowed to do. To prevent changes, connect with a read-only TestRail user or use the server's read-only mode, described at [testrail.sembi.com](https://testrail.sembi.com/).

## What it runs and sends

- **TestRail data** goes between Claude and the TestRail MCP server at `testrail.sembi.com`, which talks to your TestRail instance. The plugin sends data nowhere else.
- **Your code stays local.** The development skills read your working tree with `git status`, `git diff` and `git ls-files`. To evaluate a pull request, `change-evaluator` runs `gh pr view` and `gh pr diff` with the GitHub CLI you already have signed in.
- **Excel and CSV imports run three bundled Python scripts** on your machine: `check.py`, `parse_workbook.py` and `build_cases.py`, under `skills/import/scripts/`. They use only the Python standard library, make no network calls, and write their working files to a `testrail-import` folder in your system's temporary directory.
- **Legacy `.xls` files need the `xlrd` package.** The skill installs it from PyPI with `pip install --user xlrd`, only when an `.xls` source appears.
- **If no Python is found**, the skill offers to install it with your system's package manager, and does so only with your permission.

## Requirements

- A TestRail Cloud instance and a TestRail user account on it.
- Python 3.8 or later on the `PATH`, for Excel and CSV imports only. Markdown, XML, plaintext and test-code sources are read directly, and the three development skills need no Python.

## Support and Disclaimer

These plugins and skills are optional resources provided for convenience and are not part of the licensed TestRail, Testmo or Xray products. The plugins and skills themselves are not covered by the support obligations, service-level commitments, warranties or indemnification applicable to those products and are provided “as is” without warranties of any kind. Use of TestRail, Testmo, Xray and any Sembi-hosted services, including the applicable MCP service, remains subject to the agreement governing the applicable product or service.

AI-enabled functionality may produce inaccurate, incomplete, non-deterministic or unexpected results. Plugins and skills may enable an AI agent, where authorized by the user and the applicable agent or MCP configuration, to perform actions or make changes in the user’s environment. Users are responsible for configuring appropriate access permissions and for reviewing and validating outputs and actions before relying on or deploying them.

Use of a third-party AI model, agent, platform or service is subject to the applicable third party’s terms and privacy practices. Sembi does not control or assume responsibility for third-party AI services.

Claude is a trademark of Anthropic, PBC. These plugins and skills are provided by Sembi and are not affiliated with, sponsored by, or endorsed by Anthropic.

Report a security issue to [compliance@sembi.com](mailto:compliance@sembi.com), not through a public issue.

## License / Trademark / Copyright

Copyright © 2026 Sembi, Inc. Licensed under the [Apache License 2.0](./LICENSE). All product names, trademarks and logos of Sembi and its affiliates remain the property of their respective owners. The Apache License 2.0 does not grant permission to use Sembi trademarks, service marks or logos except as necessary to identify the applicable software or its compatibility with Sembi products.
