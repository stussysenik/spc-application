# South Park Commons Application

---

## Getting started

**Which best describes where you are in your journey today?** `*`

*To connect you with the right programs and resources, help us understand where you are today. Note that many founders start with us in the -1 exploration phase and then move directly into founding and funding their companies with us.*

> Building, pre-launch — working prototype, no first customer, not yet incorporated.
> (Not the -1 exploration option. If the list has no pre-launch option, take the latest one before launch.)

---

## About You

**Full Name** `*`

> `<PASTE>`

**Email** `*`

> itsmxzou@gmail.com

**Phone number** `*`

> `<PASTE>`

**LinkedIn profile** `*`

> `<PASTE>`

**Where will you be based?** `*`

> San Francisco

**How did you hear about the application?** `*`

- [ ] From an SPC Community Member
- [ ] From an SPC Staff Member
- [ ] Friend (not a current or past SPC member)
- [ ] X / Social Media
- [ ] SPC Blog
- [ ] SPC Event
- [ ] Other

> `<TICK the true one>`

**Please briefly elaborate on the above**

*We'd love to know who referred you, or which account, post, event, or resource led you here.*

> `<PASTE — name the person, the account, the post, or the event. If it was the SPC blog, name the piece.>`

---

## Background and Prior Work

**What personal or professional product, project, or achievement are you most proud of? Please link us to it and briefly tell us about it.** `*`

*Possible examples: gold medal competitive programmer, Division 1 college athlete, led the GPT-3 dev team, built a $500k revenue window washing business in college, etc. Feel free to brag. Keep under 1000 characters.*

> Valoric — a substrate where invalid software cannot be represented. `<LINK>`
>
> Every AI builder charges you for its own failures. Roughly half of Bolt's tokens burn on errors; Figma Make bills 75 credits for a failed prompt. That is not a bug, it is their cost of goods — probabilistic generation is the thing they sell.
>
> I made failure unrepresentable instead. An app is one typed artifact; canvas, source and running program are three projections of it. The model proposes IR behind two gates — schema parse, then graph type-check. A proposal that fails either does not exist, and what does not exist cannot be billed.
>
> 23,024 lines of Haxe compiled to JavaScript, C++ and an evaluator, byte-identical across all three, proven by gate. 64 of 72 gates pass.
>
> It is attempt seven. Six prior repositories in six languages kept the same architecture — which is how I know the IR is load-bearing and not a preference.

**Share 2-3 artifacts that illustrate your ability to do high-quality work.** `*`

*Link and explain any side projects, curiosities, or experiments you've developed that might help us understand how you think or what you're drawn to. Keep under 1000 characters.*

> **1. The repo.** `<LINK>` — `./verify.sh` runs 72 gates and each prints what it did *not* prove. The status line reads 64/72, not "nearly done." The `ir_parity` gate proves cpp == js == eval byte-identical. 49 commits since 26 July 2026, a verified 1,200–1,300 correct lines per day.
>
> **2. The falsifiers.** `<LINK>` — five conditions written before the code that would kill the project, hardest first: if a closed algebra needs escape hatches to express real apps, the core claim dies. I record what would prove me wrong in advance.
>
> **3. The nine-repository post-mortem.** `<LINK>` — nine repos built and studied before this one, six laws extracted: small deterministic kernels finish where maximal scope dies; propose-and-dispose was independently reinvented five times; generate-from-IR beats recover-from-output; work arrives in 1–3 day bursts, so milestones must be burst-sized; gates or death.

---

## Staying in touch

**Regardless of the outcome of your application, would you like to stay in touch with SPC to hear about future events, updates, or interesting roles at SPC companies?**

- [x] Yes

**Anything else to add?**

