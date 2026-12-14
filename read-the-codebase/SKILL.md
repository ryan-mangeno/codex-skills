---
name: read-the-codebase
description: "Orient someone in an unfamiliar repository or trace where a feature, command, or request is implemented."
---

Start from the actual entry point or build target. Follow the smallest useful call chain through configuration, state, and side effects. Name the files that own the relevant behavior and link to their definitions. Show where to change the feature and where its behavior is verified, when present. Call out generated code and external boundaries so the reader knows what they can inspect locally.
