Due to how flatpak's sandboxing works, we cannot export Discord RP socket under it's default path, so it's exported under different one. See [#29](../issues/29) for details.
## Common host apps
Run `ln -s discord/ipc-0 $XDG_RUNTIME_DIR/discord-ipc-0` to make Discord RP available to apps.
## Other flatpak'ed apps
Flatpak'ed app would need 
1. permission to access `$XDG_RUNTIME_DIR/discord/`
2. symlink from `$XDG_RUNTIME_DIR/discord-ipc-0` to `discord/ipc-0`

Ask the app's maintainers to do this.
Suggested changes:

1. Add `--filesystem=xdg-run/discord:create` to `finish-args`
2. Create a wrapper for app's binary (if you don't already have one) and add there something like this
    ```bash
    for i in {0..9}; do
        test -S $XDG_RUNTIME_DIR/discord-ipc-$i || ln -sf discord/ipc-$i $XDG_RUNTIME_DIR/discord-ipc-$i;
    done
    ```