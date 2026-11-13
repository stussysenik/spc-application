# Valoric: Founder Memo

**Why now, and why this was impossible two years ago.**

Grammar-constrained decoding became commodity infrastructure, and models became good enough to emit a strict IR rather than prose that resembles code. That is the enabling change. The urgent change is on the demand side: the first cohort of AI-builder users has been burned. Traffic is down 40% at Lovable, 64% at v0, 27% at Bolt since the 2025 peaks. Sub-$50 AI builders retain 23% of gross revenue. The top two complaints are paying for failures and regeneration roulette.

The incumbents cannot fix either, because probabilistic generation *is* their cost of goods. Their architecture chose their pricing. The fix is not a better prompt or a better model; it is a compiler, a ledger and a billing seam designed together, before the first commit. That is a rewrite no funded incumbent survives.

**The technical approach.**

A closed algebra, and everything else falls out of it. Application construction is discriminated unions and branded types. Parse, don't validate. Option types, never sentinels; exhaustive matching; every scale a closed enum. Illegal states are unrepresentable rather than handled, so a class of bug is absent instead of caught.

State is `fold(ledger)` — event sourcing at keystroke granularity, append-only, user-owned. Undo, replay, branching, diff and time-travel are reads of that ledger, not features layered on it. Serialization is canonical and RFC 8785-shaped, byte-stable and human-diffable. The kernel is headless — zero DOM, zero renderer knowledge — evaluated topologically and glitch-free inside a 5ms pulse bound. The IR *is* the scripting language, so there is no second language and no plugin SDK. One language reaches every target: Haxe to JavaScript, C++ and an evaluator, with no FFI seam between kernel and canvas.

**The business model, and the order it actually happens in.**

The pricing law was designed before the first commit and has not moved: $40/month flat, no credits, ever; repair capped at two attempts; the fold free. We charge for the app staying alive and never for generation. Open-core — the substrate is open source and the paid tier is the ledger replicated, hosted sync and one-click deploy. For an incumbent, one sold unit costs one or more probabilistic generations and a meaningful fraction fail, so failures are load-bearing revenue. For Valoric one sold unit costs one bounded proposal plus a deterministic fold, so margin is a property of the representation rather than a negotiation with a model provider.

The sequence is deliberately unglamorous, because I corrected my own plan twice for being idealistic. **First revenue is delivered work, not subscriptions.** I operate the instrument for paying clients of my own agency, and each paid job is allowed to name exactly one demand on the substrate — a client requirement is dated and falsifiable where a roadmap item is neither, so the customer holds the map. Three retainers is roughly a hundred subscriptions, which means act one no longer depends on the thousand-superfan loop landing first; that dependency, not the build rate, was the weak link in my original arithmetic. **Then the same object at self-serve scale**, which is what the $40 buys. *Enterprise-ready* means delivery, public hosting, encryption at rest and an audit read — never signup, SSO, tenancy or a billing surface, because every one of those requirements exists only to serve strangers, and I am not serving strangers yet.

Distribution stays structural: every creation is a live URL with one-click remix, so each shipped app is an advertisement and each remix is an onboarding. The audit log arrives without a second product — the append-only, user-owned ledger already is one. The horizon number is unchanged and stays a horizon: 10,000 subscribers at $40 is $4.8M ARR; ramen is 55.

**The long-term shape.**

The IR is multiplicative connective tissue. Add a WebGPU backend and every app made last year renders on it. Add a Swift target and every app ships to iOS. Add a CAD or Unreal reader and the same artifact crosses into another industry. Linear effort in engineering, multiplicative growth in what the corpus is worth. The kernel is capped near 8,000 lines and must fit in one mind forever; all growth lives in registries, so new capability is an entry, never an engine flag. The long-term shape is 3M, not a single app — a substrate plus a projection registry.

**Ideas considered and discarded.**

Recover-from-output — repairing model prose after the fact — loses to generate-from-IR because the repair has no ground truth to fold against. Fine-tuning a model to emit better code buys a percentage where a grammar buys a guarantee. A plugin SDK forks the representation the moment someone ships one. Bespoke per-customer surfaces: the posture is IKEA, not bespoke — universal, flat-packed, style as a typed scale inside the IR and the target stack as a registry entry rather than a fork.

**Corrections on the record.** 

Every direction change is dated, kept, and carries who was wrong. Four that changed what I built:

- **The scorecard.** Generation hit 10/10 valid; I recorded that the number was meaningless because the IR could not compute, and reordered the roadmap to expressions instead of chrome.
- **The face.** Three live reviews, three vetoes of my own interface, each reverted to unapproved. The lesson written down was that the gates proved laws and skipped usability, so the defect was in the gates.
- **The customer.** "v0 for strangers" was cut in favour of delivering client work myself, because a known operator deletes the expensive half of the requirements. Its replacement plan was cut the same day for putting three unbuilt subsystems in front of the first invoice.
- **The stack.** I asked whether to move to Rust or TypeScript and answered no on mechanism rather than loyalty: emitting other languages is a property of the emitter registry, not of the host language, so a second stack buys zero targets and costs the byte-parity gates that are the actual proof.

**What would kill this, ranked.**

1. The closed algebra needs escape hatches to express real apps. If an ordinary application requires reopening the space, the core claim dies. This is the one that ends it.
2. The split-screen benchmark shows no measurable win on retries-to-valid or behavior-preserved-under-edit. Then determinism is marketing, not architecture.
3. The ledger's data proves inert by cohort two. Then the moat is a story and the pricing has no second act.
4. Hand-editing the IR cannot feel direct under 100ms. Then the wedge buyer never converts.
5. Specs cannot be implemented without heavy correction. Then the lines-per-day arithmetic is wrong. This one has passed once already.

Honest status: a toy as a product, a proof as a mechanism. The substrate being open source means a well-capitalised incumbent can copy the mechanism. They cannot copy the pricing, because removing failure billing removes their margin.
