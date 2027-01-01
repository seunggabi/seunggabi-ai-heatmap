# seunggabi-ai-heatmap

My daily AI usage cost, one square per day. Made with [ai-heatmap](https://github.com/seunggabi/ai-heatmap).

[![AI Heatmap](https://seunggabi.com/seunggabi-ai-heatmap/heatmap.svg)](https://seunggabi.com/seunggabi-ai-heatmap/)

## Add a computer

You need [Node.js](https://nodejs.org) 20 or later, [Git](https://git-scm.com) and the [GitHub CLI](https://cli.github.com). Run this once on every computer, on macOS, Windows or Linux:

```bash
npx --yes --allow-git=root github:seunggabi/ai-heatmap hook install --repo seunggabi/seunggabi-ai-heatmap
```

It uploads the usage right away, and again after Claude Code and Codex sessions. For Codex, open it once, type `/hooks` and trust the new hook.

Each computer writes its own `public/data-{name}.json`, and `public/data.json` is the sum of all of them.

- **GitHub login:** use `seunggabi`, the account that can push to this repo. With several accounts, the active one is used. Switch with `gh auth switch --user seunggabi`, or invite the active account to this repo with write access.
- **PowerShell says that running scripts is disabled:** type `npx.cmd` instead of `npx`.
- **`--allow-git=root`:** npm 12 blocks packages from GitHub. This allows only the one named in the command.

## Other commands

Show the last upload and the last error:

```bash
npx --yes --allow-git=root github:seunggabi/ai-heatmap hook status
```

Stop uploading from this computer:

```bash
npx --yes --allow-git=root github:seunggabi/ai-heatmap hook uninstall
```

Upload once, now:

```bash
npx --yes --allow-git=root github:seunggabi/ai-heatmap update --repo seunggabi/seunggabi-ai-heatmap
```

## Dynamic SVG (Vercel)

[Vercel](https://seunggabi-ai-heatmap.vercel.app/) takes the options from the image address:

[![AI Heatmap, blue theme](https://seunggabi-ai-heatmap.vercel.app/api/heatmap?theme=blue&colorScheme=dark)](https://seunggabi-ai-heatmap.vercel.app/)

To deploy it again, run this in a clone of this repo:

```bash
npx --yes --allow-git=root github:seunggabi/ai-heatmap deploy
```
