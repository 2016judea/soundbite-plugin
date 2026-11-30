# Soundbite for Claude

**Live:** https://soundbite.heistclips.com

A Claude plugin for clipping podcasts. Paste an episode or a show's name; Claude finds the moments worth posting and cuts them into captioned 9:16 clips, or audiograms for audio-only shows.

## Install

Claude Code:

```
claude plugin marketplace add 2016judea/soundbite-plugin
claude plugin install soundbite@soundbite
```

Then `/soundbite:clip-episode https://www.youtube.com/watch?v=…` or `/soundbite:clip-episode Stuff You Should Know`.

Just the connector (claude.ai, Desktop, Code): add `https://soundbite.heistclips.com/mcp` as a custom connector.

This repo holds the plugin's skill, command and the connector address only.

Docs: https://soundbite.heistclips.com/docs · Privacy: https://soundbite.heistclips.com/privacy · Support: https://soundbite.heistclips.com/support
