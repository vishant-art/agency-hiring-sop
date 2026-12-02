# agency-hiring-sop

Runs a hire from post to offer in about 3 weeks with score bars, a paid task, message templates and a tracker checker.

A Claude Code skill. It is part of [cosmisk-skills](https://github.com/vishant-art/cosmisk-skills), a set of skills for running Meta ads for D2C brands. The lessons come from Smashed, our performance marketing agency. Published by [Cosmisk](https://cosmisk.com).

## Install

```bash
git clone https://github.com/vishant-art/agency-hiring-sop ~/.claude/skills/agency-hiring-sop
```

Start a new Claude Code session and the skill loads. To use it in one project only, clone it into that project's `.claude/skills/` folder.

## Needs

- Python 3 (standard library only) for the tracker checker.
- A spreadsheet for the tracker (export it as CSV to run the checker) and a budget to pay every candidate who does the task.

## First run

```bash
cd ~/.claude/skills/agency-hiring-sop
python3 scripts/hiring_tracker.py templates/tracker.csv --today 2026-11-20
```

You should see six example candidates with screen, call and task averages and a next step each: C006 passed every bar and the reference (make a verbal offer), C003 averaged 4.00 on the task but scored a 2 on one criterion (pass), and 7 flags for overdue actions or no contact in over 5 days. Then in Claude Code, say: "Help me hire a <role>. Pay range <range>, <place>. Write the role brief and the job post."

## Inside

- `SKILL.md`: the method and the rules, with the reason for each.
- `scripts/`: helper scripts. Run any of them with `--help` first.

## Use with care

Read the rules in SKILL.md and check what Claude produces before you use it. Example numbers are labelled as examples. Nothing here promises a result.

## Licence

MIT. See [LICENSE](LICENSE).
