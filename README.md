# Schemify-Themes

15 themes with 115 colour schemes for Schemify. Each one recolours the panels, the dialogs and the
schematic canvas.

## Use

Pick a scheme from **View, Themes**, then a theme, then a scheme. **Schemify default** returns to
the editor's own look. Every scheme is also a command, `theme.<theme>.<scheme>`.

## Keep a theme

The plugin does not remember a choice. To start with one, run its command at startup, in
`init.lua`:

```lua
schemify.cmd("theme.sleek.nord")
```

## Permissions

None: it adds menu items, commands and styles.

See [every scheme](GALLERY.md) with its picture. The palettes come from spicetify's themes. MIT licensed.
