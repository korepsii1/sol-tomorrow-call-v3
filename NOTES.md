# SOL Tomorrow v3 — notes

## Entry
"SOL closes tomorrow at $48–$50: it already knifed through the $59.50 floor and the $72.48→$56.85 flush is $15.63, so the half-measured leg lands at $49.04 — and the dip buyers who paid $68.79 yesterday are already 17% underwater. Wrong if SOL reclaims $59.50 on a 15-minute close."
280 chars, 1 line, gate 1–300.

## Why v2 lost (R2 #396/2,617, 53.9603%)
v2's thesis died in reality: SOL broke its $59.50 invalidation (live $56.85) and BTC broke $47,600 (live $44,388). Its $60.50–$63.00 range now sits above spot, in the stale majority cluster.

## Live facts at build (5 Dec 2026 ~11:24 WIB, CoinGecko + alternative.me)
- SOL $56.85, -15.96% 24h; 7d high $72.48 (Dec 1), Dec 4 close $68.79
- Flush $72.48 -> $56.85 = $15.63 (-21.6%); 38.2% retrace $62.82; 50% retrace $64.67; half-measured leg down $49.04
- BTC $44,388, -14.27% 24h, Dec 5 low $42,615; Fear & Greed 9 (Extreme Fear)

## Advisor vote (6 free advisors, Nvidia decider)
Candidates: A $61–$63 (38.2% retrace), B $48–$50 (half-measured leg), C $64–$66 (50% retrace), E $50–$52 ($50 round number).
- Nvidia (judge model): 1) B 2) E 3) A 4) C
- Groq: 1) B 2) E 3) A 4) C
- Cloudflare: 1) B 2) E 3) A 4) C
- Cohere: 1) B 2) E 3) A 4) C
- OpenRouter: no vote (spent all tokens on reasoning, empty content)
- OVHcloud: no vote (hit length limit; reasoning leaned B/E top, flagged B/E lack explicit invalidation)
B was unanimous #1 among voting advisors. Nvidia's only criticism of B: no explicit invalidation clause — so the submitted text is B + "Wrong if SOL reclaims $59.50 on a 15-minute close." (280 chars total). The H2H below judged this exact submitted text.

## Gate 2 — H2H vs v2 at the judge model: B' wins 4–0
- Nvidia NIM, B' first: B' wins, margin 4
- Nvidia NIM, v2 first: B' wins, margin 4
- OpenRouter glm, B' first: B' wins, margin 4
- OpenRouter glm, v2 first: B' wins, margin 3
Judge's consistent reason: v2 is dead on arrival — its range sits above spot, its "BTC holding $47.6k" premise is already false, and both its invalidation triggers already fired; B' anchors to verified live numbers with a live, untriggered invalidation.

## Build
main.ts written fresh in this session (2 messages), never copied from v2. Standard program: reads entry.txt, validates 1–300 chars + exactly one line + non-blank, writes to /output (or MAKEFUN_OUTPUT_DIR), paths from import.meta.url, no network.
