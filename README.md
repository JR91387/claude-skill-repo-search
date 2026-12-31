<img alt="repo-search: a metal detector finding a gold cube in the sand" src=".github/brand/banner.jpg">

Finds public GitHub repos that do what you need and tells you if they are worth using. You get up to 5 options in one table, rated by how well they fit your goal, plus a recommendation to use one or build your own.

## Example

The names and numbers here are made up.

**You:** `/repo-search show tool bookings on a calendar`

> **Goal:** a month view that shows who has each tool. It must work on phones and with a keyboard. Nothing in the project does this yet.
>
> | Repo | Fit for our goal | License | Pros | Cons | Why depend on it |
> |---|---|---|---|---|---|
> | example/day-grid | ⭐⭐⭐ | MIT | Small, works by keyboard, updated last month | Plain styling | Calendar dates are easy to get wrong, and this handles them |
> | example/plan-board | ⭐⭐ | Apache 2.0 | Drag to move bookings | Large, awkward on phones | Only worth it if we need dragging |
> | example/crew-calendar | ⭐ | AGPL ⚠️ | Closest match on screen | A full app, not a part. It also sends usage data out. | Useful for ideas only |
>
> ⚠️ AGPL could require us to share our own app’s code.
>
> **Use day-grid.** Building our own would mean owning time zones and leap years. Install it as a normal package, keep it behind one file of ours, and updates stay a version change.

## Install

Copy `SKILL.md` into a folder named after the skill, inside your AI tool's skills folder. For Claude Code:

```bash
mkdir -p ~/.claude/skills/repo-search
cp SKILL.md ~/.claude/skills/repo-search/SKILL.md
```

Start a new session to pick it up.

## Use

Type `/repo-search`, or ask for what it does in plain words.

## License

[MIT](LICENSE)
