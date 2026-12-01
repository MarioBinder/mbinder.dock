# mbinder.dock

[Deutsch](README.de.md)

![Omarchy dock with the Visual Studio Code window list open](docs/overview.png)

An Omarchy shell dock for floating workspaces. Each monitor shows the apps with windows on its active workspace. Minimized windows stay in the dock for the workspace they came from and return there when selected.

## Install

The current version runs on Omarchy 4.5.0 with Hyprland 0.56.2. Git needs access to this repository.

```bash
omarchy plugin add https://github.com/MarioBinder/mbinder.dock.git --yes
omarchy plugin disable omarchy.dock
omarchy plugin enable mbinder.dock
```

Switch to a floating workspace to see the dock. Open **Apps** to launch a new app or manage pins. A pinned app appears in the dock when it has a window on that monitor's active workspace. The usual `omarchy dock position` and `omarchy dock autohide` commands still apply.

To switch back to Omarchy's built-in dock, disable `mbinder.dock` and enable `omarchy.dock` with `omarchy plugin`.

## License

This plugin is based on the Omarchy dock and includes its original MIT copyright notice and license. [Omarchy dock source](https://github.com/omacom/omarchy/tree/v4.5.0/shell/plugins/dock) · [License](LICENSE)
