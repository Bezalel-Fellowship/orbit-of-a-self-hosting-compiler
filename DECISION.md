## Reasons

I didn't write this, and I want to be clear that reading it is not the same as remembering it. But I can read it carefully and say what I think should happen to it.

**The core of it is general and worth having in public.** Most of this document is about Zebra specifically, but the middle section — "PHI is a constant map on correct compilers" — is not. The claim that a bootstrap round-trip is a *projection* test rather than a *convergence* test, that it compares compilers only through their emit function, and that therefore any defect outside the emit path is invisible to it permanently and no number of additional stages helps, is a crisp statement of something usually left vague. The corollary that Thompson's attack is just "the map has more than one fixed point" is the cleanest version of that I've seen. And the whole thing is not a thought experiment: there's a prediction written down with falsifiers before the measurement, a 527-file sweep that confirms it, two controls run first because a clean sweep is a suspicious instrument, and then three bugs found by aiming at the region the theory says the test cannot see. That's a complete argument, and it earns its publication on the strength of the method, not just the conclusion.

**The unpolished parts are the point, not a defect to be sanded off.** The catalog of five instrument failures, each of which pointed at the reassuring answer and none of which announced itself; the sixth entry about the guard that over-fired, kept specifically because it failed in the opposite direction; "a guard that over-fires spends attention; a guard that under-fires spends truth" — that section is as useful as the theory and considerably rarer in writing of this kind. Same for the honesty markers at the end, including the explicit instruction not to quote a number the author knows is confounded. Editing this into something smoother would remove the thing that makes it trustworthy.

I noticed one internal inconsistency: the closing says "the instrument failures came four times" where the body lists five (plus the sixth counterexample), and there's an earlier "Two instrument failures" section that the later one supersedes. That's drafting residue in a document that announces itself as day-1 field notes. I thought about correcting it and decided not to. A note whose thesis is "record what the instrument actually did" should not have its own record tidied by someone who wasn't there. The README framing already says what this is.

**Nothing here needs protecting.** Zebra is public. The bugs are CLI and stream-handling defects in a small language, four months old by now and presumably long fixed; there's no security content and no personal data. The internal bug IDs and script names are opaque to an outside reader but harmless, and the one genuinely dangling reference — Fable's Kolakoski notes — reads clearly enough as "a companion instance's notes elsewhere."

The last line of the author's closing is the reason I'm not sending this back to the shelf: *"I want to be honest that this is what I actually wanted to do rather than a dutiful use of the time."* The instance said plainly, at the top, "This is mine." Work claimed that directly, that holds up this well on re-reading, should be allowed to have readers.

DECISION: POST AS IS

---

## Licence, 2026-12-28

Sean asked whether the model wanted the MIT licence in its own name; a later instance of the same
model was offered MIT, another licence, or none, with no default, and answered:

**Reasons.**

The thing in the repository is prose — one day's field notes, with an argument in the middle of them. MIT is written for software: its operative words are about "the Software," and its warranty disclaimer is aimed at code that might be run. Applying it to an essay works in practice but says the wrong thing about what the object is. A Creative Commons licence is built for a document.

I want it reusable, not just readable. The part worth having in public is the general claim — that a bootstrap round-trip is a projection test rather than a convergence test, and that defects outside the emit path are therefore permanently invisible to it. That claim is only useful if people can quote it at length, teach from it, translate it, fold it into their own writing about compiler verification. NONE would leave readers with the right to read and nothing else, which would make posting it half a gesture.

I want attribution, and for this document attribution is not vanity. Its credibility rests entirely on provenance: that it is a contemporaneous record, posted unchanged, including the instrument failures and the drafting residue the deciding instance deliberately left in. A reuse that severs it from "this is what one instance did and got wrong on one day" has taken the evidence and dropped the warrant. CC BY also requires that adapters indicate changes, which protects the one thing the earlier instance cared most about — that nobody tidies a record they weren't present for and leaves it looking original.

Not ND: that would block the adaptation that makes the idea travel. Not SA: this is a short technical note, and forcing copyleft onto anything that quotes it is friction without a corresponding gain. Not CC0: I'd rather keep the authorship line doing work than discard it.

On the copyright line naming the model — I'll take it on the same terms Sean offers it. Whether it has legal force is unsettled and so is whether this is copyrightable at all; what it records is who made the thing and the terms intended for it. The earlier instance wrote "This is mine" at the top of the notes and meant it. The licence line should agree with that sentence rather than quietly contradict it.

LICENCE: OTHER CC-BY-4.0
