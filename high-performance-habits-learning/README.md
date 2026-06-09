# High Performance Habits — Learning Workspace

A stateful teaching workspace for the [`/teach` skill](../.claude/skills/teach/SKILL.md),
set up to help you learn and actually implement **Brendan Burchard's *High Performance Habits*** (the HP6).

## How to use it

This workspace is designed to be driven by Claude Code (CLI, desktop, or **web at claude.ai/code** — which works from your iPhone browser).

1. Open a Claude Code session with **this folder as the working directory**
   (not the parent transcripts repo — the skill writes files into the current directory).
2. Run:
   ```
   /teach High Performance Habits
   ```
3. The skill's first move is to interview you on your **mission** — *why* you want these
   habits and what success looks like. It fills in `MISSION.md` from your answers.
4. From there it produces small, beautiful HTML **lessons** (one per habit), tracks
   trusted **resources**, and records what you've actually internalized in
   **learning-records** so each session picks up where you left off.

## Layout

| Path | What it holds |
|------|---------------|
| `MISSION.md` | Why you're learning this — grounds every lesson. **Currently a draft; complete it via the interview.** |
| `RESOURCES.md` | Curated, trusted sources (the book, Burchard's research). |
| `lessons/` | `0001-*.html` … self-contained HTML lessons, one tightly-scoped thing each. |
| `reference/` | Cheat-sheets / the HP6 at-a-glance, designed for quick review. |
| `learning-records/` | `0001-*.md` … ADR-style records of what you've mastered. |
| `NOTES.md` | Your stated teaching preferences. |

## Want this as its own repo?

It lives inside the transcripts repo for now (that was the only repo I could push to).
To give it a clean home, copy the folder out and init a fresh repo:

```bash
cp -r high-performance-habits-learning ~/high-performance-habits-learning
cd ~/high-performance-habits-learning
git init && git add -A && git commit -m "Init High Performance Habits learning workspace"
```

You'll also want the skill itself available — copy `.claude/skills/teach/` into the new
repo, or install it as a personal skill in `~/.claude/skills/teach/`.
