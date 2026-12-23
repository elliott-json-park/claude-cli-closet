# Claude CLI Closet

**Dress up your Claude Code start screen with a pixel character and an animated background.**

![Eight looks playing in the Claude Code start screen](docs/preview.gif)

### [▶ Open the closet](https://elliott-json-park.github.io/claude-cli-closet/)

## How it works

1. Pick a character and a background, or one of the eight ready-made looks. The preview moves just like your terminal will.
2. Its prompt is copied as you click.
3. Paste it into Claude Code. Claude saves the mod and installs it for you.
4. Type `/reload-plugins`.

[![The closet, with the preview on the left and the characters on the right](docs/site.png)](https://elliott-json-park.github.io/claude-cli-closet/)

## What's inside

| | |
|---|---|
| **27 characters** | Santa, Snowman, Shark Hood, Dino Pajamas, Astronaut, Takoyaki Octopus, Fried Egg and more. They blink, sway and float. |
| **21 backgrounds** | Christmas Village, Coral Reef, Saturn Walk, Starry Camp, Age of Dinosaurs, Code Rain and more. |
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
