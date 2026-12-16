# Der Swift Rewrite Initiative beitreten

[English](JOINING.md) · [Русский](JOINING.ru.md) · [简体中文](JOINING.zh-CN.md) · [Español](JOINING.es.md) · [Português](JOINING.pt-BR.md) · [日本語](JOINING.ja.md) · [한국어](JOINING.ko.md) · **Deutsch**

Es gibt zwei Wege, beizutreten: als **Mitglied** (eine Person) oder mit einem **Projekt** (ein Repository, das in die Organisation übertragen oder von ihr gelistet wird). In beiden Fällen prüfen die Maintainer den Antrag anhand der folgenden Checklisten.

## Mitglied werden

Eröffnen Sie ein Issue in [`.github`](https://github.com/SwiftRewriteInitiative/.github/issues) mit dem Titel `Membership: <Ihr GitHub-Name>` und bestätigen Sie:

- [ ] Ich habe das [Manifest](https://github.com/SwiftRewriteInitiative) gelesen und teile seine Ziele.
- [ ] Ich verpflichte mich, den Verhaltenskodex ([Contributor Covenant](https://www.contributor-covenant.org/)) einzuhalten.
- [ ] Ich habe mindestens einen gemergten Pull Request, ein Review, einen Benchmark oder einen Artikel zu einem Projekt der Initiative beigetragen, **oder** ich bringe ein Projekt ein, das die Checkliste unten erfüllt.
- [ ] Ich habe die Zwei-Faktor-Authentifizierung auf GitHub aktiviert.

## Ein Projekt einbringen

Eröffnen Sie ein Issue mit dem Titel `Project: <Repository-Name>`, einem Link zum Repository und einer kurzen Beschreibung. Das Projekt muss Folgendes erfüllen.

### Erforderlich

- [ ] **Zweck.** Das Projekt passt zum Manifest: eine Swift-Bibliothek, ein Werkzeug oder eine Neuschreibung, die das Ökosystem über die Apple-Plattformen hinaus wachsen lässt.
- [ ] **Lizenz.** Apache 2.0 oder MIT. Der gesamte Code darf darunter weitergegeben werden.
- [ ] **Sicherheit.** `unsafe`-APIs sind minimal und isoliert, jede Verwendung ist mit einer Begründung kommentiert. Das Projekt baut im Swift-6-Sprachmodus (Strict Concurrency) ohne Warnungen zu Data Races.
- [ ] **Linux.** Baut unter Linux und besteht dort die Tests.
- [ ] **CI.** Build und Tests laufen automatisch bei jedem Pull Request.
- [ ] **Tests.** Die öffentliche API ist durch Tests abgedeckt.
- [ ] **Dokumentation.** Eine README mit Zweck, Installation, einem minimalen Beispiel und den unterstützten Plattformen. Die öffentliche API ist dokumentiert (DocC).
- [ ] **Swift Package Manager.** Das Projekt ist ein SwiftPM-Paket.
- [ ] **Maintainer.** Mindestens ein aktiver Maintainer, der auf Issues und Pull Requests antwortet.

### Empfohlen

- [ ] Unterstützt Windows, Android, WebAssembly oder Embedded Swift, wo es sinnvoll ist.
- [ ] Performance-Aussagen sind durch reproduzierbare Benchmarks belegt, idealerweise im Vergleich zur ersetzten C-, C++- oder Rust-Bibliothek.
- [ ] Im [Swift Package Index](https://swiftpackageindex.com) gelistet.
- [ ] Hat „good first issue“-Aufgaben für neue Beitragende.
- [ ] Enthält eine `CONTRIBUTING.md` und eine Sicherheitsrichtlinie (`SECURITY.md`).

## Prüfung

1. Ein Maintainer prüft das Issue anhand der Checkliste, in der Regel innerhalb von zwei Wochen.
2. Fehlende Punkte werden im Issue aufgeführt; Sie können sie beheben und eine erneute Prüfung anfordern.
3. Nach der Freigabe wird das Repository in die Organisation übertragen (oder nur von ihr verlinkt, wenn Sie es in Ihrem Konto behalten möchten), und Sie behalten Ihre Maintainer-Rechte.

Ein Projekt kann in den Status „archiviert“ verschoben werden, wenn es 12 Monate lang nicht gepflegt wird. Die ursprünglichen Autoren werden immer genannt.
