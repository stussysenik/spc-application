# Why this? Why now?

Sub-$50 AI builders retain 23% of gross revenue. The top complaint across all of them is paying for failures — roughly half of Bolt's tokens burn on errors; Figma Make charges 75 credits for a failed prompt. The second is regeneration roulette: every edit risks breaking the last feature. Since the 2025 peaks, traffic is down 40% at Lovable, 64% at v0, 27% at Bolt.

The incumbents cannot fix this, because probabilistic generation *is* their cost of goods. Their architecture chose their pricing. Removing failure billing would remove their margin.

Why it is possible now and was not two years ago: grammar-constrained decoding became commodity infrastructure, and models became good enough to emit a strict IR rather than prose that resembles code. Why it is urgent now: the first cohort of AI-builder users has been burned, so the wedge buyer exists and is nameable — the iteration victim who got 80% done, watched the model break it, and pays because their app must stay alive after creation.

Why nobody has done it: the fix is not a better prompt or a better model. It is a compiler, a ledger and a billing seam that must be designed together, before the first commit. That is a rewrite no funded incumbent survives.

---
Evidence: README.md §The wound · DOCS/VALORIC.mdx §3
