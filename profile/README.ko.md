<div align="center">

# Swift Rewrite Initiative

**빠르게. 안전하게. 사람과 AI 모두에게 효율적으로. 어디서나.**

*시스템, 서버, 임베디드, 크로스플랫폼 소프트웨어 분야에서 Swift를 가장 가까운 빠르고 안전한 대안으로 성장시키기 위한 오픈소스 이니셔티브입니다.*

[English](https://github.com/SwiftRewriteInitiative) · [Русский](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.ru.md) · [简体中文](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.zh-CN.md) · [Español](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.es.md) · [Português](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.pt-BR.md) · [日本語](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.ja.md) · **한국어** · [Deutsch](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.de.md)

</div>

---

## 우리가 존재하는 이유

업계는 마침내 한 가지 중요한 사실에 합의했습니다. **메모리 안전성은 선택 사항이 아닙니다.** 버퍼 오버플로, use-after-free, 데이터 경쟁은 수십 년 동안 수많은 취약점과 장애, 낭비된 엔지니어링 시간을 초래해 왔습니다. 각국 정부, 사이버보안 기관, 대기업들은 이제 새로운 코드와 핵심 컴포넌트의 재작성에 메모리 안전 언어를 사용하라고 공개적으로 권고하고 있습니다.

그리고 위험은 한층 더 커졌습니다. **우리는 AI 기반 공격의 시대에 들어섰습니다.** LLM과 자율 코딩 에이전트는 어떤 인간 팀도 따라올 수 없는 규모로 코드를 읽고, 퍼징하고, 탐색할 수 있습니다. 매일 발견되는 취약점의 수는 빠르게 늘고 있으며 앞으로도 계속 늘어날 것입니다. 메모리 안전하지 않은 모든 파서, 드라이버, 네트워크 서비스는 이제 지치지 않는 기계에 의해 방어자와 공격자 모두로부터 검사받고 있습니다. 이런 세상에서 컴파일러가 한 종류의 버그 전체를 원천 차단해 주는 것은 있으면 좋은 기능이 아닙니다. 기본 조건입니다.

Rust는 안전한 시스템 프로그래밍으로의 전환을 이끈 공로로 큰 찬사를 받을 자격이 있습니다. Rust는 가비지 컬렉터 없이도 안전*하면서* 빠른 언어가 가능하다는 것을 증명했고, 개발자가 도구에 기대하는 바를 바꿔 놓았습니다. Rust는 의심할 여지 없이 안전한 언어입니다. Swift도 마찬가지입니다.

하지만 답이 하나뿐인 것으로는 충분하지 않습니다. 건강한 생태계에는 **선택지**가 필요합니다. 팀마다, 분야마다, 사람마다 필요한 트레이드오프가 다릅니다. 우리는 Swift가 그 길에서 가장 가깝고 실용적인 대안이며, Apple 생태계 밖에서는 심하게 과소평가되어 있다고 믿습니다.

**Swift Rewrite Initiative는 이를 바꾸기 위해 존재합니다.**

## 우리가 믿는 것

### 1. 안전성은 고생의 대가가 아니라 기본값이어야 한다
Swift는 기본적으로 메모리 안전합니다. 경계가 검사되고, 값은 초기화되며, 옵셔널이 널 포인터를 대신하고, 열거형에 대한 `switch`는 모든 경우를 다뤄야 하며, Swift 6부터는 컴파일러가 컴파일 시점에 데이터 경쟁이 없음을 증명할 수 있습니다. 언어와 씨름하지 않고도 강력한 보장을 얻을 수 있으며, 공격자나 AI 스캐너가 뚫을 수 있는 코드는 작고 명시적인 `unsafe` 영역으로 줄어듭니다.

### 2. 가비지 컬렉터 없는 성능
Swift는 LLVM을 통해 네이티브 코드로 컴파일됩니다. 추적형 GC 대신 결정적인 참조 카운팅을 사용하므로 "stop-the-world" 일시 정지가 없습니다. 완전한 제어가 필요할 때는 값 타입, 복사 불가능한 타입(`~Copyable`), `borrowing` / `consuming`을 통한 명시적 소유권, 그리고 `Span` 기반의 제로 카피 메모리 접근을 사용할 수 있습니다.

### 3. 안전하면서도 AI가 작성하기에 저렴한 언어
점점 더 많은 코드가 코딩 에이전트에 의해 작성되고 있으며, 에이전트가 사용하는 언어에는 실질적인 비용이 따릅니다. **토큰, 컨텍스트 윈도우, 그리고 동작하는 해법에 도달하기까지의 시간입니다.**

우리의 경험상, 에이전트는 Rust보다 Swift에서 더 적은 주고받기로 컴파일되고 올바른 해법에 도달합니다. Rust의 소유권과 라이프타임 규칙, 트레이트 바운드, 장황한 에러 타입은 강력하지만, 에이전트에게는 추가적인 "컴파일하고 고치기" 반복과 컨텍스트 윈도우를 잡아먹는 긴 진단 메시지를 의미하는 경우가 많습니다. Swift의 타입 추론, 일상적인 코드를 위한 더 단순한 소유권 모델, 그리고 `throws` 기반의 직관적인 에러 처리는 더 빠르게 수렴하는 경향이 있습니다. 반복이 적을수록 **더 빠른 결과물과 더 낮은 추론 비용**으로 이어집니다. *(Embedded Swift에서는 이 이점이 더 작습니다. 코드가 하드웨어에 더 가깝고 더 명시적인 처리가 필요하기 때문입니다. 우리는 이 모든 것을 측정하고 재현 가능한 벤치마크를 공개할 계획입니다.)*

에이전트에게는 Go가 작성 비용이 더 낮을 수도 있습니다. 하지만 Go는 컴파일 시점에 데이터 경쟁을 막지 않습니다. race detector는 테스트 실행 중에 실제로 발생한 경쟁만 잡아내며, 인터페이스, 슬라이스, 맵에서의 경쟁은 메모리를 손상시킬 수 있습니다. nil 포인터 역참조는 여전히 런타임 크래시이고, 모든 경우가 처리되도록 보장하는 철저한 열거형도 없습니다. Swift는 최적의 지점에 있습니다. **AI 효율성은 Go에 가깝고, 안전성 보장은 Rust에 가깝습니다.**

### 4. 사람이 여전히 검토하는 곳에서의 가독성
오늘날 점점 더 많은 코드가 사람이 한 줄씩 읽는 대신 독립적인 AI 에이전트에 의해 리뷰되고 있습니다. 하지만 여전히 사람이 코드를 직접 확인해야 하는 시스템이 많습니다. 보안에 중요한 컴포넌트, 규제 산업, 인명 안전과 관련된 펌웨어, 감사와 사고 조사 등이 그렇습니다. 그런 곳에서 **가독성은 보안 기능입니다.** Swift는 명확하도록 설계되었기 때문에, 사람 리뷰어는 코드가 무엇을 하는지, 에이전트가 무엇을 바꿨는지를 빠르고 확신 있게 이해할 수 있습니다. 전문가만 읽을 수 있는 안전성은 깨지기 쉬운 안전성입니다.

### 5. 고립보다 상호운용성
아무도 하루 만에 세상을 다시 쓸 수는 없습니다. Swift는 직접 작성한 바인딩 없이 **C** 및 **C++**와 직접 상호작용하며(Swift의 `Span`은 이제 C++20의 `std::span`과 직접 연결됩니다), **Java**와의 상호운용성도 확대되고 있습니다. 덕분에 Swift는 *점진적인* 재작성에 이상적입니다. 한 번에 한 모듈씩 교체하면서 계속 출시할 수 있습니다.

### 6. Swift는 Apple만을 위한 것이 아니다
Swift는 오픈소스(Apache 2.0)이며 **Linux, Windows, Android, WebAssembly, 마이크로컨트롤러**에서 동작합니다. 완전히 정적인 Linux 바이너리를 빌드할 수 있고, 프로덕션 서버를 구동하며, **Embedded Swift**를 사용하면 아주 작은 펌웨어 이미지에도 들어갑니다. 실제 성과는 이미 swift.org에 공개되어 있습니다.

- [Swift at Apple: Password Monitoring 서비스를 Java에서 마이그레이션](https://www.swift.org/blog/swift-at-apple-migrating-the-password-monitoring-service-from-java/)
- [Swift at Apple: TrueType 힌팅 인터프리터를 C에서 마이그레이션](https://www.swift.org/blog/migrating-truetype-hinting-to-swift/): 보안에 중요한 파서를 메모리 안전한 Swift로 재작성하여, 대체된 C 코드보다 평균 13% 더 빠름
- [대규모 Swift: TelemetryDeck 분석 서비스 구축](https://www.swift.org/blog/building-privacy-first-analytics-with-swift/)
- [Swift와 WebAssembly로 Goodnotes를 웹으로](https://www.swift.org/blog/bringing-goodnotes-to-web-with-swift/)

언어는 준비되었습니다. 생태계가 아직 따라오지 못했을 뿐입니다. 우리가 메우고자 하는 것이 바로 그 격차입니다.

### 7. 복잡성의 점진적 공개
AI 어시스턴트 덕분에 사람들은 더 이상 책으로만 언어를 배우지 않습니다. 에이전트와 함께 실제 작업을 하면서 배웁니다. Swift는 이런 방식에 잘 맞습니다. 단순한 코드는 의사 코드처럼 읽히고, 고급 도구(수동 메모리 레이아웃, SIMD, 복사 불가능한 타입, 베어메탈 코드)는 정말 필요할 때만 등장합니다.

### 8. 적이 아니라 대안
우리는 Rust와 싸우려고 여기 있는 것이 아닙니다. 빠르고 안전한 소프트웨어를 위해 개발자에게 **두 번째 강력한 선택지**가 있도록 하려고 여기 있습니다. 좋은 언어들 사이의 경쟁은 양쪽 모두를 앞으로 나아가게 합니다. 우리는 Rust에게서 배우고, 좋은 아이디어를 빌려 오며, 인정해야 할 부분은 인정할 것입니다.

## 우리가 하는 일

- **핵심 빌딩 블록을 Swift로 재작성합니다.** 파서, 직렬화 포맷, 압축, 암호화 래퍼, 네트워킹, CLI 도구, 드라이버. 가장 많은 하위 프로젝트의 길을 열어 주는 라이브러리, 그리고 신뢰할 수 없는 입력에 가장 많이 노출된 라이브러리부터 시작합니다.
- **Embedded Swift에 투자합니다.** Embedded Swift는 아직 젊은 분야이며 빠르게 발전하고 있습니다. 릴리스마다 완전한 언어의 더 많은 기능이 마이크로컨트롤러로 옮겨지고 있습니다(Swift 6.4에서는 범용 `any` 타입과 더 풍부한 에러 처리가 추가되었습니다). 우리는 이것이 생태계 전체에 올바른 방향이라고 믿습니다. 클라우드에서 펌웨어까지, 하나의 안전하고 현대적인 언어로. 우리는 이에 필요한 라이브러리, 드라이버, 예제, 도구를 만들고, 문제를 업스트림에 보고하며, Swift 커뮤니티와 함께 키워 나갈 것입니다.
- **크로스플랫폼 생태계를 키웁니다.** Apple 플랫폼뿐만 아니라 Linux, Windows, Android, WebAssembly, 임베디드 타깃에서 동작하는 라이브러리.
- **Swift를 에이전트 친화적으로 만듭니다.** 명확한 API, 좋은 DocC 문서, 그리고 사람과 코딩 에이전트 모두가 첫 시도에 올바른 Swift를 작성하도록 돕는 예제.
- **길을 문서화합니다.** C, C++ 및 기타 언어로부터의 마이그레이션 가이드, 벤치마크(AI의 토큰 및 반복 비용 포함), 그리고 Swift가 아직 올바른 선택이 아닌 경우까지 포함한 정직한 비교.
- **진입 장벽을 낮춥니다.** 시스템 수준의 Swift에 기여하고 싶은 사람들을 위한 템플릿, 스타터 킷, "good first issue" 과제.
- **이야기를 전합니다.** Swift가 앱 개발을 넘어서는 진지한 선택지임을 보여 주는 글, 발표, 사례 소개.

## 프로젝트

| 프로젝트 | 설명 | 상태 |
|---|---|---|
| [SwiftEmbeddedFlatBuffers](https://github.com/nikolay-kapustin/SwiftEmbeddedFlatBuffers) | Embedded Swift용 FlatBuffers | 활성 |
| [SwiftEmbeddSerialization](https://github.com/nikolay-kapustin/SwiftEmbeddSerialization) | Embedded Swift용 직렬화 | 활성 |
| *여러분의 프로젝트* | [재작성 제안하기](#참여-방법) | |

**재작성하기 전에 주변을 둘러보세요.** 훌륭한 Swift 라이브러리는 이미 존재하며, 우리는 그것들을 중복해서 만들기보다 그 위에 쌓아 올리고자 합니다.

- [Swift Package Index](https://swiftpackageindex.com): 검색 가능한 Swift 패키지 색인으로, 각 패키지의 플랫폼 및 Swift 버전 호환성을 보여 줍니다.
- [awesome-swift (Wolg)](https://github.com/Wolg/awesome-swift)와 [awesome-swift (matteocrippa)](https://github.com/matteocrippa/awesome-swift), 그리고 그 안의 [AI 섹션](https://github.com/matteocrippa/awesome-swift#ai).

## 모든 프로젝트를 위한 원칙

1. **기본적으로 안전하게.** `unsafe` 코드는 최소화되고, 격리되며, 문서화되고, 정당한 이유가 있어야 합니다.
2. **주장이 아니라 측정.** 성능에 관한 주장에는 재현 가능한 벤치마크가 따라야 합니다.
3. **크로스플랫폼 우선.** Linux 지원은 필수이며, Windows, Android, Wasm, Embedded는 의미가 있는 경우 지원합니다.
4. **테스트와 문서화.** 모든 공개 API에는 테스트와 DocC 문서가 있습니다.
5. **허용적인 라이선스.** 누구나 결과물을 활용할 수 있도록 Apache 2.0 또는 MIT를 사용합니다.
6. **서로 존중하는 커뮤니티.** Rust, C, C++ 개발자를 포함해 모두를 환영합니다. 특히 그들을요.

## 참여 방법

- ⭐ 유용하다고 생각하는 프로젝트에 **스타**를 눌러 주세요. 가시성은 중요합니다.
- 🛠 코드, 테스트, 벤치마크, 문서로 **기여**해 주세요.
- 💡 **재작성 제안하기:** Swift로 존재해야 할 라이브러리나 도구를 설명하는 토론을 열어 주세요.
- 📣 **널리 알리기:** Apple 생태계 밖에서 Swift를 사용한 경험에 대해 글을 써 주세요.
- 🤝 **여러분의 프로젝트를** 이니셔티브로 가져오세요. 체크리스트는 [조직 가입 방법](https://github.com/SwiftRewriteInitiative/.github/blob/main/JOINING.ko.md)을 참고하세요.

> *빠르고 안전한 소프트웨어에 답이 하나뿐이어서는 안 됩니다. 두 번째 답을 함께 만들어 갑시다.*

---

<sub>Swift Rewrite Initiative는 독립적인 커뮤니티 활동이며 Apple Inc. 또는 Swift 프로젝트와 제휴 관계가 없습니다. Swift 및 Swift 로고는 Apple Inc.의 상표입니다.</sub>
