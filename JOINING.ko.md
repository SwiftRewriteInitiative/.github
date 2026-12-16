# Swift Rewrite Initiative 가입 방법

[English](JOINING.md) · [Русский](JOINING.ru.md) · [简体中文](JOINING.zh-CN.md) · [Español](JOINING.es.md) · [Português](JOINING.pt-BR.md) · [日本語](JOINING.ja.md) · **한국어** · [Deutsch](JOINING.de.md)

가입 방법은 두 가지입니다. **멤버**(개인)로 가입하거나, **프로젝트**(조직으로 이전되거나 조직 목록에 등재되는 저장소)와 함께 가입하는 것입니다. 두 경우 모두 메인테이너가 아래 체크리스트에 따라 검토합니다.

## 멤버 되기

[`.github`](https://github.com/SwiftRewriteInitiative/.github/issues)에 `Membership: <GitHub 사용자 이름>`이라는 제목으로 issue를 열고 다음을 확인해 주세요.

- [ ] [선언문](https://github.com/SwiftRewriteInitiative)을 읽었고 그 목표에 공감합니다.
- [ ] 행동 강령([Contributor Covenant](https://www.contributor-covenant.org/))을 따르는 데 동의합니다.
- [ ] 이니셔티브 프로젝트에 병합된 pull request, 리뷰, 벤치마크 또는 글을 하나 이상 기여했거나, **또는** 아래 체크리스트를 충족하는 프로젝트를 가져옵니다.
- [ ] GitHub에서 2단계 인증을 활성화했습니다.

## 프로젝트 가져오기

`Project: <저장소 이름>`이라는 제목으로 저장소 링크와 간단한 설명을 담은 issue를 열어 주세요. 프로젝트는 다음을 충족해야 합니다.

### 필수

- [ ] **목적.** 프로젝트가 선언문에 부합해야 합니다. 즉, Apple 플랫폼을 넘어 생태계를 성장시키는 Swift 라이브러리, 도구 또는 재작성 프로젝트여야 합니다.
- [ ] **라이선스.** Apache 2.0 또는 MIT. 모든 코드는 해당 라이선스로 재배포할 수 있어야 합니다.
- [ ] **안전성.** `unsafe` API는 최소화되고 격리되어 있으며, 각 사용처에는 정당한 이유가 주석으로 달려 있어야 합니다. Swift 6 언어 모드(strict concurrency)에서 데이터 경쟁 경고 없이 빌드되어야 합니다.
- [ ] **Linux.** Linux에서 빌드되고 테스트를 통과해야 합니다.
- [ ] **CI.** 모든 pull request에서 빌드와 테스트가 자동으로 실행되어야 합니다.
- [ ] **테스트.** 공개 API가 테스트로 커버되어야 합니다.
- [ ] **문서.** 목적, 설치 방법, 최소 예제, 지원 플랫폼을 담은 README가 있어야 합니다. 공개 API는 문서화되어 있어야 합니다(DocC).
- [ ] **Swift Package Manager.** 프로젝트가 SwiftPM 패키지여야 합니다.
- [ ] **메인테이너.** issue와 pull request에 응답하는 활동 중인 메인테이너가 최소 한 명 있어야 합니다.

### 권장

- [ ] 의미가 있는 경우 Windows, Android, WebAssembly 또는 Embedded Swift를 지원합니다.
- [ ] 성능에 관한 주장이 재현 가능한 벤치마크로 뒷받침되며, 이상적으로는 대체 대상인 C, C++ 또는 Rust 라이브러리와 비교합니다.
- [ ] [Swift Package Index](https://swiftpackageindex.com)에 등재되어 있습니다.
- [ ] 새 기여자를 위한 "good first issue" 과제가 있습니다.
- [ ] `CONTRIBUTING.md`와 보안 정책(`SECURITY.md`)이 있습니다.

## 검토

1. 메인테이너가 체크리스트에 따라 issue를 검토하며, 보통 2주 이내에 완료됩니다.
2. 누락된 항목은 issue에 기재되며, 수정한 후 다시 검토를 요청할 수 있습니다.
3. 승인되면 저장소는 조직으로 이전되며(본인 계정에 유지하고 싶다면 조직에서 링크만 등재할 수도 있습니다), 메인테이너 권한은 그대로 유지됩니다.

12개월 동안 유지보수되지 않은 프로젝트는 "보관됨" 상태로 전환될 수 있습니다. 원 저작자는 항상 명시됩니다.
