<div align="center">

# Swift Rewrite Initiative

**Fast. Safe. Efficient for humans and AI. Everywhere.**

*An open-source initiative to grow Swift into the closest fast and safe alternative for systems, server, embedded and cross-platform software.*

**English** · [Русский](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.ru.md) · [简体中文](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.zh-CN.md) · [Español](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.es.md) · [Português](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.pt-BR.md) · [日本語](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.ja.md) · [한국어](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.ko.md) · [Deutsch](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.de.md)

</div>

---

## Why we exist

The industry has finally agreed on something important: **memory safety is not optional.** Buffer overflows, use-after-free and data races have cost us decades of vulnerabilities, outages and wasted engineering time. Governments, security agencies and large companies now openly recommend memory-safe languages for new code and for rewriting critical components.

And the stakes just went up. **We have entered the era of AI-assisted attacks.** LLMs and autonomous coding agents can now read, fuzz and probe code at a scale no human team could match. The number of vulnerabilities discovered every day is growing fast, and it will keep growing. Every memory-unsafe parser, driver and network service is now being examined by tireless machines, by defenders and attackers alike. In this world, a whole class of bugs that the compiler can rule out is not a nice-to-have. It is the baseline.

Rust deserves enormous credit for leading the shift to safe systems programming. It proved that a language can be safe *and* fast, without a garbage collector, and it changed what developers expect from their tools. Rust is a safe language, without question. So is Swift.

But one answer is not enough. A healthy ecosystem needs **choice**. Different teams, different domains and different people need different trade-offs. We believe Swift is the closest, most practical alternative on that path, and that it is badly underrepresented outside the Apple world.

**Swift Rewrite Initiative exists to change that.**

## What we believe

### 1. Safety should be the default, not a reward for suffering
Swift is memory-safe by default. Bounds are checked, values are initialized, optionals replace null pointers, `switch` over enums is exhaustive, and since Swift 6 the compiler can prove the absence of data races at compile time. You get strong guarantees without fighting the language for them, and the code an attacker or an AI scanner can break is reduced to small, explicit `unsafe` islands.

### 2. Performance without a garbage collector
Swift compiles to native code through LLVM. It uses deterministic reference counting instead of a tracing GC, so there are no stop-the-world pauses. When you need full control, Swift gives you value types, noncopyable types (`~Copyable`), explicit `borrowing` / `consuming` ownership, and `Span`-based zero-copy access to memory.

### 3. A safe language that is cheap for AI to write
More and more code is now written by coding agents, and the language they write in has a real cost: **tokens, context window and time to a working solution.**

In our experience, agents reach a compiling, correct solution in Swift with less back-and-forth than in Rust. Rust's ownership and lifetime rules, trait bounds and verbose error types are powerful, but for an agent they often mean extra compile-fix iterations and long diagnostics that eat the context window. Swift's type inference, simpler ownership model for everyday code, and straightforward `throws`-based error handling tend to converge faster. Fewer iterations mean **faster delivery and lower inference bills.** *(This advantage is smaller for Embedded Swift, where code is closer to the metal and needs more explicit care. We intend to measure all of this and publish reproducible benchmarks.)*

Go is probably even cheaper for an agent to write. But Go does not prevent data races at compile time: its race detector only catches races that happen during a test run, and a race on an interface, slice or map can corrupt memory. Nil pointer dereferences remain a runtime crash, and there are no exhaustive enums to make sure every case is handled. Swift sits at the sweet spot: **close to Go in AI efficiency, close to Rust in safety guarantees.**

### 4. Readable where humans still review
A growing share of code is now reviewed by independent AI agents rather than read line by line by people. But many systems still require a human to look at the code: security-critical components, regulated industries, safety-related firmware, audits and incident investigations. There, **readability is a safety feature.** Swift was designed to be clear, so a human reviewer can understand what the code does, and what an agent changed, quickly and with confidence. Safety that only experts can read is fragile safety.

