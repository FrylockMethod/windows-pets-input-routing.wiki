FrylockMethod is a practical method for human–AI collaboration, turning vague problems into evidence-backed handoffs.

This repository documents one real example: a Windows Pets input-routing defect that began as “the pet doesn’t click” and was narrowed to an exact 356×320 routing boundary inside a live 730×1440 overlay.

The goal was not to guess the internal cause or force a fix from outside the product. It was to preserve evidence, eliminate false leads, identify the observability boundary, and leave the next engineer a map instead of a mystery.

Along the way, the workflow emphasized:

* smallest discriminating tests,
* explicit separation of observation, inference, and hypothesis,
* preservation of negative and failed experiments,
* reversible changes with restoration proof,
* privacy-preserving public evidence,
* and multi-agent collaboration without sacrificing independent judgment.

Result: a vague UI symptom became a narrow engineering question with a reproducible boundary and a defined next evidence requirement.