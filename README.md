# Deps MCP Server

> A read-only Python **Model Context Protocol (MCP)** server for inspecting project dependencies and looking up CVE advisories across **npm, Maven, and Python** projects.

[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/downloads/)
[![MCP Protocol](https://img.shields.io/badge/protocol-MCP-green.svg)](https://modelcontextprotocol.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## Overview

**Deps MCP Server** detects package manifests in a repository, runs ecosystem dependency/audit inspections, and queries the GitHub Security Advisory API so AI assistants can surface vulnerable packages directly in chat.

- **Multi-ecosystem detection:** Finds `package.json`, `pom.xml`, `pyproject.toml`, and `requirements.txt`.
- **Advisory lookup:** Queries the GitHub Advisory API across `npm`, `maven`, `pip`, and `nuget`.
- **Strictly read-only:** Never modifies lockfiles, upgrades versions, or installs packages.

---

## How It Works

```mermaid
flowchart TB
  subgraph L1["Layer 1 — AI Client"]
    IDE["Cursor, Claude, Windsurf, VS Code"]
  end

  subgraph L2["Layer 2 — MCP Server"]
    SRV["deps-mcp (FastMCP)"]
  end

  subgraph L3["Layer 3 — Project Manifests"]
    NPM["package.json"]
    MVN["pom.xml"]
    PY["pyproject.toml / requirements.txt"]
  end

  subgraph L4["Layer 4 — Advisories"]
    GH["GitHub Advisory API"]
  end

  IDE -->|"deps_detect"| SRV
  IDE -->|"deps_npm_audit"| SRV
  IDE -->|"deps_maven_tree"| SRV
  SRV --> NPM
  SRV --> MVN
  SRV --> PY
  IDE -->|"deps_github_advisory"| SRV
  SRV --> GH
```

---

## Project Layout

```text
deps-mcp/
├── src/deps_mcp/
│   ├── __init__.py      # Package version
│   ├── __main__.py      # `python -m deps_mcp` entry point
│   ├── server.py        # FastMCP server and 5 deps_* tools
│   └── deps_client.py   # Manifest detection, npm/Maven/Python runners, GHSA client
├── .env.example
└── pyproject.toml
```

---

## Installation & Configuration

Requires **Python 3.10+** and [uv](https://docs.astral.sh/uv/). `npm` / `mvn` are used when scanning npm or Maven projects.

```bash
git clone https://github.com/Pawangunjkar/deps-mcp.git
cd deps-mcp
uv sync
uv run deps-mcp
```

### Cursor / Claude Desktop / Windsurf / Cline

```json
{
  "mcpServers": {
    "deps": {
      "command": "uv",
      "args": ["run", "--directory", "/absolute/path/to/deps-mcp", "deps-mcp"],
      "env": {
        "DEPS_ROOT": "/path/to/your/project",
        "GITHUB_TOKEN": ""
      }
    }
  }
}
```

### Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `DEPS_ROOT` | current directory | Default project root when a tool call omits `path`. |
| `GITHUB_TOKEN` | unset | Optional GitHub token for higher GitHub Advisory API rate limits. |

---

## Tools (5)

| Tool | Description |
|---|---|
| `deps_detect` | Detect `package.json`, `pom.xml`, and Python manifests in a project directory. |
| `deps_npm_audit` | Run `npm audit --json` and return up to 40 vulnerable packages. |
| `deps_maven_tree` | Run `mvn dependency:tree` to inspect resolved Maven coordinates. |
| `deps_python_packages` | Parse `requirements.txt` or `pyproject.toml` dependency declarations. |
| `deps_github_advisory` | Look up GHSA/CVE records for a package (`npm`, `maven`, `pip`, or `nuget`). |

---

## Author & License

**Pawan Gunjkar** — pawangunjkar@gmail.com · [GitHub](https://github.com/Pawangunjkar)

MIT License — see [LICENSE](LICENSE).
