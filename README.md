# Awesome Claude Desktop Themes [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

> A curated list of themes, extensions, userstyles and tools for customizing the look of **Claude Desktop / claude.ai** (the general-purpose Claude chat app) - colors, fonts, backgrounds, dark mode variants.

**Important distinction:** Anthropic has *not* shipped an official theming API for Claude Desktop / claude.ai itself. There is a separate, official theming feature for **Claude Code** (the coding CLI/IDE tool), announced Nov 14, 2026 - see [Don't confuse this with Claude Code themes](#dont-confuse-this-with-claude-code-themes) below. Everything in the main sections of this list is **unofficial, community-made**, because that is the only way to theme Claude Desktop / claude.ai today.

## Contents

- [Status: is there an official theme feature?](#status-is-there-an-official-theme-feature)
- [How community theming works](#how-community-theming-works)
- [Browser extensions (claude.ai in Chrome/Firefox/Edge)](#browser-extensions-claudeai-in-chromefirefoxedge)
- [Userstyles (Stylus / plain CSS)](#userstyles-stylus--plain-css)
- [Desktop app (Electron) specific tools](#desktop-app-electron-specific-tools)
- [Open feature requests to upvote](#open-feature-requests-to-upvote)
- [Don't confuse this with Claude Code themes](#dont-confuse-this-with-claude-code-themes)
- [Guides & write-ups](#guides--write-ups)
- [Community reactions (X)](#community-reactions-x)
- [Contributing](#contributing)

## Status: is there an official theme feature?

No. As of Nov 14, 2026, Claude Desktop / claude.ai ships with a system light/dark toggle only. Checked against [claudeissues.com](https://claudeissues.com) (the public Anthropic issue tracker):

- [#85115 - Custom themes / appearance customization for the Desktop app](https://claudeissues.com/issue/85115-feature-request-custom-themes-appearance-customization-for-the-desktop-app-code) - open feature request.
- [#63020 - Customize the background color of the Claude desktop app](https://claudeissues.com/issue/63020-feature-allow-users-to-customize-the-background-color-of-the-claude-desktop-app) - closed, not planned.
- [#76200 - Make the light/dark theme setting easier to discover](https://claudeissues.com/issue/76200-feature-make-the-light-dark-theme-setting-easier-to-discover-in-the-desktop-app)
- [#60862 - Customize the dark mode color palette](https://claudeissues.com/issue/60862-feature-allow-users-to-customize-dark-mode-color-palette-e-g-dark-blue-instead-o)
- [#50519 - Desktop app has no theme toggle like the CLI's `/theme`](https://claudeissues.com/issue/50519-desktop-app-windows-mac-no-theme-toggle-cli-has-theme-desktop-users-are-locked-t)

Until one of these ships, every tool below works by injecting CSS or JS into the app after the fact (a browser extension, a userstyle, or a DevTools snippet) - none of it is sanctioned or guaranteed stable across Claude updates.

## How community theming works

Claude Desktop's Electron app and the claude.ai website render the same web UI, so the same three techniques theme both:

1. **Browser extension** - a Chrome/Firefox/Edge extension that injects CSS/JS into `claude.ai` tabs. Easiest to install, auto-updates, works on the website; does not reach the standalone Electron desktop app.
2. **Userstyle (Stylus)** - a plain CSS file loaded by the [Stylus](https://add0n.com/stylus.html) browser extension. No code, just CSS variables/selectors; same website-only limitation as above.
3. **DevTools / local proxy injection** - a script run from the Electron app's DevTools console, or a local HTTPS proxy with a trusted cert that rewrites the page claude.ai serves. This is the only route that reaches the actual **desktop app window**, not just a browser tab - and it's the most fragile (breaks on UI updates, and a local proxy needs you to trust a self-signed cert).

## Browser extensions (claude.ai in Chrome/Firefox/Edge)

| Project | Themes | Preview |
|---|---|---|
| [tommfr38/claudy](https://github.com/tommfr38/claudy) - 13 themes, 10 fonts, synthesized typing/click sounds, Chrome + Firefox | Midnight Ocean, Sakura Bloom, Matrix Terminal, Dracula, Nord, Solarized, Cyberpunk Neon, Coffee & Cream, Deep Forest, Lavender Haze, High Contrast, Rosé Gold | ![Claudy theme library](https://raw.githubusercontent.com/tommfr38/claudy/main/store/screenshots/01-theme-library.png) |
| [leoui/Claudish](https://github.com/leoui/Claudish) - unofficial Chrome extension, visual-only (no chat reading, no analytics) | 7 visual themes, dark/light, 20 bundled fonts | ![Claudish main screenshot](https://raw.githubusercontent.com/leoui/Claudish/main/store-listing/assets/screenshot-1-main-1280x800.png) |
| [clausqr/claude-themes](https://github.com/clausqr/claude-themes) - MV3 extension, binds a different theme per Claude **project** so tabs are distinguishable at a glance | Amber, Green, White, CGA, CRT, Synthwave (1980s terminal palettes) | ![claude-themes demo](https://raw.githubusercontent.com/clausqr/claude-themes/main/docs/assets/demo.gif) |
| [gusaiani/claude-reskin](https://github.com/gusaiani/claude-reskin) - Chrome/Edge/Brave, load-unpacked | Midnight, Solarized, Paper, Rosé Pine, + write-your-own custom CSS | - |
| [evexrest/claude-themes](https://github.com/evexrest/claude-themes) - themes backgrounds, borders, side pictures, text colour and fonts | - | - |
| [jonjoe/claude-design-dark-mode](https://github.com/jonjoe/claude-design-dark-mode) - pure-CSS MV3 extension that forces a dark theme | dark only | - |
| [SpyGuy0215/claude-site-tools](https://github.com/SpyGuy0215/claude-site-tools) - themes plus visible usage limits for the free tier | - | - |
| [Tankist-edge-tech/fontfx-for-claude](https://github.com/Tankist-edge-tech/fontfx-for-claude) - focuses on font customization | - | - |

## Userstyles (Stylus / plain CSS)

No extension install beyond [Stylus](https://add0n.com/stylus.html) itself; just paste or import the CSS.

| Project | What it does | Preview |
|---|---|---|
| [Shrestha-Dubey/Crystal-Glass-CSS-for-Claude-Stylus-](https://github.com/Shrestha-Dubey/Crystal-Glass-CSS-for-Claude-Stylus-) - frosted-glass theme: custom wallpaper, blurred glass panels, transparent message bubbles, styled code blocks, hides the disclaimer bar | glassmorphism | ![Crystal Glass theme for Claude](https://raw.githubusercontent.com/Shrestha-Dubey/Crystal-Glass-CSS-for-Claude-Stylus-/main/image_2026-08-22_233002765.png) |
| [Gameknight963/ShutUpAboutFable](https://github.com/Gameknight963/ShutUpAboutFable) - narrow-purpose userstyle that removes the non-dismissible "Claude Fable 5 is currently unavailable" banner | banner removal, not a visual theme, but same Stylus mechanism | - |

## Desktop app (Electron) specific tools

These are the ones that actually reach the standalone **Claude Desktop app window** (Mac/Windows), not just a browser tab - via DevTools injection or a local proxy rewriting the page.

| Project | Method | Preview |
|---|---|---|
| [pcastro93/claude-desktop-themes](https://github.com/pcastro93/claude-desktop-themes) - color themes + code font size, applied by pasting a JS snippet into the Electron app's DevTools console | DevTools JS injection | ![pcastro93 Catppuccin Mocha](https://raw.githubusercontent.com/pcastro93/claude-desktop-themes/main/docs/screenshots/catppuccin-mocha.png) |
| [rinn7e/claude-desktop-theme-tuner](https://github.com/rinn7e/claude-desktop-theme-tuner) - web tool to pick, live-tune and copy a color theme (light + dark) for the desktop app | generates the CSS/JS you paste in | - |
| [shadownrx/claude-desktop-themes](https://github.com/shadownrx/claude-desktop-themes) - macOS; installs a trusted local cert + local proxy for claude.ai (v2+ no longer modifies `Claude.app` itself); ships Full Black, Dracula, Nord, Solarized Dark, Tokyo Night, or your own JSON | local HTTPS proxy + cert | ![shadownrx install flow](https://raw.githubusercontent.com/shadownrx/claude-desktop-themes/main/docs/instalar.png) |
| [gregts/reskin-for-claude](https://github.com/gregts/reskin-for-claude) - macOS; recolours the whole desktop app window (Chat and Code tabs, sidebar) with 17 light and dark themes (pure black OLED too), plus 11 fonts, chat text sizes and bolder sidebar headers; never edits `Claude.app`, one click per launch; also a no-click flavour for the Code tab that uses Claude's mod API | Claude's own Developer › Enable Main Process Debugger menu item | ![Reskin Kanagawa light](https://raw.githubusercontent.com/gregts/reskin-for-claude/main/screenshots/hero.png) |

⚠️ A local proxy or DevTools injector sees/can modify everything the app renders. Only install one if you trust the author and have read the code - this is the same caution that applies to any unsandboxed browser extension or Electron hook.

## Open feature requests to upvote

If you'd rather this become official instead of relying on injected CSS, these are the live threads:

- [#85115 - Custom themes / appearance customization for the Desktop app (Code tab + Chat)](https://claudeissues.com/issue/85115-feature-request-custom-themes-appearance-customization-for-the-desktop-app-code)
- [#50950 - Support user-defined custom themes in settings.json](https://claudeissues.com/issue/50950-feature-request-support-user-defined-custom-themes-in-settings-json)
- [#53154 - Soften the pure-black background in macOS dark theme](https://claudeissues.com/issue/53154-feature-soften-pure-black-background-in-macos-desktop-dark-theme-use-dark-gray-i)
- [#77481 - Sidebar open-session highlight color is too subtle and not customizable](https://claudeissues.com/issue/77481-desktop-app-highlight-color-for-open-sessions-in-the-sidebar-is-too-subtle-and-n)

## Don't confuse this with Claude Code themes

On Nov 14, 2026, Anthropic's [@ClaudeDevs](https://x.com/ClaudeDevs/status/2121392666244186327) announced official custom themes for **Claude Code on desktop** (the coding CLI/IDE tool, a separate product from the Claude Desktop chat app covered above): colors + animated backgrounds built as "mods", either by describing the look to Claude or installing the official `theme-examples` plugin (`/plugin install theme-examples@claude-plugins-official`, then `/custom-theme`). That feature is official, sanctioned, and documented at [code.claude.com/docs/en/plugins/mods/interface](https://code.claude.com/docs/en/plugins/mods/interface). If that's what you're actually looking for, see [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) for the broader Claude Code ecosystem - it is not the subject of this list.

## Guides & write-ups

- [claudeissues.com](https://claudeissues.com) - the public, searchable Anthropic feature-request/bug tracker; search "theme" or "appearance" for the latest status.
- [Stylus](https://add0n.com/stylus.html) - the userstyle manager most CSS-only themes above are built for.

## Community reactions (X)

- [@neo_subhamoy](https://x.com/neo_subhamoy/status/2121477241037287527): "Claude Desktop just got custom theme support 👀" - posted right after the Claude Code announcement, a good example of the two products getting conflated in the wild.
- [@aurelnotes](https://x.com/aurelnotes/status/2121466424187035836): clarifies it's specifically "Claude Code's desktop app", not the general Claude Desktop chat app - colors + animated backgrounds via mods, local sessions only for now.

## Contributing

Found a Claude Desktop / claude.ai theme, extension, userstyle or write-up that belongs here? Open a PR adding one link per line, in the right section, with a short factual description (no self-promotion fluff). Please avoid duplicate entries and dead links, and double-check whether a submission is actually about Claude Desktop (chat app) and not Claude Code - the two get mixed up constantly because of the naming.

## License

[CC0](LICENSE) - to the extent possible under law, no rights reserved.
