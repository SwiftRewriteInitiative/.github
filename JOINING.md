# Joining Swift Rewrite Initiative

**English** · [Русский](JOINING.ru.md) · [简体中文](JOINING.zh-CN.md) · [Español](JOINING.es.md) · [Português](JOINING.pt-BR.md) · [日本語](JOINING.ja.md) · [한국어](JOINING.ko.md) · [Deutsch](JOINING.de.md)

There are two ways to join: as a **member** (a person) or with a **project** (a repository moved into or listed by the organization). Both are reviewed by the maintainers against the checklists below.

## Becoming a member

Open an issue in [`.github`](https://github.com/SwiftRewriteInitiative/.github/issues) titled `Membership: <your GitHub name>` and confirm:

- [ ] I have read the [manifesto](https://github.com/SwiftRewriteInitiative) and share its goals.
- [ ] I agree to follow the Code of Conduct ([Contributor Covenant](https://www.contributor-covenant.org/)).
- [ ] I have contributed at least one merged pull request, review, benchmark or article to an initiative project, **or** I am bringing a project that meets the checklist below.
- [ ] I have two-factor authentication enabled on GitHub.

## Bringing a project

Open an issue titled `Project: <repository name>` with a link to the repository and a short description. The project must meet the following.

### Required

- [ ] **Purpose.** The project fits the manifesto: a Swift library, tool or rewrite that grows the ecosystem beyond the Apple platforms.
- [ ] **License.** Apache 2.0 or MIT. All code can be redistributed under it.
- [ ] **Safety.** `unsafe` APIs are minimal, isolated and each use is commented with a justification. Builds with Swift 6 language mode (strict concurrency) without data-race warnings.
- [ ] **Linux.** Builds and passes tests on Linux.
- [ ] **CI.** Automated build and tests run on every pull request.
- [ ] **Tests.** Public API is covered by tests.
- [ ] **Docs.** A README with purpose, installation, a minimal example and supported platforms. Public API is documented (DocC).
- [ ] **Swift Package Manager.** The project is a SwiftPM package.
- [ ] **Maintainer.** At least one active maintainer who answers issues and pull requests.

### Recommended

- [ ] Supports Windows, Android, WebAssembly or Embedded Swift where it makes sense.
- [ ] Performance claims are backed by reproducible benchmarks, ideally against the C, C++ or Rust library it replaces.
- [ ] Listed on the [Swift Package Index](https://swiftpackageindex.com).
- [ ] Has "good first issue" tasks for new contributors.
- [ ] Includes a `CONTRIBUTING.md` and a security policy (`SECURITY.md`).

## Review

1. A maintainer reviews the issue against the checklist, usually within two weeks.
2. Missing items are listed in the issue; you can fix them and ask for another review.
3. Once approved, the repository is transferred to the organization (or linked from it, if you prefer to keep it in your account), and you keep maintainer rights.

A project can be moved to an "archived" status if it stays unmaintained for 12 months. The original authors are always credited.
