# VS Code Server Relocation

Move the VS Code Remote-SSH server out of your home directory to free up space.

In the commands below, replace these placeholders with your own values:

| Placeholder | Example | Meaning |
|---|---|---|
| `<user>` | `jdoe` | Your Linux user name |
| `<host>` | `hu-jdoe-hyd` | The host name you connect to (as shown in VS Code / `~/.ssh/config`) |
| `<workspace>` | `/local/mnt/workspace/<user>` | A directory on the machine's large local disk |

## Why

When you connect with Remote-SSH, VS Code installs its server in `~/.vscode-server` on the
remote machine. This holds the server binaries (one copy for each VS Code version you have used)
and all remote extensions. It easily grows past 1 GB.

On our machines the home directory (`/usr2/<user>`) is a shared NFS volume that is nearly full.
The local workspace disk (`/local/mnt/workspace`) has much more space. Moving the server there
frees up your home directory.

To see how much space it uses now:

```sh
du -sh ~/.vscode-server
df -h ~ /local/mnt/workspace
```

## Steps

**1. Copy your remote extensions (optional).** This saves you from reinstalling them. Run it in a
terminal on the remote machine:

```sh
mkdir -p <workspace>/.vscode-server
cp -a ~/.vscode-server/extensions <workspace>/.vscode-server/
```

**2. Add the install-path setting on your local PC.**

In VS Code on your laptop, open the Command Palette (`Ctrl+Shift+P`) and run
**Preferences: Open User Settings (JSON)**. Then add:

```jsonc
"remote.SSH.serverInstallPath": {
    "<host>": "<workspace>"
}
```

Getting this right matters:

- **Local user settings only.** Put the setting in your *local* User settings
  (`%APPDATA%\Code\User\settings.json` on Windows). Do **not** put it in Remote settings,
  Workspace settings or `defaultSettings.jsonc`. Remote-SSH reads this setting before the
  server exists, so it is ignored anywhere else.
- **Exact host name.** The key (`<host>`) must match exactly the name you connect with: the name
  shown in the bottom-left corner of VS Code, or the `Host` entry in `~/.ssh/config`.
- **Several machines.** Add one entry for each machine:
  ```jsonc
  "remote.SSH.serverInstallPath": {
      "hu-jdoe-hyd":  "/local/mnt/workspace/jdoe",
      "hu-jdoe-hyd2": "/local/mnt/workspace/jdoe"
  }
  ```

**3. Restart the server.** Run **Remote-SSH: Kill VS Code Server on Host...** from the Command
Palette, pick the host, and then reconnect. Closing the window is not enough, because VS Code
reuses a server that is still running.

**4. Check that the new location is used.** In the VS Code terminal, run:

```sh
ps -u $USER -o args | grep -o '^[^ ]*vscode-server[^ ]*' | sort -u
```

Every path should now start with `<workspace>/.vscode-server/`.

**5. Delete the old copy.** Do this only after step 4 shows the new location:

```sh
pkill -u $USER -f "$HOME/.vscode-server/"     # stop anything still running from the old path
ps -u $USER -o args | grep "$HOME/.vscode-server" | grep -v grep   # should print nothing
rm -rf ~/.vscode-server
```

Finally, reinstall any remote extensions that are missing from the Extensions view. They now
install in the new location.

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `ps` still shows `~/.vscode-server` paths | An older server or another VS Code window is still running. Close the other windows and repeat step 3. |
| A new server keeps starting in your home directory | The host key in step 2 does not match, or the setting is in the wrong settings file. Check **Output → Remote - SSH** for the host name VS Code actually used. |
| Old `code-<hash>` processes from weeks ago | Stale servers from older VS Code versions. Kill them with `pkill -u $USER -f "$HOME/.vscode-server/"`. |
| Extensions are missing after the move | They were not copied in step 1. Reinstall them from the Extensions view. |

## Alternative: symlink

If you only ever use **one** machine, you can move the directory and leave a symlink in its place.
Disconnect VS Code first and run this from a plain SSH terminal:

```sh
pkill -u $USER -f vscode-server
mv ~/.vscode-server <workspace>/.vscode-server
ln -s <workspace>/.vscode-server ~/.vscode-server
```

> ⚠️ Avoid the symlink if your home directory is shared across several machines. On a machine
> where `<workspace>` does not exist, the link is broken and VS Code fails to connect. Use the
> `serverInstallPath` setting instead, because it is set per host.
