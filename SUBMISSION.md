# Soundbite plugin: Claude plugin directory

| Plugin path | Server URL | Filed | Status |
|---|---|---|---|
| `plugins/soundbite` | https://soundbite.heistclips.com/mcp | 2026-11-30 at 07d1280 | **Needs changes**: the automatic directory-policy check refused v1.0.0 |

Validate passed, warnings only. Data handling: personal data No, other services No, not retained, under-18 No.
Blocking findings:
- Runs script text returned by a server: the skill runs the connector's `transcript_steps` / `run_locally`
  commands as given. Write the commands out here, with the server filling in only an address, token or
  file name, each in single quotes.
- A serious harm or high legal risk that no tag names.
- Instructions to bypass site defences: the yt-dlp sign-in retry with `--cookies-from-browser`.

The Soundbite connector listing is not filed yet: the per-org cap on new MCP listings was still on 2026-11-30.
Full kit: `heistclips/brands/soundbite/SUBMISSION.md`. Fix and resubmit: `~/.claude/pending.json`
`clip-plugins-policy-fix`.
