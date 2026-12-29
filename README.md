# Claude CLI Closet

**Dress up your Claude Code start screen with a pixel character and an animated background.**

![Eight looks playing in the Claude Code start screen](docs/preview.gif)

### [▶ Open the closet](https://elliott-json-park.github.io/claude-cli-closet/)

## How it works

1. Pick a character and a background, or one of the sixteen ready-made looks. The preview moves just like your terminal will.
2. Drag the character in the preview if you want it somewhere else. One button puts it back.
3. The prompt is copied as you pick. After moving the character or changing the greeting, press **Copy prompt**.
4. Paste it into Claude Code. Claude saves the mod and installs it for you.
5. Type `/reload-plugins`.

[![The closet, with the preview on the left and the characters on the right](docs/site.png)](https://elliott-json-park.github.io/claude-cli-closet/)

## What's inside

| | |
|---|---|
| **50 characters** | Santa, Shark Hood, Dino Pajamas, Astronaut, Samurai, Viking, Barista, Gym Rat, Bug Hunter and more. They blink, sway and float. |
| **28 backgrounds** | Christmas Village, Coral Reef, Saturn Walk, Age of Dinosaurs, Enchanted Library, Event Horizon, Code Rain and more. |
| **Your own spot** | Move the character left, right, up or down. The place goes into the prompt. |
| **Your own greeting** | Each character has a line of its own, or type yours. |
| **5 languages** | English, 한국어, 日本語, 简体中文, Español. Use the gear at the top. |

## Good to know

- **Requirements:** Claude Code 2.1.287 or later, in the terminal.
- **Changing looks:** paste a new prompt any time. It overwrites the old look, so nothing piles up. The mod is about 10 KB.
- **Privacy:** the site has no server and no tracking. Your choices stay in your browser. Fonts load from jsDelivr.
- **What gets installed:** one small mod in `~/.claude/mods/cli-closet`. The full source is in the prompt, so you can read it before you paste.

### Remove it

```
claude plugin uninstall cli-closet@local-mods
```

Then type `/reload-plugins` in Claude Code. If you already had your own marketplace in `~/.claude/mods`, use its name instead of `local-mods`.

## Ideas

Want a new character or background? [Suggest an idea](https://github.com/elliott-json-park/claude-cli-closet/issues/new?template=idea.yml). Any language is fine.

If it made your terminal a happier place, you can [buy me a coffee](https://buymeacoffee.com/elliottpark).

## Run it locally

Everything is in one file. Download [`index.html`](index.html) and open it in a browser.

## License

[MIT](LICENSE). This is an unofficial fan project, not affiliated with or endorsed by Anthropic.
