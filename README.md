# Atomic Pulp

A dark Omarchy theme with cream text on midnight blue, gold accents, and eight original pulp science-fiction illustrations. Version 0.1.0 targets Omarchy 4 with native palette templates. Layout and appearance may change before 1.0.

![Atomic Pulp terminal, system monitor, app launcher and editor](preview.png)

The preview combines four captures from an isolated Hyprland session running the Omarchy shell. Each panel shows a different wallpaper with the terminal, system monitor, app launcher or editor.

## Installation

Install Atomic Pulp directly from GitHub:

```bash
omarchy theme install https://github.com/StaleUser0101/omarchy-atomic-pulp-theme.git
```

The theme is installed and activated automatically.

To update Atomic Pulp, run the same installation command again.

Note: Reinstalling Atomic Pulp replaces the existing installed copy. Back up any personal theme modifications before reinstalling.

## Choose a background

Open **Super + Ctrl + Space** for eight built-in JPEG scenes. Only the 3840×2400 files in `backgrounds/` appear in the picker. Personal additions in `~/.config/omarchy/backgrounds/atomic-pulp/` appear alongside them.

Omarchy scales the artwork proportionally to fill the display. A 16:10 screen shows the full frame. A 16:9 screen crops about 5% from the top and bottom, which can trim details near the edges.

All illustrations were AI-generated at about 1586×992 and enlarged proportionally.

Run `omarchy theme bg next` to cycle through the built-in scenes in the order below.

| Number | Illustration |
| --- | --- |
| 01 | Atomic Guardian |
| 02 | Captain of the Cosmos |
| 03 | Tomorrow City |
| 04 | Man of Tomorrow |
| 05 | Forbidden Planet |
| 06 | The Last Frontier |
| 07 | Invasion Earth |
| 08 | Beyond Saturn |

## Appearance and compatibility

Omarchy generates app integrations and all 16 terminal colors from `colors.toml`. The palette uses ink blue for window chrome, slate for raised surfaces and selections, and gold for focus. Applications and personal templates control how each color is used. Use the bright red and violet variants for small text.

On Omarchy 4.6 templates, active borders blend from gold to red at 45 degrees. Inactive borders use muted blue. Older templates may use a solid accent. Terminal opacity follows desktop and terminal preferences.

## Switch or remove

Open **Super + Shift + Ctrl + Space** and choose your previous theme. To remove the installed copy after switching, run `omarchy theme remove atomic-pulp`. The source checkout remains in place.

## Licensing

- The theme configuration in [colors.toml](colors.toml) is licensed under the [MIT License](LICENSE).
- The wallpapers in [backgrounds/](backgrounds/) are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) to the extent applicable rights exist. See [artwork attribution and reuse](docs/ARTWORK.md) for credit requirements and third-party rights in the desktop preview.
