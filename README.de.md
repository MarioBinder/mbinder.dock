# mbinder.dock

[English](README.md)

![Omarchy-Dock mit geöffneter Fensterliste für Visual Studio Code](docs/overview.png)

Ein Dock für schwebende Arbeitsflächen in Omarchy. Auf jedem Monitor zeigt das Dock die Programme mit Fenstern auf der dort aktiven Arbeitsfläche. Minimierte Fenster bleiben im Dock ihrer ursprünglichen Arbeitsfläche und werden dort wieder geöffnet.

## Installation

Das Plugin läuft mit Omarchy 4.5.0 und Hyprland 0.56.2. Für die Installation braucht Git Zugriff auf dieses Repository.

```bash
omarchy plugin add https://github.com/MarioBinder/mbinder.dock.git --yes
omarchy plugin disable omarchy.dock
omarchy plugin enable mbinder.dock
```

Wechsle zu einer schwebenden Arbeitsfläche, um das Dock zu sehen. Über **Apps** kannst du Programme starten und angeheftete Programme verwalten. Ein angeheftetes Programm erscheint im Dock, sobald es ein Fenster auf der dort aktiven Arbeitsfläche hat. Position und automatisches Ausblenden stellst du wie gewohnt mit `omarchy dock position` und `omarchy dock autohide` ein.

Zum Standard-Dock zurückwechseln:

```bash
omarchy plugin disable mbinder.dock
omarchy plugin enable omarchy.dock
```

## Lizenz

Das Plugin basiert auf dem Omarchy-Dock und enthält dessen ursprünglichen Urheberrechtshinweis und die MIT-Lizenz. [Quellcode des Omarchy-Docks](https://github.com/omacom/omarchy/tree/v4.5.0/shell/plugins/dock) · [Lizenz](LICENSE)
