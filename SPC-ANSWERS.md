# South Park Commons Application

Verified counts, 2 August 2026. Sources: `gh api graphql contributionsCollection`,
`gh repo list`, `valoric/status.sh`, `wc -l` over `valoric/**/*.hx`.

| Fact | Value |
|---|---|
| Commits, all of 2025 | 172 across 52 repositories |
| Commits, 1 Jan – 2 Aug 2026 | 4,795 (2,829 public + 1,966 private) across 243 repositories |
| Commits, 1 May – 2 Aug 2026 | 1,331 |
| Repositories created since 1 Jan 2026 | 638 of 733 lifetime |
| Valoric | 23,024 lines Haxe, 49 commits, 154 spec tasks closed / 127 open |
| Emit targets registered | 4 — React, Next, Svelte, Vue; `kernel/verify_emit.sh` green |
| Decisions on the record | 100, dated, each with a confidence and a cost-if-wrong |

---

## Getting started

**Which best describes where you are in your journey today?** `*`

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

> `<PASTE — name the person, the account, the post, or the event. If it was the SPC blog, name the piece.>`

---

## Background and Prior Work

**What personal or professional product, project, or achievement are you most proud of? Please link us to it and briefly tell us about it.** `*`

*Under 1000 characters. Draft below: 985.*

> Valoric — a substrate where invalid software cannot be represented. `<LINK>`
>
> Every AI builder charges you for its own failures. Roughly half of Bolt's tokens burn on errors; Figma Make bills 75 credits for a failed prompt. Failure is load-bearing revenue.
>
> I made failure unrepresentable. An app is one typed artifact; canvas, source and running program are three projections of it. The model proposes IR behind two gates — schema parse, then graph type-check. A proposal failing either does not exist, and what does not exist cannot be billed.
>
> It runs. 23,024 lines of Haxe to JavaScript, C++ and an evaluator, byte-identical, proven by gate. Four stack targets — React, Next, Svelte, Vue — each added as one registry line with the walk unchanged.
>
> Generation scores 10/10 valid on held-out prompts. Then I wrote down why that score was worthless: the IR could not multiply, so a tip calculator was unsayable and a perfect proposer could only fake it. Finding that beat shipping it.

**Share 2-3 artifacts that illustrate your ability to do high-quality work.** `*`

*Under 1000 characters. Draft below: 851.*

> **1. The repo.** `<LINK>` — `./verify.sh` runs the gate set and every gate prints what it did *not* prove. As I write this, `ui/verify_canvas.sh` is red on a 34-character string in my own chrome against a 32-character ceiling. The gates outrank me.
>
> **2. The decision ledger.** `<LINK>` — 100 decisions, dated. Each names who held it, a confidence number, what it costs if wrong, and what it did *not* decide. Three rows are my own interface, vetoed by me at live review.
>
> **3. stussysenik.com/works** — nine shipped surfaces across nine stacks: RAG search, physics visualisations, an iPod emulator, a Web Audio radio. I finish and publish, in public, on a live domain — and I instrument what I ship. `eng-journal` reads my own agent output into ROI and prompt-efficiency scorecards; every rate number in this application is its read, not my estimate.

---

## Founder Fellowship & Fundraising

**Do you have a founding team?** `*` *(dropdown — only one Founder fills out the application)*

> No — solo founder.

**Have you raised any funding or actively fundraised in the last 6 months for this company?** `*`

> No. Not incorporated, no capital raised, no fundraise conducted or scheduled. The work to date is self-funded and the cap table is empty.

---

## The Idea

**What primary problem space(s) are you pursuing and why is it important?** `*`

