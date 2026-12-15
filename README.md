# YouTube → Claude Skill: the easy guide (Mac + Windows)

Turn a YouTube playlist into your own teacher inside Claude Code, using the free open-source tool
[video-to-skill](https://github.com/Lum1104/video-to-skill) by Lum1104.

**Read it as a web page:** https://elhadidi92.github.io/youtube-to-claude-skill-guide/

From the *2 Minutes with Hadidi* series by Ahmed ElHadidi. This guide is not affiliated with Anthropic or with the tool's author.

## Mac (Terminal)

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew install python@3.12 ffmpeg node
npm install -g @anthropic-ai/claude-code
claude
```

## Windows (PowerShell)

```powershell
winget install Python.Python.3.12
winget install Gyan.FFmpeg
winget install OpenJS.NodeJS.LTS
winget install Git.Git
```
Close and reopen PowerShell, then:
```powershell
npm install -g @anthropic-ai/claude-code
claude
```

The first time you run `claude`, sign in with your Claude account.

## Both: add the tool (once)

Type `/exit` to leave Claude, then run:

```bash
npx skills add Lum1104/video-to-skill --skill video-to-skill --global --agent claude-code --yes
```

## Make your teacher

Start `claude` again and type:

```
/video-to-skill https://www.youtube.com/playlist?list=... Teach me Excel for my weekly reports
```

When it finishes, it tells you the new Skill's name. Use it like this:

```
/<skill-name> start
```

## Good to know

- **Cost:** it uses your Claude usage. In my test, a 4-video course cost about USD 34. Start with one short video.
- **YouTube limits:** YouTube sometimes blocks downloads ("Too Many Requests"). In my test, 2 of 6 videos were blocked. Wait a while and run the same command again; it picks up where it stopped.
- **Honest output:** the Skill lists any videos it could not use.

## Licence

This guide: MIT. The tool itself: see [Lum1104/video-to-skill](https://github.com/Lum1104/video-to-skill).
