<div align="center">

# Swift Rewrite Initiative

**快速。安全。对人类和 AI 都高效。无处不在。**

*一项开源倡议，旨在让 Swift 成为系统、服务器、嵌入式和跨平台软件领域最接近的快速且安全的替代选择。*

[English](https://github.com/SwiftRewriteInitiative) · [Русский](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.ru.md) · **简体中文** · [Español](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.es.md) · [Português](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.pt-BR.md) · [日本語](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.ja.md) · [한국어](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.ko.md) · [Deutsch](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.de.md)

</div>

---

## 我们为何存在

业界终于在一件重要的事情上达成了共识：**内存安全不是可选项。** 缓冲区溢出、释放后使用（use-after-free）和数据竞争，几十年来给我们带来了无数漏洞、故障和浪费的工程时间。各国政府、网络安全机构和大型企业如今都公开建议在新代码以及重写关键组件时使用内存安全的语言。

而风险刚刚进一步升级。**我们已经进入了 AI 辅助攻击的时代。** LLM 和自主编码智能体能够以任何人类团队都无法企及的规模阅读、模糊测试和探测代码。每天发现的漏洞数量正在迅速增长，并且还会持续增长。每一个内存不安全的解析器、驱动程序和网络服务，如今都在被不知疲倦的机器审视——防御者和攻击者都在这样做。在这样的世界里，由编译器排除一整类错误不是锦上添花，而是底线。

Rust 引领了向安全系统编程的转变，值得极大的赞誉。它证明了一门语言可以在没有垃圾回收器的情况下做到既安全*又*快速，并改变了开发者对工具的期望。Rust 毫无疑问是一门安全的语言。Swift 也是。

但只有一个答案是不够的。健康的生态系统需要**选择**。不同的团队、不同的领域和不同的人需要不同的权衡。我们相信 Swift 是这条道路上最接近、最务实的替代方案，而它在 Apple 世界之外被严重低估了。

**Swift Rewrite Initiative 的存在就是为了改变这一点。**

## 我们的信念

### 1. 安全应当是默认的，而不是受苦的奖赏
Swift 默认就是内存安全的。数组边界会被检查，值会被初始化，可选类型（optional）取代了空指针，对枚举的 `switch` 必须穷尽所有情况，而且从 Swift 6 开始，编译器可以在编译期证明不存在数据竞争。你无需与语言搏斗就能获得强有力的保证，攻击者或 AI 扫描器能够攻破的代码被压缩为少量显式的 `unsafe` 孤岛。

### 2. 没有垃圾回收器的高性能
Swift 通过 LLVM 编译为原生代码。它使用确定性的引用计数而不是追踪式 GC，因此没有“stop-the-world”停顿。当你需要完全掌控时，Swift 提供值类型、不可复制类型（`~Copyable`）、显式的 `borrowing` / `consuming` 所有权，以及基于 `Span` 的零拷贝内存访问。

### 3. 一门安全且 AI 编写成本低的语言
越来越多的代码由编码智能体编写，而它们使用的语言有着真实的成本：**token、上下文窗口以及得到可用方案所需的时间。**

根据我们的经验，智能体用 Swift 写出可编译且正确的方案所需的来回次数比用 Rust 更少。Rust 的所有权和生命周期规则、trait 约束以及冗长的错误类型非常强大，但对智能体来说，它们常常意味着额外的“编译—修复”循环，以及吞噬上下文窗口的冗长诊断信息。Swift 的类型推断、日常代码中更简单的所有权模型，以及直观的基于 `throws` 的错误处理，往往收敛得更快。更少的迭代意味着**更快的交付和更低的推理费用。** *（对于 Embedded Swift，这一优势较小，因为那里的代码更贴近硬件，需要更明确的处理。我们打算对这一切进行测量，并发布可复现的基准测试。）*

让智能体写 Go 可能还要更便宜。但 Go 不会在编译期阻止数据竞争：它的 race detector 只能捕获测试运行期间实际发生的竞争，而对 interface、slice 或 map 的竞争可能破坏内存。空指针解引用仍然是运行时崩溃，也没有能确保每种情况都被处理的穷尽式枚举。Swift 恰好处在最佳平衡点：**AI 效率接近 Go，安全保证接近 Rust。**

### 4. 在人类仍需审查的地方保持可读
如今越来越多的代码由独立的 AI 智能体审查，而不是由人逐行阅读。但许多系统仍然要求由人来审视代码：安全关键组件、受监管行业、与人身安全相关的固件、审计以及事故调查。在这些场景中，**可读性就是一项安全特性。** Swift 的设计追求清晰，因此人类审查者能够快速且有把握地理解代码做了什么，以及智能体改动了什么。只有专家才能读懂的安全，是脆弱的安全。

### 5. 互操作胜过孤立
没有人能在一天之内重写整个世界。Swift 无需手写绑定即可直接与 **C** 和 **C++** 交互（Swift 的 `Span` 现在可以直接桥接 C++20 的 `std::span`），并且与 **Java** 的互操作也在不断增强。这使 Swift 成为*渐进式*重写的理想选择：一次替换一个模块，持续交付。

### 6. Swift 不只属于 Apple
Swift 是开源的（Apache 2.0），可运行于 **Linux、Windows、Android、WebAssembly 和微控制器**。它可以构建完全静态链接的 Linux 二进制文件，支撑着生产环境的服务器，借助 **Embedded Swift** 还能装进极小的固件镜像。真实世界的成果已经发布在 swift.org 上：

- [Swift at Apple：将 Password Monitoring 服务从 Java 迁移](https://www.swift.org/blog/swift-at-apple-migrating-the-password-monitoring-service-from-java/)
- [Swift at Apple：将 TrueType hinting 解释器从 C 迁移](https://www.swift.org/blog/migrating-truetype-hinting-to-swift/)：一个安全关键的解析器被用内存安全的 Swift 重写，平均比它所取代的 C 代码快 13%
- [规模化的 Swift：构建 TelemetryDeck 分析服务](https://www.swift.org/blog/building-privacy-first-analytics-with-swift/)
- [用 Swift 和 WebAssembly 将 Goodnotes 带到 Web](https://www.swift.org/blog/bringing-goodnotes-to-web-with-swift/)

语言已经准备好了，只是生态系统还没有跟上。这正是我们想要弥补的差距。

### 7. 渐进式展现复杂性
有了 AI 助手，人们不再只是从书本学习语言，而是在与智能体一起完成真实任务的过程中学习。Swift 非常适合这种方式：简单的代码读起来就像伪代码，而高级工具（手动内存布局、SIMD、不可复制类型、裸机代码）只有在真正需要时才会出现。

### 8. 是替代，而非敌人
我们不是来与 Rust 作对的。我们的目标是确保开发者在快速且安全的软件领域拥有**第二个强有力的选择**。优秀语言之间的竞争会推动彼此进步。我们会向 Rust 学习，借鉴好的想法，并在应当肯定之处给予肯定。

## 我们做什么

- **用 Swift 重写关键基础组件。** 解析器、序列化格式、压缩、密码学封装、网络、命令行工具、驱动程序。优先从能惠及最多下游项目的库，以及最常处理不可信输入的库开始。
- **投入 Embedded Swift。** Embedded Swift 是一个年轻的方向，并且发展迅速：每个版本都会把完整语言的更多能力带到微控制器上（Swift 6.4 加入了完整的 `any` 类型和更丰富的错误处理）。我们相信这是整个生态系统的正确方向：从云端到固件，同一门安全的现代语言。我们将构建它所需的库、驱动、示例和工具，向上游报告问题，并与 Swift 社区一起推动它成长。
- **发展跨平台生态。** 构建可在 Linux、Windows、Android、WebAssembly 和嵌入式目标上运行的库，而不仅仅是 Apple 平台。
- **让 Swift 对智能体友好。** 清晰的 API、优质的 DocC 文档和示例，帮助人类和编码智能体一次写出正确的 Swift。
- **记录迁移之路。** 从 C、C++ 及其他语言迁移的指南、基准测试（包括 AI 的 token 和迭代成本），以及诚实的对比——包括 Swift 目前尚不是最佳选择的场景。
- **降低入门门槛。** 为希望参与系统级 Swift 开发的人提供模板、入门套件和“good first issue”任务。
- **讲好这个故事。** 通过文章、演讲和案例展示，证明 Swift 在应用开发之外同样是严肃的选择。

## 项目

| 项目 | 描述 | 状态 |
|---|---|---|
| [SwiftEmbeddedFlatBuffers](https://github.com/nikolay-kapustin/SwiftEmbeddedFlatBuffers) | 面向 Embedded Swift 的 FlatBuffers | 活跃 |
| [SwiftEmbeddSerialization](https://github.com/nikolay-kapustin/SwiftEmbeddSerialization) | 面向 Embedded Swift 的序列化 | 活跃 |
| *你的项目* | [提议一次重写](#参与方式) | |

**动手重写之前，先看看周围。** 优秀的 Swift 库已经存在，我们更愿意在它们的基础上构建，而不是重复造轮子：

- [Swift Package Index](https://swiftpackageindex.com)：可搜索的 Swift 包索引，提供每个包的平台和 Swift 版本兼容性信息。
- [awesome-swift (Wolg)](https://github.com/Wolg/awesome-swift) 和 [awesome-swift (matteocrippa)](https://github.com/matteocrippa/awesome-swift)，包括其中的 [AI 部分](https://github.com/matteocrippa/awesome-swift#ai)。

## 每个项目的原则

1. **默认安全。** `unsafe` 代码最少化、隔离、有文档且有充分理由。
2. **用数据说话，而非空口声明。** 性能声明需附带可复现的基准测试。
3. **跨平台优先。** 必须支持 Linux；在合理的情况下支持 Windows、Android、Wasm 和 Embedded。
4. **有测试，有文档。** 每个公共 API 都有测试和 DocC 文档。
5. **宽松许可证。** 采用 Apache 2.0 或 MIT，任何人都可以使用这些成果。
6. **相互尊重的社区。** 我们欢迎所有人，包括 Rust、C 和 C++ 开发者。尤其欢迎他们。

## 参与方式

- ⭐ 为你觉得有用的项目**点 Star**。可见度很重要。
- 🛠 **贡献**代码、测试、基准测试或文档。
- 💡 **提议一次重写：** 发起讨论，描述一个应该用 Swift 实现的库或工具。
- 📣 **传播消息：** 撰写你在 Apple 生态之外使用 Swift 的经验。
- 🤝 **把你的项目带进来。** 清单请见[如何加入组织](https://github.com/SwiftRewriteInitiative/.github/blob/main/JOINING.zh-CN.md)。

> *快速且安全的软件不应只有一个答案。让我们一起打造第二个。*

---

<sub>Swift Rewrite Initiative 是一项独立的社区行动，与 Apple Inc. 或 Swift 项目没有关联。Swift 及 Swift 标志是 Apple Inc. 的商标。</sub>
