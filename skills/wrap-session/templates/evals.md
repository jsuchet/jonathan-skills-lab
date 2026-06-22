# Cognitive Quality Evaluation

Claude's per-session self-assessment. Tracks hallucinations, silent bias, confidence calibration, uncertainty flagging. Append-only. **Most recent on top.**

Each category MUST contain either a concrete instance or the literal "none caught" / "none noticed" / "none" / "calibrated". Default grade is **B**. Grade **A** requires an explicit reasoning line citing specifics. Grade **C** or **D** requires a `Next-session intent` line.

Maintained by `/wrap-session`. Entry format:

```
## YYYY-MM-DD — <session title>
**Hallucinations caught:** facts/files asserted that turned out wrong (cite or "none caught")
**Silent bias detected:** opinions baked in without flagging (cite or "none noticed")
**Uncertainty I should have flagged:** spots I sounded confident but shouldn't have (cite or "none")
**Mistakes I made:** what went wrong and why (cite or "none")
**Confidence calibration:** where overconfident / underconfident (cite or "calibrated")
**Self-eval grade:** A / B / C / D
**Reasoning for grade:** one line; A requires explicit justification
**Next-session intent:** what to do differently (only if C/D)
```

---

<!-- entries below this line -->
