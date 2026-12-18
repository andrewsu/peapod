# PEApod: Podcast Episodes by AI

Your own AI-curated research podcast, run on your own accounts. Each day
Claude scans new preprints, papers and news for your interests, reads the
best item in full, writes a short audio script, voices it with a
text-to-speech service, and publishes it to a private podcast feed hosted
on your Cloudflare account. You subscribe in any podcast app.

PEApod is a [Claude Code](https://code.claude.com/docs) plugin. It grew out
of [AI Nuggets](https://github.com/andrewsu/ai-nuggets), a server that
makes personalized podcasts for a handful of listeners: same editorial
rules, none of the server.

## Install

In Claude Code, type:

```
/plugin marketplace add andrewsu/peapod
/plugin install peapod@peapod
```

Restart Claude Code (or type `/reload-plugins`), then say **"set up
PEApod"** (or run `/peapod:setup`). Claude walks you through everything
below. No git or GitHub account is needed.

To try it without installing, or to install from a zip: clone this repo, then
`claude --plugin-dir /path/to/peapod`, or build a zip with
`git archive -o peapod.zip HEAD` and load or upload that.

## Updating

Claude Code only installs a new copy when the plugin's version number
changes. To get the latest version on demand, run in a terminal:

```
claude plugin marketplace update peapod
claude plugin update peapod@peapod
```

then restart Claude Code. Your shows in `~/peapod` are not touched. To
update automatically instead, open `/plugin` in Claude Code, go to the
peapod marketplace and turn on auto-update.

## What setup involves

| Step | What you need | Cost |
|---|---|---|
| Prerequisites | Python 3.8+, ffmpeg, Node.js 18+ | free |
| Text-to-speech | Default: Google Cloud Chirp 3 HD voices, free within Google's monthly allowance (a card on file is required). Other free options: a model on your own computer (Kokoro, Voxtral). Paid: Mistral or ElevenLabs. Setup compares them for your schedule (`peapod.py tts-costs`) and can look up current prices | free, or about $2–15 a month for a daily 5-minute episode |
| Hosting | A Cloudflare account with R2 enabled; Claude creates the bucket and turns on public access | R2 free tier (10 GB, no download fees) |
| Usage tracking | Optional: counts characters sent each month, warns from 80% of the free allowance and stops before going over (`peapod.py usage`) | free |
| Writing | Your Claude plan | research-heavy runs use a fair amount of usage |
| Schedule | systemd timer (Linux), launchd (macOS) or cron; a missed time is caught up once; optional long-lived login via `claude setup-token` | free |

## Skills

| Skill | Use it to |
|---|---|
| `/peapod:setup` | Set everything up the first time (re-runnable) |
| `/peapod:new-show` | Create a show by interview, or retune one ("shorter", "more methods papers") |
| `/peapod:make-episode [show]` | Make today's episode now |
| `/peapod:schedule` | Make episodes automatically every morning |
| `/peapod:doctor` | Figure out why an episode didn't appear |

You rarely need the slash commands: asking in plain words works.

## Your workspace

Everything you own lives in `~/peapod` (set `PEAPOD_HOME` to move it):

```
~/peapod/
├── config.json            # TTS provider/voice, R2 bucket, public URL
├── .env                   # API keys (private; you edit it, never the chat)
├── .claude/settings.json  # what unattended runs are allowed to do
├── run-daily.sh           # written by the schedule skill
├── scheduler/             # systemd / launchd files to install
├── logs/
└── shows/<slug>/
    ├── PROMPT.md          # the show's brief: audience, topics, sources, format
    ├── notes.md           # your feedback and deferred items; read every run
    ├── show.json          # title, feed id, per-show voice
    ├── episodes.json      # published episodes (the feed is built from this)
    ├── feed.xml
    ├── scripts/           # episode scripts
    └── episodes/          # mp3s
```

Plugin updates never touch this folder.

## Privacy

Feeds sit at a public but unguessable address
(`https://pub-….r2.dev/<show>-<random>/feed.xml`) and are marked
`itunes:block` so directories don't list them. Anyone with the link can
listen. Don't share the link if your show narrates paywalled content.

## The command-line tool

The skills drive `scripts/peapod.py` (stdlib-only Python). You can also
run it yourself, e.g.
`python3 scripts/peapod.py doctor --online` or
`python3 scripts/peapod.py produce <show> <script.md>`.
`python3 scripts/peapod.py -h` lists every command.

## Differences from AI Nuggets

Dropped: the HPC/vLLM Voxtral batch job, the analytics Worker and D1 log,
multi-show staggering and session-limit catch-up, the audit email, and git
commits of feeds. Kept: the editorial rules (full text as an eligibility
gate, writing for the ear, strict recency, no repeats), the preprint
fetcher, and the TTS chunking, truncation checks and loudness normalization.

## License

MIT; see [LICENSE](LICENSE).