> **Why now, and why this was impossible two years ago.**
>
> Grammar-constrained decoding became commodity infrastructure, and models became good enough to emit a strict IR rather than prose that resembles code. That is the enabling change. The urgent change is on the demand side: the first cohort of AI-builder users has been burned. Traffic is down 40% at Lovable, 64% at v0, 27% at Bolt since the 2025 peaks. Sub-$50 AI builders retain 23% of gross revenue. The top two complaints are paying for failures and regeneration roulette — every edit risks breaking the last feature.
>
> The incumbents cannot fix either, because probabilistic generation *is* their cost of goods. Their architecture chose their pricing. Removing failure billing removes their margin. The fix is not a better prompt or a better model; it is a compiler, a ledger and a billing seam designed together, before the first commit. That is a rewrite no funded incumbent survives.
>
> **The technical approach.**
>
> A closed algebra, and everything else falls out of it. Application construction is discriminated unions and branded types. Parse, don't validate. Option types, never sentinels; exhaustive matching; every scale a closed enum. Illegal states are unrepresentable rather than handled, so a class of bug is absent instead of caught.
>
> State is `fold(ledger)` — event sourcing at keystroke granularity, append-only, user-owned. Undo, replay, branching, diff and time-travel are reads of that ledger, not features layered on it. Serialization is canonical and RFC 8785-shaped, byte-stable and human-diffable. The kernel is headless — zero DOM, zero renderer knowledge — evaluated topologically and glitch-free inside a 5ms pulse bound. The IR *is* the scripting language, so there is no second language and no plugin SDK. One language reaches every target: Haxe to JavaScript, C++ and an evaluator, with no FFI seam between kernel and canvas.
>
> **The business model.**
>
> $40/month flat, no credits, ever. Open-core: the substrate is open source, the paid tier is the ledger replicated — hosted sync and one-click deploy. For an incumbent, one sold unit costs one or more probabilistic generations and a meaningful fraction fail, so failures are load-bearing revenue. For Valoric, one sold unit costs one bounded proposal plus a deterministic fold. The fold is free, repair is capped at two attempts, and margin is a property of the representation rather than a negotiation with a model provider. We charge for the app staying alive and never for generation.
>
> The bet is 10,000 subscribers at $40 — $4.8M ARR. Ramen is 55 subscribers. Year one is 1,000. First dollars targeted September 2026. Distribution is structural: every creation is a live URL with one-click remix, so each shipped app is an advertisement and each remix is an onboarding. Enterprise arrives without a second product — the append-only, user-owned ledger is the audit log compliance already demands.
>
> **The long-term shape.**
>
> The IR is multiplicative connective tissue. Add a WebGPU backend and every app made last year renders on it. Add a Swift target and every app ships to iOS. Add a CAD or Unreal reader and the same artifact crosses into another industry. Linear effort in engineering, multiplicative growth in what the corpus is worth. The kernel is capped near 8,000 lines and must fit in one mind forever; all growth lives in registries, so new capability is an entry, never an engine flag. The long-term shape is 3M, not a single app — a substrate plus a projection registry. We are not building one company that solves everything; we are building the representation that everything else compiles through.
>
> **Ideas considered and discarded.**
>
> Recover-from-output — repairing model prose after the fact — loses to generate-from-IR because the repair has no ground truth to fold against. Fine-tuning a model to emit better code buys a percentage where a grammar buys a guarantee. A plugin SDK forks the representation the moment someone ships one. Bespoke per-customer surfaces: the posture is IKEA, not bespoke — universal, flat-packed, style as a typed scale inside the IR and the target stack as a registry entry rather than a fork.
>
> **What would kill this, ranked.**
>
> 1. The closed algebra needs escape hatches to express real apps. If an ordinary application requires reopening the space, the core claim dies. This is the one that ends it.
> 2. The split-screen benchmark shows no measurable win on retries-to-valid or behavior-preserved-under-edit. Then determinism is marketing, not architecture.
> 3. The ledger's data proves inert by cohort two. Then the moat is a story and the pricing has no second act.
> 4. Hand-editing the IR cannot feel direct under 100ms. Then the wedge buyer never converts.
> 5. Specs cannot be implemented without heavy correction. Then the lines-per-day arithmetic is wrong. This one has passed once already.
>
> Honest status: a toy as a product, a proof as a mechanism. The distance to serious is work-shaped rather than language-shaped — but it is still distance. The substrate being open source means a well-capitalised incumbent can copy the mechanism. They cannot copy the pricing, because removing failure billing removes their margin.
>
> **Why SPC.**
>
> I am one technical founder. That is the largest risk in this application and I am not going to dress it as focus. I have the -1 side solved — the direction is closed, the architecture has survived six rewrites, and the remaining budget is arithmetic against a measured rate. The 0 side is where I am thin. I need people who have taken a substrate to a first cohort, and a room dense enough that my falsifiers get attacked by someone other than me. Every claim above ships with the observation that would kill it, and I would rather have five of those killed in eight weeks than defend them alone for a year.
