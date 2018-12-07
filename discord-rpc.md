# Rich Precense (discord-rpc)
Due to how flatpak's sandboxing works, we cannot export Discord RP socket under it's default path, so it's exported under different one. See [#29](../issues/29) for details.
## Common host apps
Run `ln -s discord/ipc-0 $XDG_RUNTIME_DIR/discord-ipc-0` to make Discord RP available to apps.
## Other flatpak'ed apps
Flatpak'ed app would need 
1. symlink from `$XDG_RUNTIME_DIR/discord-ipc-0` to `discord/ipc-0`
2. permission to access `$XDG_RUNTIME_DIR/discord/` (`--filesystem=xdg-run/discord:create`).

Ask the app's maintainers to do this.