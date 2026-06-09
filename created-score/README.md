# created-score — prioritize features with CR/EATED

A [Claude Agent Skill](https://www.anthropic.com/news/skills) that scores a product feature —
or ranks a list of them — with the **CR/EATED** framework, so you can sequence work by value
against the cost that actually bites.

CR/EATED reads as a fraction — suitability over cost:

> **(Cost of Delay + Relevance) ÷ (Entities + APIs + Testing + Experience + Doubt)**

Each axis is scored 1–5. The aggregate is read against **~1 = break-even**: above 1, value
outweighs cost; below 1, cost outweighs value. You get a score per axis with a one-line
justification, the aggregate, and — importantly — the unknowns that would change the result
if they broke the other way. It produces **a sequence to argue with, not a verdict**.

Full framework write-up: <https://discovery.dotrequirements.io/posts/created-framework>

## Install

See the [repo README](../README.md) for per-surface install steps (claude.ai upload, or
copying the `created-score/` folder into `~/.claude/skills/` for Claude Code / Desktop).

## Using it

Give it as much or as little as you have — it scores from whatever you provide and is upfront
about what it's assuming.

- **One feature:** *"Score this with CR/EATED: a 'remember me' checkbox on the login form;
  users keep asking why they have to log in every time."*
- **A list to rank:** paste several features; it returns a table sorted by score, highest
  first, and names the assumptions that — if you'd score them differently — would reorder the
  list.
- **Push back:** disagree with a score? Tell it which input is wrong (*"cost of delay is
  higher — a competitor just shipped this"*) and it re-scores.

If you're in Claude Code with a codebase open, it'll use the code to ground the cost axes; if
you're just pasting a description, it scores from that and folds the uncertainty into the
Doubt axis. Either way, the reasoning is meant to be questioned.

## What CR/EATED measures

| Axis | Asks |
| --- | --- |
| **C** — Cost of Delay | Should we work on this *now*? What does waiting cost? |
| **R** — Relevance | Should *we* work on this? Does it fit the product and this moment? |
| **E** — Entities | How much new complexity in the domain model? |
| **A** — APIs | How much change at the system's boundaries and seams? |
| **T** — Testing | How hard is it to validate the change works? |
| **E** — Experience | How much new behavior for users? |
| **D** — Doubt | How uncertain are the readings above? |

Scores are **relative** (1 = very low, 3 = significant, 5 = very high) and the output orders
the inputs to your decision — it doesn't make the decision for you.

---

CR/EATED is a framework from [dot•requirements](https://dotrequirements.io). This skill is a
convenience wrapper around it; the [framework post](https://discovery.dotrequirements.io/posts/created-framework)
is the canonical reference.
