# Troubleshooting

This section covers the most common issues encountered when installing and running Claude Code for the first time.

## "command not found: claude"

```shell
# You'll see this error:
zsh: command not found: claude

# Fix for zsh:
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc

# Fix for bash:
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc
```

This is the most common post-installation issue. Claude Code installs to `~/.local/bin/claude`, but this directory is often not in your shell's PATH by default.

**Symptoms:**

- Running `claude` returns `zsh: command not found: claude` or `bash: command not found: claude`
- The installer showed "Installation complete!" but `claude` doesn't work
- The installer displayed a "Setup notes" warning about PATH

**Solution:** Run the PATH export command shown in the code panel for your shell, then try `claude` again.

## "Login incorrect" or authentication failures

```shell
# WRONG - do not type login commands:
login into claude code    # ✗
login: help               # ✗
login: run claude         # ✗
login: your@email.com     # ✗

# CORRECT - just run claude and follow the prompts:
claude                    # ✓
```

Claude Code does not accept login credentials typed directly into the terminal prompt. The `login:` prompt you see is your system's login shell, not Claude Code.

**Symptoms:**

- Seeing "Login incorrect" messages
- Being prompted for `login:` repeatedly
- Login timing out after 300 seconds

**Solution:** Make sure Claude Code is installed and in your PATH first (see above), then simply run `claude`. It will launch an interactive authentication flow.

## "Login timed out after 300 seconds"

```shell
# Make sure you're running claude, not trying to log in at a system prompt
claude
```

This happens when the system login prompt times out — it means you were not actually running Claude Code. Ensure `claude` is in your PATH and run it directly.

## Installation succeeds but nothing happens

```shell
# Check if claude is installed
ls -la ~/.local/bin/claude

# Check your PATH
echo $PATH | tr ':' '\n' | grep local

# Manually run claude from its install location
~/.local/bin/claude
```

If the installer completed successfully but `claude` does nothing or isn't found, verify the binary exists and try running it with the full path.

## "cd: no such file or directory"

```shell
# Make sure you navigate to a real project directory
cd ~/my-actual-project
claude
```

This error isn't from Claude Code — it's from your shell. Make sure the directory you're navigating to actually exists before running `claude`.

## Getting help

```shell
# Built-in help
claude --help

# Run diagnostics
claude doctor

# Check version
claude --version
```

If you're still stuck, use `claude doctor` to run diagnostics, or visit the [Claude Code GitHub repository](https://github.com/anthropics/claude-code) to file an issue.