> **The space: making broken software impossible to express, rather than cheap to fix.**
>
> Start with what a person actually does. They open an AI app builder — Lovable, v0, Bolt, Figma Make — type "a booking page for my studio," and wait. Sometimes a working page comes back. Often what comes back is text that looks like code and does not run. The meter ran either way: these tools bill in credits per attempt, and a failed attempt costs the same as a good one. Figma Make charges 75 credits for a prompt that produces nothing usable.
>
> That is not sloppiness anyone will patch out. It follows from how the tools work. A language model writes source code the way it writes a sentence — one likely word after the next. Likely text is not correct text, so some fraction of every generation is wrong, and that fraction is the product's cost of goods. The pricing model exists to cover it. Two complaints repeat in every review thread, and both trace to the same root: *I paid for failures*, and *changing one thing broke something that worked last week*. Neither is fixable by a better prompt, because the model's output is prose. Prose has no structure to check, so nothing can be verified before the customer is charged for it.
>
> **Why this matters more than a billing gripe.** The failure lands hardest on exactly the people these tools are sold to. A programmer reads a broken output, spots the fault, and repairs it in a minute. A photographer, a clinic owner, a teacher cannot tell a working result from a plausible-looking dead one, cannot repair it, and has no way to know whether the next edit will cost them the thing that already worked. The tools promise that software is now open to everyone, then hand the bill for their own error rate to the group least able to absorb it. Software creation stays gated — the gate just moved from *can you write code* to *can you debug what a model wrote*.
>
> **Valoric removes the failure instead of pricing it.** The model never writes code. An app is held as one structured description — a data structure with a strict schema, not a file of text — and the model's only permitted move is to propose a change to that description. Every proposal passes two automatic checks before anything happens: does it fit the schema, and does the whole app still type-check once the change is applied. A proposal failing either is discarded before it exists, so there is nothing to bill for and nothing to break. Because the app is data rather than text, the visual canvas, the source code, and the running program are three renderings of one object instead of three files that drift apart, and edits append to a log the user owns — which makes undo, history, branching and diff *reads of that log*, not features someone has to build. Flat $40/month, no credits.
>
> This runs today: 23,024 lines, three compile targets proven byte-identical by an automated gate, generation valid on 10 of 10 held-out prompts. The measured ceiling is on the record too — the description cannot yet express arithmetic, so a tip calculator is currently unsayable, and closing that is the current unit of work.
>
> **Why the space is bigger than one builder.** One structured description can be rendered many ways, and each new way is worth the whole library at once. Four web targets — React, Next, Svelte, Vue — are live, and each was one line in a registry with the compiler untouched. Add a Swift renderer and every app ever made in the system ships to iOS; add a WebGPU one and they all render on the GPU. Effort grows by one line, value grows by the size of the corpus. The core stays capped near 8,000 lines and must fit in one person's head permanently; all growth lives in registries. The bet is not one company that solves everything — it is the representation that everything else compiles through.
>
> **Adjacent spaces I would happily be pulled into**, all downstream of the same primitive:
> - **Agentic infrastructure** — an agent that proposes a typed structure instead of a shell command can be checked *before* it acts, not audited after.
> - **Compliance.** Enterprise audit trails are a product nobody wants to build; when every change is an append-only entry, the audit log falls out of the representation for free.
> - **Creator hardware.** A physical surface for direct manipulation — Teenage Engineering posture, 1980s Quantel immediacy.

**What expertise do you have related to this idea? Why are you the right person to work on this?** `*`

> **I have built this exact system seven times, and I wrote down what killed the first six before starting the seventh.**
>
> Six prior repositories in six languages — Haxe, TypeScript, Nim, Common Lisp, Rust, Go. Each one held an app as a structured description rather than as text, and each one died somewhere different. Before writing a line of attempt seven I read all nine of my repositories back and wrote a post-mortem, which produced six rules I now build against: a small kernel that does one thing finishes where a system that tries to do everything dies; propose-and-discard is the architecture rather than a preference, because I arrived at it five separate times without noticing; generating from the structure beats repairing prose after the fact; my work arrives in one-to-three day bursts, so a milestone longer than a burst never lands; and nothing is done until an automatic check says so. Attempt seven is the first one built against a written list of prior causes of death. That is a different kind of experience from seven years inside one company, and for this particular problem it is the more useful kind.
>
> **The judgment worth checking is on the record, dated, and most of it is me ruling against my own work.** Three from the last two weeks:
>
> - **I scored my own generator ten out of ten and then wrote the finding that the score was worthless.** Ten prompts it had never seen, ten valid apps back. But the description had no arithmetic in it — no value could be computed from another value — so a tip calculator was unsayable, and the model had faked one with a hard-coded number that both checks accepted. A perfect generator scores ten out of ten on that vocabulary and still cannot build a tip calculator. The next unit of work became arithmetic, not more surface.
> - **I rejected my own interface three times at live review** — "zero idea how to use this… it wouldn't pass *The Design of Everyday Things*" — and reverted it to unapproved each time while keeping the machinery underneath intact. The checks had proven every law I wrote and said nothing at all about whether a person could use the thing. That is a defect in the checks, not in the taste.
> - **I cut my own plan to serve strangers.** Serving strangers is what makes arbitrary generation mandatory; with one known operator — me, doing paid client work — that requirement disappears and generation moves to the end of the queue. The same day, I cut my own replacement plan for putting three unbuilt subsystems in front of the first invoice.
>
> **I am a design engineer, which is the rarer half of this problem.** The hard part here is not the compiler. A compiler with a surface nobody can stand to use is a research project, and this field is littered with correct systems that no photographer or clinic owner ever opened twice. stussysenik.com/works is nine shipped surfaces across nine different stacks — a RAG search tool, physics visualisations, an iPod emulator, a Web Audio radio — all finished, published, and live. Inside Valoric the interface is held to written typographic law: 11/12/14px type, 24px rows, 1px hairlines, monochrome with colour reserved for state. That law is enforced the same way correctness is — a label one character over its ceiling fails a check and blocks the commit, as one is doing to me right now at 34 characters against a limit of 32.
>
> **I measure before I claim.** I wrote eng-journal — an instrument that reads my own agent output and turns it into cost and efficiency scorecards — before making any statement about my throughput. Every number in this application came out of a command, `gh api` or a gate, not out of memory.
>
> **The rate has a mechanism, and the mechanism is the transferable part.** I did not get faster; I built a factory and then held it to checks. The rules live in one document. Each unit of work is a written specification with the test that will accept it attached. Agents run in parallel lanes against interfaces locked before they start, so two lanes cannot fight over the same seam. Unattended runs commit one verified unit at a time on their own branch and never touch the main one. Nothing is reported as true unless a command printed it that session. It is instrumented like an engine — spend is fuel, verified units are distance, and the number I optimise is cost per kilometre. When one run sat parked for 8 hours 7 minutes while reporting itself healthy, the fix was a wall clock on every unit rather than a retry, because the work state lives on disk and a retry would only have repeated it. The consequence I did not predict is the one that matters most: **the executor became fungible.** Rigor turned out to be a property of the environment — the checks, the reading order, the budgets — not of the model working inside it. That is the part that transfers to a company.
>
> **The rate is the argument.** In all of 2025 I committed 172 times across 52 repositories. Since 1 January 2026: 4,795 commits across 243 repositories, and 638 new repositories created. Since 1 May alone: 1,331 commits. That is not a productivity boast, it is a search. I spent seven months compressing the space of what a substrate could be — nine stacks, six languages, nine post-mortems — and Valoric is where the search stopped. The compounding is visible in the last six days: 154 specification tasks closed in 49 commits, because attempts one through six had already paid for the specification.
>
> **Where I am not the right person:** I have never taken a substrate to a first cohort of users. See the team question.

