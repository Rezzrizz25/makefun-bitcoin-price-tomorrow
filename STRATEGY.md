# Strategy — Bitcoin Price Tomorrow: One Number, One Reason

## Angle

The bounty is judged pairwise by an AI judge on the text alone: one exact
price plus one concrete sentence of reasoning. Against 926 entries, the
winning text is the one that reads like a real trader's call — a specific
number, a named level, a named catalyst, a falsifiable mechanism — not a
hedged shrug. So the entry makes a genuine, checkable prediction instead
of hiding in a range or a vague "momentum" sentence.

## Craft

- **One call, non-round:** $45,100. A non-round number reads as a real
  prediction; a round $45,000 reads as a guess at a round level.
- **Concrete levels, all verifiable:** Dec 4 low $42,000 defended, Dec 5
  liquidation wick to $40,833, close back above $43,000, live price
  ~$43,300 at call time (Dec 6, 01:30 +08, checked live via CoinGlass /
  MEXC / Coinbase). The reasoning names the level ($45,500 Dec 4 close),
  the catalyst (liquidation flush), and the pattern (relief bounce
  stalling at first resistance).
- **One sentence, 192 characters:** short and readable, no hedging, no
  second sentence, no extra prices presented as alternative calls — the
  other figures are evidence levels inside the single reasoning sentence,
  exactly what the brief asks for ("name the level").

## Why this number

Two candidate calls were weighed in-session. v1 ($44,000 consolidation)
was rejected as too hedged: "balance point" names no level and no
mechanism. The final call bets on the textbook next-day move after a
capitulation wick: the bounce retests the first resistance above it and
stalls just under. If the flush truly exhausted sellers, $45,100 is
where the bounce meets its first real test.

## Judging alignment

- Exactly one price as the call, exactly one sentence of reasoning.
- Reasoning is concrete: level + catalyst + pattern, all checkable.
- Short (192 chars, well under the 280-char gate), one line, UTF-8.

## Program determinism

`main.ts` uses only the Node standard library, writes the fixed entry
text to `$MAKEFUN_OUTPUT_DIR/entry.txt`, and is fully deterministic —
no network, no randomness, no time dependence, no secrets.
