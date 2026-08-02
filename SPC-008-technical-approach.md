# What's your technical approach?

A closed algebra, and everything else falls out of it.

Application construction is modelled as discriminated unions and branded types. Parse, don't validate. Option types, never sentinels; exhaustive matching; every scale a closed enum. Illegal states are unrepresentable rather than handled, so a whole class of bug is absent instead of caught.

Serialization is canonical and RFC 8785-shaped — byte-stable and human-diffable. The ledger format is the first commit's contract, and the fidelity hierarchy is fixed: ledger format above IR schema above kernel above projections.

State is `fold(ledger)`, with event sourcing at keystroke granularity. The kernel is headless — zero DOM, zero renderer knowledge — and evaluation is topological and glitch-free within a 5ms pulse bound. The artboard is a retained scene graph submitted to a swappable backend, so Canvas2D today becomes WebGL, WebGPU and Metal without touching a creation. Motion is a typed token in the IR, never a CSS string; CSS is an emission target, never an authoring surface. The IR *is* the scripting language — extending a creation means adding IR nodes, so there is no second language and no plugin SDK.

One language reaches every target: Haxe compiled to JavaScript, C++ and an evaluator, byte-identical across all three, with no FFI seam between kernel and canvas.

---
Evidence: `ir_parity` gate — cpp == js == eval byte-identical · README.md §Architecture
