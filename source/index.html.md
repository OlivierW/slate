---
title: Claude Code - Getting Started Guide

language_tabs:
  - shell

toc_footers:
  - <a href='https://console.anthropic.com/'>Anthropic Console</a>
  - <a href='https://docs.anthropic.com/'>Anthropic Documentation</a>
  - <a href='https://github.com/anthropics/claude-code'>Claude Code on GitHub</a>

includes:
  - troubleshooting

search: true
---

# Introduction

Claude Code is Anthropic's official command-line interface (CLI) tool for Claude. It lets you interact with Claude directly from your terminal to help with software engineering tasks like writing code, debugging, searching codebases, and managing files.

This guide walks you through installing Claude Code, setting it up, and running it for the first time.

# System Requirements

Before installing Claude Code, make sure your system meets these requirements:

- **Operating System**: macOS, Linux, or Windows (via WSL)
- **Shell**: zsh or bash
- **Node.js**: Not required (Claude Code ships as a standalone binary)
- **Anthropic Account**: You'll need an account at [console.anthropic.com](https://console.anthropic.com/)

# Installation

## Install via curl (Recommended)

```shell
curl -fsSL https://claude.ai/install.sh | bash
```

Run the install command above in your terminal. The installer will download Claude Code and place it in `~/.local/bin/claude`.

You should see output like this:

```
Setting up Claude Code...

✔ Claude Code successfully installed!

  Version: 2.1.37
  Location: ~/.local/bin/claude

Next: Run claude --help to get started
```

## Add Claude Code to your PATH

<aside class="warning">
This is the most common issue after installation. If you see <code>zsh: command not found: claude</code> after installing, you need to add <code>~/.local/bin</code> to your PATH.
</aside>

```shell
# For zsh (default on macOS):
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc
```

```shell
# For bash:
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc
```

After installation, the installer may display a **Setup notes** warning telling you that `~/.local/bin` is not in your PATH. You must run the appropriate command above for your shell before `claude` will work.

## Verify the installation

```shell
claude --help
```

After updating your PATH, verify the installation by running `claude --help`. This should display the available commands and options.

# Authentication

## Log in with your Anthropic account

```shell
claude
```

When you run `claude` for the first time, it will guide you through an interactive authentication flow. Follow the prompts in your terminal to log in.

<aside class="notice">
You do <strong>not</strong> log in by typing credentials directly into the terminal. Claude Code uses a browser-based OAuth flow — it will open a URL for you to authenticate through the Anthropic console.
</aside>

Do **not** try commands like these — they will not work:

- `login into claude code`
- `login: help`
- `login: <your-email>`

Simply run `claude` and follow the interactive prompts.

## API Key Authentication

```shell
export ANTHROPIC_API_KEY="sk-ant-..."
claude
```

Alternatively, you can authenticate using an API key from the [Anthropic Console](https://console.anthropic.com/). Set the `ANTHROPIC_API_KEY` environment variable before launching Claude Code.

To persist this across sessions, add it to your shell profile:

```shell
echo 'export ANTHROPIC_API_KEY="sk-ant-YOUR_KEY_HERE"' >> ~/.zshrc
source ~/.zshrc
```

<aside class="warning">
Never commit your API key to version control. Keep it in your shell profile or use a secrets manager.
</aside>

# Basic Usage

## Start an interactive session

```shell
claude
```

Launch Claude Code without arguments to start an interactive chat session. You can ask Claude to help with coding tasks, explain code, search files, and more.

## Run a single command

```shell
claude "explain this project"
```

Pass a prompt as an argument to get a one-shot response without entering interactive mode.

## Run in a project directory

```shell
cd /path/to/your/project
claude
```

For best results, navigate to your project directory before launching Claude Code. This gives Claude access to your project files and context.

## Common commands

```shell
# Get help
claude --help

# Check version
claude --version

# Run diagnostics
claude doctor
```

Use `claude --help` to see all available options. The `claude doctor` command can help diagnose configuration issues.

# Features

## Code Editing

```shell
claude "add input validation to the signup form"
```

Claude Code can read, create, and edit files in your project. It will show you proposed changes and ask for confirmation before writing to disk.

## Search and Exploration

```shell
claude "where is the database connection configured?"
```

Ask Claude to search your codebase for specific patterns, functions, or configurations. It uses tools like grep and glob to find relevant files.

## Git Operations

```shell
claude "commit my changes with a descriptive message"
```

Claude Code can stage files, create commits, and interact with git on your behalf (with your approval).

## Multi-file Changes

```shell
claude "refactor the auth module to use JWT tokens"
```

Claude can make coordinated changes across multiple files, keeping your codebase consistent.
