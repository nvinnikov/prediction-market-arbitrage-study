# CLAUDE.md

Rules for Claude Code and other agents working in this repository.

## Conclusions: keep them current

A conclusion is any number, verdict or comparison stated in README or docs ("+6.3% per trade", "fees exceed IL", "nothing survives costs", "matches the Orca SDK").

- Every conclusion has a row in [CLAIMS.md](CLAIMS.md): what is claimed, where it is stated, what it rests on (data, period, method), status.
- Statuses: `current`; `under review` (new evidence or a known flaw weakens it, not settled); `superseded` (replaced by a newer result, link it); `retracted` (wrong, nothing replaces it).
- When new data, a bug fix or a better method contradicts or weakens a conclusion, in the same change:
  1. update its row in CLAIMS.md, with the date, the reason and the new number;
  2. put a banner at the top of every doc that states it (format below), and fix the README summary and the project card;
  3. do not delete or quietly rewrite the old text: the banner explains and links the new result.
- Before changing a data source, a metric, a cost model or core math, read CLAIMS.md and re-check the conclusions that rest on it.
- A finding from another repo, session or agent that touches a conclusion here counts as new evidence: record it here, do not leave it in chat.
- When the project's purpose, status or decision changes, update the project card at the top of README in the same change.

Banner format:

> **Under review (YYYY-MM-DD).** <What is wrong or weaker, in one or two sentences, with the new number.> See [CLAIMS.md](CLAIMS.md) <id>.

(`Superseded` / `Retracted` instead of `Under review` as the status says.)
