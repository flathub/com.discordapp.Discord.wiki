Due to how flatpak sandboxing works, we cannot export Discord RP socket under it's default path, so it's exported under different one. See [#29](../issues/29) for details.

## Regular (unsandboxed) apps
Run `ln -sf {app/com.discordapp.Discord,$XDG_RUNTIME_DIR}/discord-ipc-0` to make Discord RP available to apps.

You can make this permanent with:
```bash
mkdir -p ~/.config/user-tmpfiles.d
echo 'L %t/discord-ipc-0 - - - - app/com.discordapp.Discord/discord-ipc-0' > ~/.config/user-tmpfiles.d/discord-rpc.conf
systemctl --user enable --now systemd-tmpfiles-setup.service
```

## Flatpak apps
Flatpak'ed app would need 
1. permission to access `$XDG_RUNTIME_DIR/app/com.discordapp.Discord/`
2. symlink from `$XDG_RUNTIME_DIR/discord-ipc-0` to `$XDG_RUNTIME_DIR/app/com.discordapp.Discord/discord-ipc-0`

Ask the apps maintainers to do this.

Suggested changes:

1. Add `--filesystem=xdg-run/app/com.discordapp.Discord:create` to `finish-args`
2. Create a wrapper (if you don't already have one) for the apps binary and add there something like this
    ```bash
    for i in {0..9}; do
        test -S $XDG_RUNTIME_DIR/discord-ipc-$i || ln -sf {app/com.discordapp.Discord,$XDG_RUNTIME_DIR}/discord-ipc-$i;
    done
    ```