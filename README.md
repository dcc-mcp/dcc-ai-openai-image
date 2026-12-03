# dcc-ai-openai-image

<p align="center">
  <img src="docs/assets/dcc-ai-openai-image.svg" alt="DCC-MCP · OPENAI-IMAGE" width="600">
</p>

## Agent workflow

AI agents should use installed package skills through the shared gateway. IDE
users may continue to use the MCP endpoint.

### Install or update the CLI

`dccmcp` is the preferred control path for shell-capable agents. Some older Core
installations provide only `dcc-mcp-cli`; if `dccmcp` is missing, ask the user
before installing the standalone CLI from its official repository:

On Linux/macOS, download and inspect the installer:

```bash
curl -fL https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-cli/main/scripts/install-cli.sh -o install-cli.sh
cat install-cli.sh
```

After completing the inspection and obtaining the user's permission to install:

```bash
sh ./install-cli.sh
```

On Windows PowerShell, download and inspect the installer:

```powershell
Invoke-WebRequest https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-cli/main/scripts/install-cli.ps1 -OutFile .\install-cli.ps1
Get-Content -Raw .\install-cli.ps1
```

After completing the inspection and obtaining the user's permission to install,
run the reviewed local installer under the current execution policy:

```powershell
& .\install-cli.ps1
```

Verify the resolved `dccmcp` executable and `dccmcp --version` in a new terminal.
The standalone installer also supplies `dcc-mcp-cli` for compatibility; some
distribution methods install only `dccmcp`.

Keep an official build current through the release manifest:

```bash
dccmcp update check
```

Check, download, and stage an available update in one step:

```bash
dccmcp update
```

`update` downloads and stages the latest CLI for the executable running it. In CLI v0.23.3, a later
eligible command may apply the staged update at startup; `--version`, `--help`,
`update inspect`, `update discover`, and `doctor` do not apply it. `--no-update-maintenance` also
skips automatic application. This does not update a running `dcc-mcp-server`;
update that server in its own environment.

Use `--require-gateway` for task calls so Gateway audit/stats records them.
This fails closed instead of falling back to direct MCP. Choose one stable
`<task-id>` and pass it to every tool call with `--agent-session-id`. This sets
`_meta.agent_context.session_id`; reuse the same ID in `stats --session-id`
after the task.

```bash
dccmcp dcc-types
dccmcp list
dccmcp search --query "<task>" --dcc-type <host>
dccmcp describe <tool-slug>
dccmcp call <tool-slug> --require-gateway --agent-session-id "<task-id>" --json '{"key":"value"}'
```

If the package skill is not active, call
`dccmcp load-skill <skill-name> --dcc-type <host>`. After the task,
query `dccmcp stats --range "<task-window>" --session-id "<task-id>"` and pass only
bounded evidence to the `review_skill_improvement` prompt from
`dcc-mcp-skills-creator`.
Choose a supported `--range` covering the full task start-to-review window;
see `dccmcp stats --help`.


OpenAI image generation and editing for DCC texture workflows. The skill stays
DCC-neutral: it writes an image and returns an `AssetDescriptor`; Maya,
Blender, Houdini, 3ds Max, Unreal, or another adapter owns UVs, baking, material
creation, and scene import.

![Generated texture source handed off for DCC material binding](docs/images/dcc-ai-openai-image-showcase.webp)

## Workflow

```mermaid
flowchart LR
    P[Prompt or reference] --> G[GPT Image]
    G --> A[AssetDescriptor]
    A --> U[DCC UV and bake]
    U --> M[Material binding]
```

## Install

The Python environment running the skill needs `dcc-mcp-core>=0.22.2`. For local
development, `python -m pip install -e .` installs the project metadata and
dependencies; it does not register the skill on the DCC-MCP skill path.

From the root of this repository on the host running the skill, add the `skill`
directory to `DCC_MCP_SKILL_PATHS` before starting the DCC-MCP process. Core
discovers `openai-image-textures/SKILL.md` in this directory. The examples
preserve any existing search paths.

On Linux or macOS:

```bash
export DCC_MCP_SKILL_PATHS="${DCC_MCP_SKILL_PATHS:+${DCC_MCP_SKILL_PATHS}:}$(pwd -P)/skill"
```

In Windows PowerShell:

```powershell
$skillRoot = (Resolve-Path ./skill).Path
if ($env:DCC_MCP_SKILL_PATHS) {
    $env:DCC_MCP_SKILL_PATHS += ";$skillRoot"
} else {
    $env:DCC_MCP_SKILL_PATHS = $skillRoot
}
```

In Windows Command Prompt:

```cmd
if defined DCC_MCP_SKILL_PATHS (set "DCC_MCP_SKILL_PATHS=%DCC_MCP_SKILL_PATHS%;%CD%\skill") else (set "DCC_MCP_SKILL_PATHS=%CD%\skill")
```

Set `OPENAI_API_KEY` in the environment of the process running the skill.
For example, before starting that process:

```bash
export OPENAI_API_KEY="your-key"
```

In Windows PowerShell:

```powershell
$env:OPENAI_API_KEY = "your-key"
```

In Windows Command Prompt:

```cmd
set "OPENAI_API_KEY=your-key"
```

Load `skill/openai-image-textures`, then call:

- `openai-image-textures__generate_texture_source`
- `openai-image-textures__edit_texture_source`

Both tools write to the supplied `output_path` and can overwrite an existing
file. Choose a separate output path when editing to preserve the input image.

Generated images are creative source material. Derive normal, roughness,
metalness, height, and other physically meaningful maps through DCC baking or
a deterministic texture pipeline.

## PyPI status: not published

This repository is an **agent skill pack**, not a distributable Python package.
It contains no importable module under `src/` — the deliverable is the set of
markdown skill definitions under `skill/`, which agents load from the repository
or the skill marketplace rather than via `pip install`.

It is therefore intentionally **not published to PyPI**, and no release
workflow exists for that purpose. Tracked in [PIP-3630][pip3630].

[pip3630]: https://monica.woa.com/issues/01a0d880-e0c8-7ee2-8f7c-ccc783e279dc
