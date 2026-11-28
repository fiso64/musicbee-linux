# Troubleshooting & Known problems

This package already includes most of the known tweaks to get MusicBee running smoothly:

- CJK fonts and other dependencies
- BASS AAC decoder for AAC and M4A playback
- MPRISBee for Linux media controls
- Native file-manager integration
- A workaround for the crashing file converters tab

## Optional tweaks

Optional tweaks can be listed with `musicbee-manage config`. If you're having issues, look there first. Example usage:

```bash
musicbee-manage config                    # list all settings
musicbee-manage config gdiplus            # describe a setting
musicbee-manage config audio-latency on   # example: sometimes useful against stuttering
```

## Known problems & fixes

### MusicBee is too small on some desktop environments

Increase the DPI. For example, for 200% size, set
```bash
musicbee-manage config dpi 192
```

### MusicBee has a stray eplorer.exe window on some desktop environments

This happens when your desktop environment does not support tray icons. Disable MusicBee's tray icon in the settings (`General > Always show tray icon`).

### Dragging tabs to rearrange them fails
Close MusicBee, then list and rearrange the saved tabs:

```bash
musicbee-manage tabs       # list tabs in their current order
musicbee-manage tabs 3 1   # move tab 3 to the first position
```

### Some skins have broken/ugly window borders or missing min/max/close buttons

Try enabling or disabling `View > Skins > Skin Window Borders`. Unfortunately, there is no confirmed solution that works for every skin.

### KDE panel/toolbar pops up when hovering the wave bar

With an auto-hiding or "dodge windows" panel, hovering the wave bar can sometimes make the panel slide out. Wine occasionally shows MusicBee's tooltip as a normal window that asks for attention, and Plasma reveals the panel for it.

Add a window rule in `System Settings > Window Management > Window Rules`:

1. Add a new rule. Set `Window class` to `Exact match` with `musicbee.exe`.
2. Set `Window title` to `Regular expression` with `^$` (only matches windows without a title, such as tooltips).
3. Set `Window types` to `Normal Window` only.
4. Add the properties `Skip taskbar`, `Skip pager` and `Skip switcher`, each set to `Force` and `Yes`.

Apply the rule; no restart is needed.