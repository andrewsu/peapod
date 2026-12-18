# PEApod development notes

PEApod is a Claude Code plugin; this repo is both the plugin (top level) and
its marketplace (`.claude-plugin/marketplace.json`, source `./`).

- **Release = version bump.** Claude Code only updates installed copies when
  `version` changes. Bump it in BOTH `.claude-plugin/plugin.json` and the
  plugin entry in `.claude-plugin/marketplace.json` for every change users
  should receive; `claude plugin tag .` checks they agree and tags it.
- **Validate before committing:** `claude plugin validate .`. Skill
  `description` fields must not contain `<` or `>` (zip uploads reject them).
- **Scripts are stdlib-only Python 3.8+** (`scripts/peapod.py`, `scripts/tts.py`):
  scheduled runs use whatever `python3` the system has. They need ffmpeg,
  and `npx` for Cloudflare uploads.
- **Skills find scripts via `${CLAUDE_PLUGIN_ROOT}/scripts`**, which Claude
  Code substitutes in SKILL.md files only, not in reference files.
- **Test without real accounts:** set `PEAPOD_HOME` to a scratch folder,
  `peapod.py config set publish.backend local`, and point `tts.provider local`
  at a fake OpenAI-compatible `/v1/audio/speech` server.
- User data lives in `~/peapod` (or `$PEAPOD_HOME`); never write there from
  plugin updates.
