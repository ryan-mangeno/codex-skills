---
name: review-cpp
description: "Review C or C++ changes for concrete correctness bugs involving lifetimes, undefined behavior, concurrency, and regressions."
---

Trace ownership, aliasing, and views across API boundaries. For concurrent code, examine shared state, synchronization, cancellation, and shutdown ordering. Consider integer and bounds assumptions and compiler/platform dependencies when relevant. Report actionable findings in severity order with file locations, a triggering scenario, and the user-visible effect. Distinguish demonstrated issues from unresolved questions.
