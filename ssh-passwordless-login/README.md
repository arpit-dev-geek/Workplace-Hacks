# SSH Passwordless Login

Stop typing your password every time VS Code Remote-SSH (or plain `ssh`) connects to a build
machine.

In the commands below, replace these placeholders with your own values:

| Placeholder | Example | Meaning |
|---|---|---|
| `<user>` | `jdoe` | Your Linux user name |
| `<host>` | `hu-jdoe-hyd` | The host name you connect to |
| `<you>` | `jdoe` | Your Windows user name (the folder under `C:\Users\`) |

## Why

By default, every new Remote-SSH connection (and every reconnect) asks for your password.
With an SSH key pair, your laptop proves who you are automatically.

## Prerequisites

- **Visual Studio Code** installed on your laptop.
- The **Remote-SSH** extension: in the Extensions view, search for "Remote-SSH" and click
  **Install**.
- The OpenSSH client, which is built into Windows 10/11. To check, open PowerShell and run
  `ssh -V`.

## First connection (with password)

1. Open the Command Palette (`Ctrl+Shift+P`) and run **Remote-SSH: Connect to Host...**.
2. Enter `<user>@<host>`, then follow the prompts to log in with your password.
3. Open **Terminal → New Terminal** to get a shell on the remote machine. You can use it like
   any normal bash terminal.

## Steps (Windows PowerShell on your laptop)

**1. Create a key pair.** Do this once per laptop. When asked for a passphrase, just press
**Enter** to leave it empty:

```powershell
ssh-keygen -t ed25519
```

This creates `C:\Users\<you>\.ssh\id_ed25519` (private key: **never share it**) and
`id_ed25519.pub` (public key: the one you copy to the server).

> If you already have `id_rsa` / `id_rsa.pub`, you can reuse it. Just use that file name in the
> next step. If an older server rejects ed25519, use `ssh-keygen -t rsa -b 4096` instead.

**2. Copy the public key to the remote machine.** You will enter your password one last time:

```powershell
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh <user>@<host> "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

**3. Test it:**

```powershell
ssh <user>@<host>
```

It should log you in without asking for a password.

**4. Add a host entry for VS Code (recommended).** Open `C:\Users\<you>\.ssh\config` (or run
**Remote-SSH: Open SSH Configuration File...** in VS Code) and add:

```
Host <host>
    HostName <host>
    User <user>
    IdentityFile ~/.ssh/id_ed25519
```

Then run **Remote-SSH: Connect to Host...** and pick `<host>`. Restart VS Code if it still asks
for a password.

Your home directory is usually shared across all build machines. In that case, the key works on
every machine that mounts the same home directory. For another machine, add one more `Host`
block.

## Troubleshooting

If you are still asked for a password:

- **Check permissions on the server.** SSH silently ignores the key if these are too open:
  ```sh
  chmod go-w ~              # home dir must not be group/world writable
  chmod 700 ~/.ssh
  chmod 600 ~/.ssh/authorized_keys
  ```
- **Check that the key was added.** Run `cat ~/.ssh/authorized_keys` on the server. It should
  contain a line starting with `ssh-ed25519` (or `ssh-rsa`) that matches your `.pub` file.
- **See which key SSH tries.** Run `ssh -v <user>@<host>` and look at the `Offering public key`
  and `Authentications that can continue` lines.
- **Check the user name.** Make sure VS Code connects as the same user. The `User` line in
  `~/.ssh/config` must match the account whose `authorized_keys` you edited.
- **Ask IT if keys are disabled.** Some hosts allow only password or Kerberos login. If
  `publickey` does not appear in the `ssh -v` output, check with IT.

## Security notes

- Never copy or share your **private** key (`id_ed25519`, without `.pub`).
- If your laptop is lost or replaced, remove its line from `~/.ssh/authorized_keys` on the
  server.
- A key without a passphrase is convenient, but anyone with access to your laptop account can
  use it. If you prefer, add a passphrase and use the Windows **ssh-agent** service, so you type
  it only once per login.
