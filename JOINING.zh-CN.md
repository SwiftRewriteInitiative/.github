# 加入 Swift Rewrite Initiative

[English](JOINING.md) · [Русский](JOINING.ru.md) · **简体中文** · [Español](JOINING.es.md) · [Português](JOINING.pt-BR.md) · [日本語](JOINING.ja.md) · [한국어](JOINING.ko.md) · [Deutsch](JOINING.de.md)

加入有两种方式：作为**成员**（个人），或带着**项目**加入（将仓库转移到组织中或列入组织的项目列表）。两种情况都由维护者按照以下清单进行审核。

## 成为成员

在 [`.github`](https://github.com/SwiftRewriteInitiative/.github/issues) 中创建标题为 `Membership: <你的 GitHub 用户名>` 的 issue，并确认：

- [ ] 我已阅读[宣言](https://github.com/SwiftRewriteInitiative)并认同其目标。
- [ ] 我同意遵守行为准则（[Contributor Covenant](https://www.contributor-covenant.org/)）。
- [ ] 我已为倡议中的项目贡献过至少一个被合并的 pull request、代码审查、基准测试或文章，**或者**我带来了一个符合下方清单的项目。
- [ ] 我已在 GitHub 上启用双因素认证。

## 带项目加入

创建标题为 `Project: <仓库名>` 的 issue，附上仓库链接和简短描述。项目必须满足以下条件。

### 必需

- [ ] **目标。** 项目契合宣言：是一个 Swift 库、工具或重写项目，能够在 Apple 平台之外发展生态。
- [ ] **许可证。** Apache 2.0 或 MIT。所有代码都可以在该许可证下再分发。
- [ ] **安全。** `unsafe` API 最少化并被隔离，每处使用都有注释说明理由。能以 Swift 6 语言模式（strict concurrency）构建，且没有数据竞争警告。
- [ ] **Linux。** 能在 Linux 上构建并通过测试。
- [ ] **CI。** 每个 pull request 都会自动运行构建和测试。
- [ ] **测试。** 公共 API 有测试覆盖。
- [ ] **文档。** README 包含用途、安装方法、最小示例和支持的平台。公共 API 有文档（DocC）。
- [ ] **Swift Package Manager。** 项目是一个 SwiftPM 包。
- [ ] **维护者。** 至少有一名活跃的维护者回复 issue 和 pull request。

### 推荐

- [ ] 在合理的情况下支持 Windows、Android、WebAssembly 或 Embedded Swift。
- [ ] 性能声明有可复现的基准测试支撑，最好是与其所替代的 C、C++ 或 Rust 库进行对比。
- [ ] 已收录于 [Swift Package Index](https://swiftpackageindex.com)。
- [ ] 为新贡献者准备了“good first issue”任务。
- [ ] 包含 `CONTRIBUTING.md` 和安全策略（`SECURITY.md`）。

## 审核流程

1. 维护者按照清单审核 issue，通常在两周内完成。
2. 缺失的条目会在 issue 中列出；你可以修复后请求再次审核。
3. 审核通过后，仓库会被转移到组织中（如果你希望保留在自己的账户下，也可以只在组织中列出链接），你将保留维护者权限。

如果项目连续 12 个月无人维护，可能会被标记为“已归档”状态。原作者始终会被署名。
