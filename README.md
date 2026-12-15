# ASMCP releases

ASMCP is a technology package for B&R Automation Studio 6. It runs an MCP server (Model Context Protocol) inside
Automation Studio, so that AI coding agents on the same PC - Claude Code, Codex, GitHub Copilot - work in the project
that is open: they write Structured Text, C and Ladder, add programs, libraries, hardware and mapp configurations, build
HMI pages, build the project and fix its errors, and test on ARsim. Guides and agent skills come with it and tell the
agents how B&R projects are made.

This repository holds the releases only: the setups are under **[Releases](../../releases)**. The source code is not
public.

## Requirements

- Windows with Automation Studio 6.7 or newer
- administrator rights for the installation
- an AI agent that speaks MCP: Claude Code, Codex or GitHub Copilot (in a terminal, in VS Code or in its app)

## Install

1. Download `AS6_TP_ASMCP_<version>.exe` from the newest release.
2. Close Automation Help.
3. Install it in Automation Studio through **Tools > Upgrades** (install from file), or double-click it. The setup is
   not signed: Windows names an unknown publisher.
4. Restart Automation Studio. Its output window then shows `MCP server for AI agents on http://127.0.0.1:8780/mcp`.

## Connect an agent

1. In Automation Studio open **Tools > ASMCP Server...**.
2. Under **Connect an agent** pick your agent and press **Add to its configuration**.
3. Under **Agent skills** tick the groups your projects need, then **Install / Update**.
4. Start a **new** agent session in the project's folder (where the .apj file is) and tell it what the machine should do.

Without a project open, **Start menu > B&R Automation > Automation Studio 6 > ASMCP Agent Skills** opens the skills
list on its own.

## Documentation

Automation Help > Solutions > ASMCP: getting started, the server dialog, agents and skills, every tool and guide, and
what changed in each version. Each release's notes here list its changes too.

## Updating

Install the newer setup the same way and restart Automation Studio: a running Automation Studio keeps the version it
started with. The agent skills in your own folders follow at that start; then start new agent sessions.

## Terms of use

ASMCP is provided "as is", without warranty of any kind, express or implied. It is not an officially supported
product: there is no support, maintenance or obligation to fix or update it. You use it entirely at your own risk. The
authors and publishers accept no responsibility or liability for any damage or loss that arises from its use, including
damage to machines, controllers, projects or data. AI agents can make wrong changes: check and test every change before
it runs on a machine. By downloading or installing ASMCP you accept these terms.
