<div align="center">

# Swift Rewrite Initiative

**Schnell. Sicher. Effizient für Menschen und KI. Überall.**

*Eine Open-Source-Initiative, die Swift zur naheliegendsten schnellen und sicheren Alternative für System-, Server-, Embedded- und plattformübergreifende Software machen will.*

[English](https://github.com/SwiftRewriteInitiative) · [Русский](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.ru.md) · [简体中文](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.zh-CN.md) · [Español](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.es.md) · [Português](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.pt-BR.md) · [日本語](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.ja.md) · [한국어](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.ko.md) · **Deutsch**

</div>

---

## Warum es uns gibt

Die Branche ist sich endlich in einem wichtigen Punkt einig: **Speichersicherheit ist nicht optional.** Pufferüberläufe, Use-after-free und Data Races haben uns jahrzehntelang Sicherheitslücken, Ausfälle und verschwendete Entwicklungszeit gekostet. Regierungen, Cybersicherheitsbehörden und große Unternehmen empfehlen heute offen speichersichere Sprachen für neuen Code und für das Neuschreiben kritischer Komponenten.

Und der Einsatz ist gerade gestiegen. **Wir sind im Zeitalter KI-gestützter Angriffe angekommen.** LLMs und autonome Coding-Agenten können Code in einem Umfang lesen, fuzzen und abtasten, mit dem kein menschliches Team mithalten kann. Die Zahl der täglich entdeckten Schwachstellen wächst schnell und wird weiter wachsen. Jeder speicherunsichere Parser, jeder Treiber und jeder Netzwerkdienst wird jetzt von unermüdlichen Maschinen untersucht – von Verteidigern wie von Angreifern. In dieser Welt ist es kein Extra, wenn der Compiler eine ganze Fehlerklasse ausschließt. Es ist die Grundlage.

Rust gebührt große Anerkennung dafür, den Wandel zur sicheren Systemprogrammierung angeführt zu haben. Rust hat bewiesen, dass eine Sprache ohne Garbage Collector sicher *und* schnell sein kann, und hat verändert, was Entwickler von ihren Werkzeugen erwarten. Rust ist zweifellos eine sichere Sprache. Swift auch.

Doch eine einzige Antwort reicht nicht. Ein gesundes Ökosystem braucht **Auswahl**. Verschiedene Teams, Domänen und Menschen brauchen verschiedene Kompromisse. Wir glauben, dass Swift auf diesem Weg die naheliegendste und praktischste Alternative ist – und dass Swift außerhalb der Apple-Welt stark unterrepräsentiert ist.

**Die Swift Rewrite Initiative existiert, um das zu ändern.**

## Woran wir glauben

### 1. Sicherheit sollte der Standard sein, nicht die Belohnung für Leiden
Swift ist standardmäßig speichersicher. Grenzen werden geprüft, Werte werden initialisiert, Optionals ersetzen Nullzeiger, `switch` über Enums ist erschöpfend, und seit Swift 6 kann der Compiler zur Kompilierzeit beweisen, dass es keine Data Races gibt. Sie erhalten starke Garantien, ohne mit der Sprache kämpfen zu müssen, und der Code, den ein Angreifer oder ein KI-Scanner knacken kann, schrumpft auf kleine, explizite `unsafe`-Inseln.

### 2. Performance ohne Garbage Collector
Swift wird über LLVM zu nativem Code kompiliert. Statt eines tracenden GC nutzt Swift deterministische Referenzzählung, daher gibt es keine „Stop-the-World“-Pausen. Wenn Sie volle Kontrolle brauchen, bietet Swift Werttypen, nicht kopierbare Typen (`~Copyable`), explizites Ownership mit `borrowing` / `consuming` und kopierfreien Speicherzugriff über `Span`.

### 3. Eine sichere Sprache, die KI günstig schreiben kann
Immer mehr Code wird von Coding-Agenten geschrieben, und die Sprache, in der sie schreiben, hat echte Kosten: **Tokens, Kontextfenster und Zeit bis zur funktionierenden Lösung.**

Unserer Erfahrung nach erreichen Agenten in Swift mit weniger Hin und Her eine kompilierende, korrekte Lösung als in Rust. Rusts Ownership- und Lifetime-Regeln, Trait Bounds und ausführliche Fehlertypen sind mächtig, bedeuten für einen Agenten aber oft zusätzliche Kompilieren-und-Korrigieren-Zyklen und lange Diagnosen, die das Kontextfenster füllen. Swifts Typinferenz, das einfachere Ownership-Modell für alltäglichen Code und die geradlinige Fehlerbehandlung mit `throws` konvergieren tendenziell schneller. Weniger Iterationen bedeuten **schnellere Ergebnisse und niedrigere Inferenzkosten.** *(Bei Embedded Swift ist dieser Vorteil kleiner, da der Code näher an der Hardware ist und mehr explizite Sorgfalt erfordert. Wir wollen all das messen und reproduzierbare Benchmarks veröffentlichen.)*

Go ist für einen Agenten wahrscheinlich noch günstiger zu schreiben. Aber Go verhindert Data Races nicht zur Kompilierzeit: Der Race Detector findet nur Races, die während eines Testlaufs tatsächlich auftreten, und ein Race auf einem Interface, Slice oder einer Map kann Speicher beschädigen. Die Dereferenzierung eines Nil-Zeigers bleibt ein Laufzeitabsturz, und es gibt keine erschöpfenden Enums, die sicherstellen, dass jeder Fall behandelt wird. Swift liegt im Sweet Spot: **nah an Go bei der KI-Effizienz, nah an Rust bei den Sicherheitsgarantien.**

### 4. Lesbar dort, wo Menschen noch prüfen
Ein wachsender Anteil des Codes wird heute von unabhängigen KI-Agenten geprüft statt von Menschen Zeile für Zeile gelesen. Doch viele Systeme verlangen weiterhin, dass ein Mensch den Code ansieht: sicherheitskritische Komponenten, regulierte Branchen, Firmware mit Bezug zur funktionalen Sicherheit, Audits und Vorfallsanalysen. Dort ist **Lesbarkeit ein Sicherheitsmerkmal.** Swift wurde auf Klarheit ausgelegt, sodass ein menschlicher Reviewer schnell und sicher versteht, was der Code tut und was ein Agent geändert hat. Sicherheit, die nur Experten lesen können, ist zerbrechliche Sicherheit.

### 5. Interoperabilität schlägt Isolation
Niemand schreibt die Welt an einem Tag neu. Swift spricht direkt mit **C** und **C++**, ohne handgeschriebene Bindings (Swifts `Span` lässt sich jetzt direkt mit `std::span` aus C++20 verbinden), und die Interoperabilität mit **Java** wächst. Das macht Swift ideal für *schrittweise* Neuschreibungen: Ersetzen Sie ein Modul nach dem anderen und liefern Sie weiter aus.

### 6. Swift ist nicht nur für Apple
Swift ist Open Source (Apache 2.0) und läuft auf **Linux, Windows, Android, WebAssembly und Mikrocontrollern**. Swift erzeugt vollständig statische Linux-Binaries, betreibt Produktionsserver und passt mit **Embedded Swift** in winzige Firmware-Images. Ergebnisse aus der Praxis sind bereits auf swift.org veröffentlicht:

- [Swift bei Apple: Migration des Password-Monitoring-Dienstes von Java](https://www.swift.org/blog/swift-at-apple-migrating-the-password-monitoring-service-from-java/)
- [Swift bei Apple: Migration des TrueType-Hinting-Interpreters von C](https://www.swift.org/blog/migrating-truetype-hinting-to-swift/): ein sicherheitskritischer Parser, neu geschrieben in speichersicherem Swift und im Durchschnitt 13 % schneller als der ersetzte C-Code
- [Swift im großen Maßstab: Aufbau des Analysedienstes TelemetryDeck](https://www.swift.org/blog/building-privacy-first-analytics-with-swift/)
- [Goodnotes mit Swift und WebAssembly ins Web bringen](https://www.swift.org/blog/bringing-goodnotes-to-web-with-swift/)

Die Sprache ist bereit. Das Ökosystem hat nur noch nicht aufgeholt. Genau diese Lücke wollen wir schließen.

### 7. Schrittweise Offenlegung von Komplexität
Mit KI-Assistenten lernen Menschen eine Sprache nicht mehr nur aus Büchern, sondern bei der Arbeit mit einem Agenten an echten Aufgaben. Swift passt gut dazu: Einfacher Code liest sich wie Pseudocode, und die fortgeschrittenen Werkzeuge (manuelles Speicherlayout, SIMD, nicht kopierbare Typen, Bare-Metal-Code) tauchen erst auf, wenn man sie wirklich braucht.

### 8. Alternative, nicht Feind
Wir sind nicht hier, um gegen Rust zu kämpfen. Wir sind hier, damit Entwickler eine **zweite starke Option** für schnelle und sichere Software haben. Wettbewerb zwischen guten Sprachen bringt beide voran. Wir werden von Rust lernen, gute Ideen übernehmen und Anerkennung geben, wo sie verdient ist.

## Was wir tun

- **Kritische Bausteine in Swift neu schreiben.** Parser, Serialisierungsformate, Kompression, Kryptografie-Wrapper, Netzwerk, CLI-Tools, Treiber. Wir beginnen mit den Bibliotheken, die die meisten nachgelagerten Projekte ermöglichen, und mit denen, die am stärksten nicht vertrauenswürdigen Eingaben ausgesetzt sind.
- **In Embedded Swift investieren.** Embedded Swift ist ein junges Vorhaben und entwickelt sich schnell: Jedes Release bringt mehr von der vollständigen Sprache auf Mikrocontroller (Swift 6.4 hat allgemeine `any`-Typen und eine reichhaltigere Fehlerbehandlung hinzugefügt). Wir glauben, dass dies die richtige Richtung für das gesamte Ökosystem ist: eine sichere, moderne Sprache von der Cloud bis zur Firmware. Wir bauen die Bibliotheken, Treiber, Beispiele und Werkzeuge, die es braucht, melden Probleme upstream und lassen es gemeinsam mit der Swift-Community wachsen.
- **Das plattformübergreifende Ökosystem ausbauen.** Bibliotheken, die auf Linux, Windows, Android, WebAssembly und Embedded-Zielen laufen, nicht nur auf Apple-Plattformen.
- **Swift agentenfreundlich machen.** Klare APIs, gute DocC-Dokumentation und Beispiele, die Menschen wie Coding-Agenten helfen, beim ersten Versuch korrektes Swift zu schreiben.
- **Den Weg dokumentieren.** Migrationsleitfäden von C, C++ und anderen Sprachen, Benchmarks (einschließlich der Token- und Iterationskosten von KI) und ehrliche Vergleiche – auch dort, wo Swift noch nicht die richtige Wahl ist.
- **Die Einstiegshürde senken.** Vorlagen, Starter-Kits und „good first issue“-Aufgaben für alle, die zu Swift auf Systemebene beitragen möchten.
- **Die Geschichte erzählen.** Artikel, Vorträge und Fallbeispiele, die zeigen, dass Swift über die App-Entwicklung hinaus eine ernsthafte Wahl ist.

## Projekte

| Projekt | Beschreibung | Status |
|---|---|---|
| [SwiftEmbeddedFlatBuffers](https://github.com/nikolay-kapustin/SwiftEmbeddedFlatBuffers) | FlatBuffers für Embedded Swift | Aktiv |
| [SwiftEmbeddSerialization](https://github.com/nikolay-kapustin/SwiftEmbeddSerialization) | Serialisierung für Embedded Swift | Aktiv |
| *Ihr Projekt hier* | [Neuschreibung vorschlagen](#mitmachen) | |

**Bevor Sie neu schreiben, schauen Sie sich um.** Es gibt bereits großartige Swift-Bibliotheken, und wir bauen lieber auf ihnen auf, als sie zu duplizieren:

- [Swift Package Index](https://swiftpackageindex.com): der durchsuchbare Index für Swift-Pakete, mit Angaben zur Plattform- und Swift-Versionskompatibilität jedes Pakets.
- [awesome-swift (Wolg)](https://github.com/Wolg/awesome-swift) und [awesome-swift (matteocrippa)](https://github.com/matteocrippa/awesome-swift), einschließlich des [KI-Abschnitts](https://github.com/matteocrippa/awesome-swift#ai).

## Unsere Prinzipien für jedes Projekt

1. **Standardmäßig sicher.** `unsafe`-Code ist minimal, isoliert, dokumentiert und begründet.
2. **Gemessen, nicht behauptet.** Aussagen zur Performance werden mit reproduzierbaren Benchmarks belegt.
3. **Plattformübergreifend zuerst.** Linux-Unterstützung ist Pflicht; Windows, Android, Wasm und Embedded, wo es sinnvoll ist.
4. **Getestet und dokumentiert.** Jede öffentliche API hat Tests und DocC-Dokumentation.
5. **Freizügige Lizenzen.** Apache 2.0 oder MIT, damit jeder die Arbeit übernehmen kann.
6. **Respektvolle Community.** Wir heißen alle willkommen, auch Rust-, C- und C++-Entwickler. Gerade sie.

## Mitmachen

- ⭐ **Geben Sie Sterne** für Projekte, die Sie nützlich finden. Sichtbarkeit zählt.
- 🛠 **Tragen Sie bei** mit Code, Tests, Benchmarks oder Dokumentation.
- 💡 **Schlagen Sie eine Neuschreibung vor:** Eröffnen Sie eine Diskussion über eine Bibliothek oder ein Werkzeug, das es in Swift geben sollte.
- 📣 **Erzählen Sie davon:** Schreiben Sie über Ihre Erfahrungen mit Swift außerhalb des Apple-Ökosystems.
- 🤝 **Bringen Sie Ihr Projekt** in die Initiative ein. Die Checkliste finden Sie unter [Der Organisation beitreten](https://github.com/SwiftRewriteInitiative/.github/blob/main/JOINING.de.md).

> *Schnelle und sichere Software sollte nicht nur eine Antwort haben. Lassen Sie uns gemeinsam die zweite bauen.*

---

<sub>Die Swift Rewrite Initiative ist eine unabhängige Community-Initiative und steht in keiner Verbindung zu Apple Inc. oder dem Swift-Projekt. Swift und das Swift-Logo sind Marken von Apple Inc.</sub>
