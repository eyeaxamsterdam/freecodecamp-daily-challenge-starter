# freecodecamp-daily-challenge-starter

Pull freeCodeCamp's [daily coding challenge](https://www.freecodecamp.org/learn/daily-coding-challenge) straight into a ready-to-solve file in your own repo — no visiting freecodecamp.org, no copy-pasting the prompt or tests by hand.

Clone this, run one command, and you've got today's challenge sitting in a file with the description, a starter function, and the real tests wired up and ready to run.

## Requirements

- [Node.js](https://nodejs.org/) (uses only built-ins — no `npm install` needed)
- [Python 3](https://www.python.org/) if you want the Python side too (uses only the standard library)

## Quick start

```sh
git clone <this-repo-url>
cd freecodecamp-daily-challenge-starter
node helpers/createDayFiles.js
```

That creates today's challenge at `YYYY/YYYY-MM/YYYY-MM-DD.js`, already populated. Open it, fill in the function body, and run it to check your work:

```sh
node YYYY/YYYY-MM/YYYY-MM-DD.js
```

You'll get a `PASS`/`FAIL` per test and a summary, with a non-zero exit code if anything fails.

## Usage

```sh
node helpers/createDayFiles.js [date] [language]
```

**Date** (optional):
| Format | Example | Meaning |
|---|---|---|
| `YYYY-MM-DD` | `2026-07-25` | a specific date |
| `MM-DD` | `07-25` | a specific date in the current year |
| _(omitted)_ | | today |

**Language** (optional):
| Value | Meaning |
|---|---|
| `js`, `javascript` | JavaScript only (default) |
| `py`, `python` | Python only |
| `both`, `all` | both languages |
| `py js` | both languages — two separate args work too, in any order |

```sh
node helpers/createDayFiles.js                    # today, JavaScript
node helpers/createDayFiles.js 07-25               # a specific date
node helpers/createDayFiles.js python              # today, Python
node helpers/createDayFiles.js 2026-07-25 both     # both languages, a specific date
node helpers/createDayFiles.js --help              # full usage
```

It never overwrites a file that already exists, so it's always safe to run again.

## How it works

freeCodeCamp's daily challenges live as plain markdown files in their open-source curriculum repo ([`freeCodeCamp/freeCodeCamp`](https://github.com/freeCodeCamp/freeCodeCamp)). The series started **2025-08-11**, one new challenge per day, running through **2026-08-10** — so a given date maps directly to a challenge number, and `helpers/dailyChallenge.js` fetches that challenge's markdown straight from GitHub over `https`, no auth or scraping required.

It then parses out:
- the title and description, converted from markdown into a plain-text comment block,
- the starter function signature, with the body emptied out,
- the real test assertions freeCodeCamp uses to grade the challenge — not a re-typed guess, the actual code.

If the requested date falls outside the 365-day series, or the fetch fails for any reason (offline, GitHub down, etc.), it creates a blank file instead — you're never left without a file to work in.

Running the generated file executes `helpers/runTests.js` (JavaScript) or `helpers/run_tests.py` (Python) against your implementation.