### 5. Interop beats isolation
Nobody rewrites the world in one day. Swift talks directly to **C** and **C++** without hand-written bindings (Swift's `Span` now bridges directly with C++20 `std::span`), and has growing interop with **Java**. That makes Swift ideal for *incremental* rewrites: replace one module at a time, keep shipping.

### 6. Swift is not just for Apple
Swift is open source (Apache 2.0) and runs on **Linux, Windows, Android, WebAssembly and microcontrollers**. It builds fully static Linux binaries, powers production servers, and with **Embedded Swift** fits into tiny firmware images. Real-world results are already public on swift.org:

- [Swift at Apple: migrating the Password Monitoring service from Java](https://www.swift.org/blog/swift-at-apple-migrating-the-password-monitoring-service-from-java/)
- [Swift at Apple: migrating the TrueType hinting interpreter from C](https://www.swift.org/blog/migrating-truetype-hinting-to-swift/): a security-critical parser rewritten in memory-safe Swift, running on average 13% faster than the C code it replaced
- [Swift at scale: building the TelemetryDeck analytics service](https://www.swift.org/blog/building-privacy-first-analytics-with-swift/)
- [Bringing Goodnotes to the web with Swift and WebAssembly](https://www.swift.org/blog/bringing-goodnotes-to-web-with-swift/)

The language is ready. The ecosystem simply has not caught up yet. That is the gap we want to close.

### 7. Progressive disclosure of complexity
With AI assistants, people no longer learn a language only from books; they learn it by working with an agent on real tasks. Swift fits this well: simple code reads like pseudocode, and the advanced tools (manual memory layout, SIMD, noncopyable types, bare-metal code) appear only when you actually need them.

### 8. Alternative, not enemy
We are not here to fight Rust. We are here to make sure developers have a **second strong option** for fast and safe software. Competition between good languages pushes both forward. We will learn from Rust, borrow good ideas, and give credit where it is due.

## What we do

- **Rewrite critical building blocks in Swift.** Parsers, serialization formats, compression, cryptography wrappers, networking, CLI tools, drivers. Starting with the libraries that unlock the most downstream projects, and those most exposed to untrusted input.
- **Invest in Embedded Swift.** Embedded Swift is a young effort, and it is evolving fast: every release brings more of the full language to microcontrollers (Swift 6.4 added general `any` types and richer error handling). We believe it is the right direction for the whole ecosystem: one safe, modern language from the cloud down to the firmware. We will build the libraries, drivers, examples and tooling it needs, report issues upstream, and grow it together with the Swift community.
- **Grow the cross-platform ecosystem.** Libraries that work on Linux, Windows, Android, WebAssembly and embedded targets, not only on Apple platforms.
- **Make Swift agent-friendly.** Clear APIs, good DocC documentation and examples that help both humans and coding agents produce correct Swift on the first try.
- **Document the path.** Migration guides from C, C++ and other languages, benchmarks (including AI token and iteration costs), and honest comparisons, including where Swift is not yet the right choice.
- **Lower the entry barrier.** Templates, starter kits and "good first issue" tasks for people who want to contribute to systems-level Swift.
- **Tell the story.** Articles, talks and showcases that prove Swift is a serious choice beyond app development.

## Projects

| Project | Description | Status |
|---|---|---|
| [SwiftEmbeddedFlatBuffers](https://github.com/nikolay-kapustin/SwiftEmbeddedFlatBuffers) | FlatBuffers for Embedded Swift | Active |
| [SwiftEmbeddSerialization](https://github.com/nikolay-kapustin/SwiftEmbeddSerialization) | Serialization for Embedded Swift | Active |
| *Your project here* | [Propose a rewrite](#get-involved) | |

**Before you rewrite, look around.** Great Swift libraries already exist, and we would rather build on them than duplicate them:

- [Swift Package Index](https://swiftpackageindex.com): the searchable index of Swift packages, with platform and Swift version compatibility for each.
- [awesome-swift (Wolg)](https://github.com/Wolg/awesome-swift) and [awesome-swift (matteocrippa)](https://github.com/matteocrippa/awesome-swift), including its [AI section](https://github.com/matteocrippa/awesome-swift#ai).

## Our principles for every project

1. **Safe by default.** `unsafe` code is minimal, isolated, documented and justified.
2. **Measured, not claimed.** Performance statements come with reproducible benchmarks.
3. **Cross-platform first.** Linux support is mandatory; Windows, Android, Wasm and Embedded where it makes sense.
4. **Tested and documented.** Every public API has tests and DocC documentation.
5. **Permissive licensing.** Apache 2.0 or MIT, so anyone can adopt the work.
6. **Respectful community.** We welcome everyone, including Rust, C and C++ developers. Especially them.

## Get involved

- ⭐ **Star** the projects you find useful. Visibility matters.
- 🛠 **Contribute** code, tests, benchmarks or docs.
- 💡 **Propose a rewrite:** open a discussion describing a library or tool that should exist in Swift.
- 📣 **Spread the word:** write about your experience with Swift outside the Apple ecosystem.
- 🤝 **Bring your project** under the initiative. See [how to join the organization](https://github.com/SwiftRewriteInitiative/.github/blob/main/JOINING.md) for the checklist.

> *Fast and safe software should not have a single answer. Let's build the second one together.*

---

<sub>Swift Rewrite Initiative is an independent community effort and is not affiliated with Apple Inc. or the Swift project. Swift and the Swift logo are trademarks of Apple Inc.</sub>