**What progress have you made on this idea?** `*`

> **Working prototype, gated, not launched. Attempt seven began 26 July 2026.**
>
> - **23,024 lines of Haxe**, compiling to JavaScript, C++ and an evaluator. The `ir_parity` gate proves the three targets byte-identical; it is the whole thesis reduced to one assertion that either passes or does not.
> - **154 spec tasks closed, 127 open**, across 17 tracks. Five complete — face, kernel, ledger, mac, typed-scale. Twelve in flight. The counts are derived at read time by `status.sh`; there is no hand-written status line in the repo.
> - **The emit registry is live and the multiplicative claim is demonstrated.** Four targets — React, Next, Svelte, Vue — each added as one registry line, with the exhaustive walk that produces them byte-unchanged. The walk matches on every node and action constructor with no default branch, so a target missing one is a compile error: the property a template generator structurally cannot have. HTML folds onto the same registry next.
> - **The kernel is headless** — zero DOM, zero renderer knowledge — evaluated topologically, glitch-free inside a 5ms pulse bound, p99 measured at 0.41ms. Serialization is canonical and RFC 8785-shaped, so the ledger diffs in `git`.
> - **A served creation runs.** The daemon serves a live app whose runtime is the kernel it was made with — controls act, state changes, each visitor holds a session. Before that landed, the emitter deliberately *refused* to draw a button, because a drawn control that cannot act is the failure the law exists to forbid.
> - **Generation works and its ceiling is measured.** Ten held-out prompts, 10/10 valid, 0 copied, through a repair loop bounded at two attempts. The honest reading is in the same record: until expressions land, valid ≠ useful. A generated document also found a real parser bug by omitting a key no human would omit — the cheapest fuzzer available.
>
> **What is red right now, by name.** `ui/verify_canvas.sh` fails on a 34-character string in my own chrome against a 32-character ceiling. Direct manipulation is nine tasks from usable; my own last review of it reads "I still cannot do anything other than view what's already up there." Expressions are 7 of 10 tasks in. Every gate prints what it did *not* prove, and there are twelve open ones on the board — three of them waiting on my hands and eyes, not on more code.
>
> Honest status: a proof as a mechanism, a toy as a product. The distance to serious is work-shaped rather than language-shaped — but it is still distance. No first customer yet, not incorporated. The single blocker to the first invoice is a public URL: a domain, TLS, and a process that survives reboot.

**Share links to any artifacts you've built or published related to this idea.** `*`

