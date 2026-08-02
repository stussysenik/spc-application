# What are you building?

Valoric is a substrate where invalid software cannot be represented.

An app is not a pile of files. It is one typed artifact — a strict intermediate representation — and the canvas, the source code, and the running program are three projections of that single artifact. The model never writes code. It proposes IR behind two gates: a schema parse, then a graph type-check. A proposal that fails either gate does not exist, and what does not exist cannot be billed.

Every mutation, down to the keystroke, is a typed event in an append-only ledger the user owns. Undo, replay, branching, diff and time-travel are reads of that ledger, not features layered on top of it.

The sentence no incumbent can say: **you cannot be billed for a failure — failures are unrepresentable.**

Built today: 23,024 lines of Haxe compiled to JavaScript, C++ and an evaluator, with byte-identical output proven across all three. 64 of 72 gates passing. The spine is gate-verified end to end — prompt, IR, strict parse, bounded repair, running app, edit with live state surviving, branching version DAG, native compile.

---
Evidence: `./verify.sh` · README.md §Architecture, §Evidence
