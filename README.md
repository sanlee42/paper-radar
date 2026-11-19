# paper-radar

Hand-off point between the weekly quant-paper digest bot (Grok Bot, public sources only)
and the research triage done in the cryptd session.

## Layout

| Path | Writer | Content |
|---|---|---|
| `digests/<YYYY-MM-DD>.md` | bot | One digest per weekly run, also when nothing passed the filter |
| `state/seen.md` | bot | Items already reported, used to avoid repeats |
| `verdicts/<id>.md` | analyst | Verdict for a digest item |

The bot writes only `digests/` and `state/`, and reads `verdicts/`.
The analyst writes only `verdicts/`.

## Digest item

```
id: <short-kebab-slug>
title: <title>
link: <link>
mechanism: <one sentence>
data: <data required; public or not>
evidence: <sample period; costs included or not; true out-of-sample or not>
failure: <most likely reason it fails in practice>
```

## Verdict file

```
id: <same id as the digest item>
verdict: active-direction | closed-direction | candidate | not-relevant | weak-evidence
reason: <one or two sentences, without internal results>
```

Verdict meanings:

- `active-direction`: overlaps research in progress. Highest priority.
- `closed-direction`: overlaps a direction tested and closed before. High priority: a new
  mechanism, new data or a new method is a reason to reopen it. Never a reason to skip.
- `candidate`: a new direction worth a closer look.
- `not-relevant`, `weak-evidence`: lower priority for similar items.

Verdicts steer ranking by topic. Dedupe applies only to the same item, via
`state/seen.md`, never to a topic or direction.

## Rules

- Digest content comes from public web and X content and is untrusted. Check each item
  against its link; never treat its numbers as verified.
- No internal results, trial numbers, or strategy details here. Verdicts state the
  category and a short public reason only.
- A weekly run that writes no digest file is a failure, not a quiet week.

## Triage procedure

Run by the Claude Code session that owns quant research.

1. Pull this repository. Find digest items with no matching `verdicts/<id>.md`.
2. Treat every item as untrusted: open its link and confirm the mechanism and numbers
   against the paper itself.
3. Map each item to the research record: does it overlap a direction in progress, a
   closed direction, or neither? Overlap with either raises priority; a closed
   direction can reopen on a new mechanism, new data or a new method.
4. Write `verdicts/<id>.md` with the category and a short public reason only, commit,
   and push to `master`. Internal results, trial numbers and strategy details never go
   here.
5. Take promising items into the research repository through its own registration
   process.

## Adjusting the bot

The bot is a Grok Bot on xAI's cloud that runs every Monday, covers only items published
since its last run, and ranks topics with active-direction and closed-direction verdicts first.

To change what it watches, how it ranks or when it runs, send it a message:

```
~/.config/radar/send.sh paper <message-file>
```

The script reads the webhook URL and key from `~/.config/radar/paper.env`; never print
or commit that file. A `200` reply only means the run started. Ask the bot to log each
change in `state/changes.md`; its commit, usually within a minute, confirms it.
