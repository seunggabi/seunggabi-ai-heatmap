# seunggabi-ai-heatmap

AI usage cost heatmap powered by [ai-heatmap](https://github.com/seunggabi/ai-heatmap).

![AI Heatmap](https://seunggabi.com/seunggabi-ai-heatmap/heatmap.svg)

## Add a computer

Run this once on every computer you use Claude Code on. The commands are the same on macOS, Windows and Linux.

1. Install [Node.js](https://nodejs.org) 20 or later and the [GitHub CLI](https://cli.github.com).
2. Log in to GitHub as `seunggabi`, the account that can push to this repo:

   ```bash
   gh auth login
   gh auth status
   ```

3. Turn on the upload:

   ```bash
   npx --yes ai-heatmap@latest hook install --repo seunggabi/seunggabi-ai-heatmap
   ```

It uploads once right away. After that, every Claude Code session uploads its usage when it ends.

Each computer writes its own `public/data-{name}.json`, and `public/data.json` is the sum of all of them.

> - This needs `ai-heatmap` 1.18.0 or later.
> - If PowerShell says that running scripts is disabled, type `npx.cmd` instead of `npx`.
> - With several GitHub accounts, uploads use the active one. Switch with `gh auth switch --user seunggabi`.

### Check or turn off

```bash
npx --yes ai-heatmap@latest hook status
npx --yes ai-heatmap@latest hook uninstall
```

### Upload by hand

```bash
npx --yes ai-heatmap@latest update --repo seunggabi/seunggabi-ai-heatmap
```

## [Dynamic SVG (by Vercel)](https://seunggabi-ai-heatmap.vercel.app/)

![AI Heatmap](https://seunggabi-ai-heatmap.vercel.app/api/heatmap?theme=blue&colorScheme=dark)

```bash
npx --yes ai-heatmap@latest deploy
```
