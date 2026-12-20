# David Navarro

**Senior Android Engineer · Software Architecture · Applied AI**

I build Android applications with Kotlin and Jetpack Compose, and use Kotlin Multiplatform where sharing code makes sense. My work spans application architecture, accessible interfaces, testing, and tools that make engineering decisions easier to review.

[Portfolio](https://deiivid.github.io/) · [LinkedIn](https://www.linkedin.com/in/david-navarro-moreno/) · [Technical writing](https://medium.com/@davidnavarrom3)

## Selected engineering work

### [Android Clean Architecture Sample](https://github.com/Deiivid/Android-Clean-Architecture-Sample)

<img src="https://raw.githubusercontent.com/Deiivid/Android-Clean-Architecture-Sample/main/docs/images/catalog-tour-preview.png" alt="Episode detail screen in the Android sample" width="120" align="right">

A reference Android app that makes architecture decisions visible in working code. Feature modules define the boundaries. Immutable UI state and typed failures make loading, pagination and errors explicit in Compose.

- **Architecture.** Follow a feature from the UI through its domain and data layers, and inspect where dependencies point.
- **Verification.** Inspect the JVM and Compose tests, CI workflow, Detekt and KtLint configuration, and coverage setup.

<br clear="all">

### Janus · Personal engineering workspace

<img src="assets/janus-oscura.png" alt="Concept illustration of the Janus city in cyan and gold" width="100%">

### [AI Context Benchmark](https://github.com/Deiivid/ai-context-benchmark)

An Android experiment comparing three ways to give an AI assistant the same requirements: Notion via MCP, a pasted specification, and a versioned specification stored with the code. The repository includes reproducible prompts, context measurements and notes on the trade-offs.

### [ComposeGlass](https://github.com/Deiivid/Glassmorphism-Compose)

A blur modifier for Jetpack Compose with two rendering paths. It uses native `RenderEffect` on Android 12 and later, and a JNI/C++ blur implementation on older versions. The project shows both paths in light and dark mode.

### [Kotlin Multiplatform Portfolio](https://github.com/Deiivid/Deiivid.github.io)

A responsive site that puts Compose Multiplatform for Web/Wasm into practice, from implementation to deployment on GitHub Pages. [See the live site](https://deiivid.github.io/).

## How I approach a change

1. **Make the expected behavior explicit.** Agree on acceptance criteria, including failure and recovery, and record the architecture decisions that affect the change.
2. **Choose verification that fits the risk.** Test domain rules and state transitions close to the code. Use UI tests and accessibility checks for behavior that users experience directly.
3. **Leave a reviewable record.** Keep the specification, checks and evidence close to the implementation. I use AI assistants within that workflow so another engineer can trace the result back to the original decision.