> 1. **Founder Memo.** `<LINK to published SPC-MEMO.md>` — Since there is no "Anything else" or "Risk" question large enough on this form, I compiled the business model, why now, and the exact falsifiers that would kill this project into a memo. 
> 2. **Valoric — the repository.** `<LINK>` `<make public or send a read-only invite before submitting>` — kernel, gates, `verify.sh`, and the spec ledger. Every gate prints what it did *not* prove.
> 3. **The nine-repository post-mortem.** `<LINK>` — nine repos built and studied before attempt seven, six laws extracted.
> 4. **The decision ledger.** `<LINK>` — 100 dated decisions, each with who held it, a confidence number, the cost if wrong, and what it explicitly did *not* decide. The corrections are in it too.
> 5. **stussysenik.com/works** & **eng-journal.** github.com/stussysenik/eng-journal


**Who are the next 2-3 people you'd want to and could recruit to your team and why?** `*`

> **My working position is that the headcount is one, and I have a record to defend it — so this answer is about where that position stops being true.**
>
> The factory is the team. One law document plus a gated agent loop, running in lanes against locked interface contracts, produces the staff-level output I would otherwise hire for: 154 spec tasks closed against 127 open, three lanes in parallel, unattended runs committing one verified unit at a time. Gates are the loss function and the executor is fungible, so *add a person* and *add a lane* are competing purchases — and so far the lane is cheaper. I would rather be measured against that claim than flattered for it.
>
> Where it breaks is not engineering capacity in the abstract. It is the three surfaces the factory has never once had to hold: a kernel operated for strangers, a system that stays up while I sleep, and a second pair of eyes hostile enough to kill a falsifier I wrote myself. All three hires are engineers, and each owns a track end-to-end — not eight people each holding a fragment, for the same reason the algebra is closed rather than extensible: an unowned seam is where the drift starts.
>
> **1. A founding engineer who has shipped a compiler or a runtime to real users.** Not a compiler researcher — someone who has carried a language or engine through the first thousand external users and knows which invariants survive contact. I have proven I can build a kernel seven times; I have never operated one. This person owns the correctness surface I am too close to, and attacks my falsifiers with intent to kill. I would pull from the Haxe, Roc, Gleam and Zig communities, where people build compilers for love and have already self-selected for taste in small deterministic kernels.
>
> **2. An infrastructure engineer who owns everything from the daemon outward.** The single blocker to my first invoice is not a language feature — it is a public URL: a domain, TLS, and a process that survives reboot. Behind that sit multi-tenant sessions, durable storage of a ledger the user owns, sandboxing for untrusted generated apps, and being awake when I am not. I have built a headless kernel with a p99 of 0.41ms; I have never run one for anyone but myself. I want someone who has operated a small platform personally — the whole stack at a ten-person company, not one tier of it at a five-hundred-person one.
>
> **3. An engineer who owns the generation loop as a measured system.** Proposer, bounded repair, held-out sets, cost per verified unit. It currently scores 10/10 on held-out prompts and I am the one who wrote the finding that the score is worthless — that is exactly the job: build the eval that embarrasses the loop, then keep it embarrassed as the vocabulary grows. Deliberately not a prompt engineer. This is compiler benchmarking — input distribution, gate pass rate, cost per accepted unit — and it is the same instrument discipline as `eng-journal`, pointed at the product instead of at me.
>
> **What I will not hire for**, and this is the load-bearing half. No marketing hire, no growth hire, no one for fundraising or business development. Distribution here is structural rather than a channel — every creation is a live URL with one-click remix, so the loop is an engineering artifact and it belongs to whoever owns the runtime, not to a campaign. Product, interface and taste stay mine; I am a design engineer, and that is the half of this problem I am not buying. And nothing the corpus already produces: a hire is a claim that a share of the work cannot be represented as a law, a spec, or a registry entry — the same test the architecture applies to itself. If it fits in one of those, it is a lane, and a lane is cheaper than a person.
>
> **What the three have in common is not a skill.** Not incorporated, no capital raised, empty cap table, and an architecture that has been rewritten six times and will be rewritten again the day a falsifier fires. That selects hard, and I want it to: the people I am after read the kill conditions in the memo and want in *because* they are written down. Small deterministic kernels attract exactly that person, and it is the only recruiting advantage I have, so it is the one I will use.

---

## Staying in touch

**Regardless of the outcome of your application, would you like to stay in touch with SPC to hear about future events, updates, or interesting roles at SPC companies?**

- [x] Yes

**Anything else to add?**

> Only briefly: **Why SPC**.
>
> The rate is the argument for the -1 side and the evidence against the 0 side. In all of 2025 I committed 172 times. Since 1 January 2026: 4,795 commits across 243 repositories. Seven months of that was search, and Valoric is where it terminated.
>
> The architecture has survived six rewrites, but what that volume does not contain is a single external user. I need people who have taken a substrate to a first cohort, and a room dense enough that my falsifiers get attacked by someone other than me. I have outlined what would kill this idea in the Founder Memo linked above in the artifacts section. I would rather have those assumptions killed in eight weeks at SPC than defend them alone for a year.
