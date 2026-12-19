# OmniRoute Agent Kit

Portable agent instructions for using OmniRoute as an OpenAI-compatible gateway from GitHub Copilot and Codex.

## Install

Clone this repository, then copy the skill into a workspace:

```bash
git clone https://github.com/Pericolospalotes88/omniroute-agent-kit.git
mkdir -p /path/to/your-project/.github/skills
cp -R omniroute-agent-kit/.github/skills/omniroute \
  /path/to/your-project/.github/skills/
```

The skill directory can also be installed globally when the target agent supports workspace-independent agent skills.

## Prerequisites

- OmniRoute running at `http://localhost:20128`
- An OmniRoute API key
- A provider connected in the OmniRoute dashboard

Set the key only in the current shell:

```bash
export OMNIROUTE_API_KEY='replace-with-your-key'
```
