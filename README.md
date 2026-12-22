# Sugoi Theme

A light and a dark theme for VS Code: silver, aqua and pink, inspired by early 2000s fan sites.

![SugoiDark](images/dark.png)

![SugoiLight](images/light.png)

## Install

Search for **Sugoi Theme** in the Extensions view, then pick **SugoiLight** or **SugoiDark** with `Ctrl+K Ctrl+T`.

To follow the system light/dark setting, add this to `settings.json`:

```json
"window.autoDetectColorScheme": true,
"workbench.preferredDarkColorTheme": "SugoiDark",
"workbench.preferredLightColorTheme": "SugoiLight"
```

The diagonal stripes on the title bar and on the active tab are not part of the theme, because a theme can only change colors. They come from a small script in my [dotfiles](https://github.com/frankiemiku/dotfiles), together with hard shadows and a few kaomoji.

## License

MIT
