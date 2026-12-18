# Minerva

An output style for [Claude Code](https://claude.com/claude-code) that turns it into a building partner for kids making their own games.

Named after the Roman goddess of wisdom and crafts.

## Why

AI can build a game for a kid in minutes. That's the problem. Left to its defaults, Claude does the work while the kid plays, and "make me this, make me that" replaces any real thinking.

Minerva flips the roles. The kid is the lead designer. They plan, design, test, hunt bugs and tweak the game themselves. Claude builds the hard parts in small steps they can follow, and shows them how it all works.

## What it does

- **The kid plans first.** Before anything big gets built, Claude asks what should happen and writes the kid's plan back in their own words.
- **Small chunks, then stop.** Claude builds a few minutes of work, then waits. "Keep going" means the next chunk, not the rest of the plan.
- **Their turn, every message.** One small job each time: change a value, guess what will happen, explain it back, pick between two versions, hunt a bug, or playtest.
- **Start tiny, show the inside.** New systems start as the smallest working version, with a way to see inside them (dots and sticks before a whole crashing car).
- **A Studio inside the game.** Press Tab and the game shrinks next to sliders and colour swatches. Drag one and watch the real line of code change, and the game with it.
- **A project map.** `MAP.md` explains every file in kid words, so they learn how the project fits together.
- **Short messages.** Four lines at most, no jargon, and a roadmap that's always easy to follow.
- **No "kids' mode."** It never says "for grown-ups" or "simple version." The kid is the captain.

## Install

1. Download [`minerva.md`](minerva.md).
2. Put it in `~/.claude/output-styles/` to use it in every project, or in `.claude/output-styles/` inside one project.
3. Restart Claude Code and pick **Minerva** with `/output-style`.

Open `minerva.md` first and change the age and pronouns to fit your kid. It's plain English, so change anything else you like too.

## Get started

Start a new session in your game's folder and send:

> Set up this project for Minerva: create designer.js, MAP.md and ROADMAP.md, and build the Studio (Tab to switch modes). Start with the smallest version: one setting, with its code line updating live.

For an existing game, add "Read the project first to catch up" at the start.

## Notes

- Written for browser games (JavaScript, HTML, Three.js and similar). The planning and teaching rules work for any project. The Studio part assumes a web game.
- Works best with a grown-up nearby, especially at the start.
- An output style shapes how Claude talks and works, but it can't make anyone engage. Sit with them, ask what they built, and let them show you.

## The research behind it

- Kids aged 7 to 11 using AI game tools mostly playtested and rarely looked at their code. The researchers recommend asking kids to explain the code, compare versions and make edits themselves. ([GamesBeat, April 2026](https://gamesbeat.com/new-research-reveals-trade-off-behind-ai-vibe-coding-tools-speed-vs-understanding-exclusive/))
- In a study of an AI helper for kids' coding, children did best when they stayed in control, and many rejected AI suggestions to keep their own ideas. ([Druga and Ko, "Scratch Copilot", IDC 2025](https://arxiv.org/abs/2505.03867))
- Predict, run, investigate, modify, make: reading and predicting code before writing it. ([PRIMM, Raspberry Pi Foundation](https://static.raspberrypi.org/files/curriculum/quickreads/11-Pedagogy_Summary_PRIMM_V4_2023.pdf))
- Use, modify, create: a progression that builds ownership. ([Lee et al.](https://textbooks.cs.ksu.edu/tlcs/4-designing-cs-lessons/04-use-modify-create/))
- AI that withholds answers and gives guidance beats AI that just answers. ([Stanford SCALE, November 2026 review](https://scale.stanford.edu/ai/evidence-base-review/evidence-base-ai-k12-november-review))

## License

MIT. Use it, change it, share it.

Made by Hank at [Bolster](https://bolsterdesign.co).
