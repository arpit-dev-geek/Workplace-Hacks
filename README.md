# Workplace Hacks

Short, practical guides for everyday problems on our Linux build machines and in our
developer tools. Each guide lives in its own folder and has a `README.md` with step-by-step
instructions.

| Guide | What it solves |
|---|---|
| [VS Code Server Relocation](vscode-server-relocation/README.md) | Your home directory (`/usr2/<user>`) is filling up because of `~/.vscode-server`. Move the server to the local workspace disk. |
| [SSH Passwordless Login](ssh-passwordless-login/README.md) | VS Code Remote-SSH asks for your password on every connect. Set up an SSH key once and stop typing it. |

## Contributing

To add a new hack:

1. Create a folder with a short, kebab-case name (for example `git-large-repo-tips`).
2. Add a `README.md` inside it. Explain the problem, give the steps, show how to check that it
   worked, and add troubleshooting tips.
3. Add a row to the table above.

Use placeholders such as `<user>` and `<host>` instead of real user names, host names or
passwords.
