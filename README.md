# seunggabi-ai-heatmap

AI usage cost heatmap powered by [ai-heatmap](https://github.com/seunggabi/ai-heatmap).

## Add a computer

Run this once on every computer you use Claude Code on, on macOS, Windows or Linux:

```bash
npx --yes --allow-git=root github:seunggabi/ai-heatmap hook install --repo seunggabi/seunggabi-ai-heatmap
```

The usage is uploaded right away, and again each time a Claude Code session ends.

- It needs [Node.js](https://nodejs.org) 20 or later and [Git](https://git-scm.com).
- If there is no GitHub login, it starts one. Log in as `seunggabi`, the account that can push to this repo.
- If the GitHub CLI is missing, it shows the command that installs it.
- With several GitHub accounts, uploads use the active one. Switch with `gh auth switch --user seunggabi`, or invite the active account to this repo with write access.
- npm 12 blocks packages from GitHub by default (`EALLOWGIT`). `--allow-git=root` allows only the one you name in the command.
- If PowerShell says that running scripts is disabled, type `npx.cmd` instead of `npx`.

Each computer writes its own `public/data-{name}.json`, and `public/data.json` is the sum of all of them.

![AI Heatmap](https://seunggabi.com/seunggabi-ai-heatmap/heatmap.svg)

## Other commands

```bash
npx --yes --allow-git=root github:seunggabi/ai-heatmap hook status       # last upload, last error
npx --yes --allow-git=root github:seunggabi/ai-heatmap hook uninstall    # stop uploading
npx --yes --allow-git=root github:seunggabi/ai-heatmap update --repo seunggabi/seunggabi-ai-heatmap    # upload once by hand
```

## [Dynamic SVG (by Vercel)](https://seunggabi-ai-heatmap.vercel.app/)

![AI Heatmap](https://seunggabi-ai-heatmap.vercel.app/api/heatmap?theme=blue&colorScheme=dark)

```bash
npx --yes --allow-git=root github:seunggabi/ai-heatmap deploy
```
