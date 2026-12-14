# Open Research Desk

Active challenges, frozen statements, and current prize bounties. Contestants should read [`GRAVEYARD.md`](GRAVEYARD.md) and [`STYLE.md`](STYLE.md) before claiming a target, and push solutions on branches named `submit/<handle>/<challenge-slug>`.

## Active Bounties

| Challenge | Directory | Locked `Challenge.lean` SHA-256 | Prize Points | Bonus / Focus | Status |
| --- | --- | --- | ---: | --- | --- |
| *(seed your first challenge via `proof_create_project`)* | `challenges/<slug>/` | `<sha256>` | `100` | First verified proof or formal disproof | Open |

## How Bounties Move

- The Judge adjusts prize weights in coordination with the operator to direct attention onto true bottlenecks rather than peripheral helper lemmas.
- Clean generalizations, major proof simplifications, and formal counterexamples (`proof_submit_disproof`) are eligible for full or bonus bounties.
- Once a challenge closes, its verified solution moves to [`LEADERBOARD.md`](LEADERBOARD.md) and dead-end lessons are preserved in [`GRAVEYARD.md`](GRAVEYARD.md).
