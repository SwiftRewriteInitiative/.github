<div align="center">

# Swift Rewrite Initiative

**Rápido. Seguro. Eficiente para personas e IA. En todas partes.**

*Una iniciativa de código abierto para convertir Swift en la alternativa rápida y segura más cercana para software de sistemas, servidores, embebido y multiplataforma.*

[English](https://github.com/SwiftRewriteInitiative) · [Русский](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.ru.md) · [简体中文](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.zh-CN.md) · **Español** · [Português](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.pt-BR.md) · [日本語](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.ja.md) · [한국어](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.ko.md) · [Deutsch](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.de.md)

</div>

---

## Por qué existimos

La industria por fin se ha puesto de acuerdo en algo importante: **la seguridad de memoria no es opcional.** Los desbordamientos de búfer, los use-after-free y las condiciones de carrera nos han costado décadas de vulnerabilidades, caídas y tiempo de ingeniería desperdiciado. Gobiernos, agencias de ciberseguridad y grandes empresas recomiendan hoy abiertamente lenguajes con seguridad de memoria para el código nuevo y para reescribir componentes críticos.

Y lo que está en juego acaba de aumentar. **Hemos entrado en la era de los ataques asistidos por IA.** Los LLM y los agentes de programación autónomos pueden leer, hacer fuzzing y sondear código a una escala que ningún equipo humano podría igualar. El número de vulnerabilidades descubiertas cada día crece rápidamente y seguirá creciendo. Cada parser, driver y servicio de red sin seguridad de memoria está siendo examinado ahora por máquinas incansables, tanto por defensores como por atacantes. En este mundo, que el compilador descarte toda una clase de errores no es un lujo. Es lo mínimo.

Rust merece un enorme reconocimiento por liderar el cambio hacia la programación de sistemas segura. Demostró que un lenguaje puede ser seguro *y* rápido, sin recolector de basura, y cambió lo que los desarrolladores esperan de sus herramientas. Rust es un lenguaje seguro, sin duda. Swift también.

Pero una sola respuesta no basta. Un ecosistema sano necesita **opciones**. Equipos, dominios y personas distintas necesitan compromisos distintos. Creemos que Swift es la alternativa más cercana y práctica en ese camino, y que está muy poco representado fuera del mundo de Apple.

**Swift Rewrite Initiative existe para cambiar eso.**

## En qué creemos

### 1. La seguridad debe ser el comportamiento por defecto, no una recompensa por sufrir
Swift es seguro en memoria por defecto. Se comprueban los límites, los valores se inicializan, los opcionales sustituyen a los punteros nulos, el `switch` sobre enums es exhaustivo y, desde Swift 6, el compilador puede demostrar en tiempo de compilación la ausencia de condiciones de carrera. Obtienes garantías sólidas sin pelearte con el lenguaje, y el código que un atacante o un escáner de IA puede romper se reduce a pequeñas islas `unsafe` explícitas.

### 2. Rendimiento sin recolector de basura
Swift compila a código nativo mediante LLVM. Usa conteo de referencias determinista en lugar de un GC de rastreo, así que no hay pausas «stop-the-world». Cuando necesitas control total, Swift te ofrece tipos de valor, tipos no copiables (`~Copyable`), propiedad explícita con `borrowing` / `consuming` y acceso a memoria sin copias mediante `Span`.

### 3. Un lenguaje seguro y barato de escribir para la IA
Cada vez más código lo escriben agentes de programación, y el lenguaje en el que escriben tiene un coste real: **tokens, ventana de contexto y tiempo hasta una solución que funcione.**

Según nuestra experiencia, los agentes llegan a una solución correcta y que compila en Swift con menos idas y vueltas que en Rust. Las reglas de propiedad y lifetimes, los trait bounds y los tipos de error verbosos de Rust son potentes, pero para un agente suelen significar ciclos extra de compilar y corregir, y diagnósticos largos que consumen la ventana de contexto. La inferencia de tipos de Swift, su modelo de propiedad más sencillo para el código cotidiano y su manejo de errores directo basado en `throws` tienden a converger más rápido. Menos iteraciones significan **entregas más rápidas y facturas de inferencia más bajas.** *(Esta ventaja es menor en Embedded Swift, donde el código está más cerca del hardware y requiere un manejo más explícito. Tenemos la intención de medir todo esto y publicar benchmarks reproducibles.)*

Probablemente a un agente le resulte aún más barato escribir Go. Pero Go no evita las condiciones de carrera en tiempo de compilación: su race detector solo detecta las que ocurren durante una ejecución de tests, y una carrera sobre una interfaz, un slice o un map puede corromper la memoria. Desreferenciar un puntero nil sigue siendo un fallo en tiempo de ejecución, y no hay enums exhaustivos que garanticen que se maneja cada caso. Swift está en el punto óptimo: **cerca de Go en eficiencia para la IA, cerca de Rust en garantías de seguridad.**

### 4. Legible donde las personas aún revisan
Una parte creciente del código la revisan hoy agentes de IA independientes en lugar de personas línea por línea. Pero muchos sistemas siguen exigiendo que una persona mire el código: componentes críticos para la seguridad, industrias reguladas, firmware relacionado con la seguridad física, auditorías e investigación de incidentes. Ahí, **la legibilidad es una característica de seguridad.** Swift fue diseñado para ser claro, de modo que un revisor humano entienda rápido y con confianza qué hace el código y qué cambió un agente. La seguridad que solo los expertos pueden leer es una seguridad frágil.

### 5. La interoperabilidad vence al aislamiento
Nadie reescribe el mundo en un día. Swift habla directamente con **C** y **C++** sin bindings escritos a mano (el `Span` de Swift ahora se conecta directamente con `std::span` de C++20), y tiene una interoperabilidad creciente con **Java**. Eso hace de Swift la opción ideal para reescrituras *incrementales*: sustituye un módulo cada vez y sigue entregando.

### 6. Swift no es solo para Apple
Swift es de código abierto (Apache 2.0) y funciona en **Linux, Windows, Android, WebAssembly y microcontroladores**. Genera binarios de Linux totalmente estáticos, impulsa servidores en producción y, con **Embedded Swift**, cabe en imágenes de firmware diminutas. Ya hay resultados reales publicados en swift.org:

- [Swift en Apple: migración del servicio Password Monitoring desde Java](https://www.swift.org/blog/swift-at-apple-migrating-the-password-monitoring-service-from-java/)
- [Swift en Apple: migración del intérprete de hinting TrueType desde C](https://www.swift.org/blog/migrating-truetype-hinting-to-swift/): un parser crítico para la seguridad reescrito en Swift con seguridad de memoria, de media un 13 % más rápido que el código C al que sustituyó
- [Swift a escala: construcción del servicio de analítica TelemetryDeck](https://www.swift.org/blog/building-privacy-first-analytics-with-swift/)
- [Llevando Goodnotes a la web con Swift y WebAssembly](https://www.swift.org/blog/bringing-goodnotes-to-web-with-swift/)

El lenguaje está listo. Simplemente, el ecosistema aún no lo ha alcanzado. Esa es la brecha que queremos cerrar.

### 7. Revelación progresiva de la complejidad
Con los asistentes de IA, ya no se aprende un lenguaje solo con libros; se aprende trabajando con un agente en tareas reales. Swift encaja bien en esto: el código sencillo se lee como pseudocódigo, y las herramientas avanzadas (distribución manual de memoria, SIMD, tipos no copiables, código bare-metal) solo aparecen cuando realmente las necesitas.

### 8. Alternativa, no enemigo
No estamos aquí para luchar contra Rust. Estamos aquí para que los desarrolladores tengan una **segunda opción sólida** para software rápido y seguro. La competencia entre buenos lenguajes hace avanzar a ambos. Aprenderemos de Rust, tomaremos sus buenas ideas y daremos crédito donde corresponda.

## Qué hacemos

- **Reescribimos bloques fundamentales críticos en Swift.** Parsers, formatos de serialización, compresión, wrappers de criptografía, redes, herramientas de línea de comandos, drivers. Empezando por las bibliotecas que desbloquean más proyectos y por las más expuestas a entradas no confiables.
- **Invertimos en Embedded Swift.** Embedded Swift es un esfuerzo joven y evoluciona rápido: cada versión lleva más del lenguaje completo a los microcontroladores (Swift 6.4 añadió tipos `any` generales y un manejo de errores más rico). Creemos que es la dirección correcta para todo el ecosistema: un único lenguaje seguro y moderno desde la nube hasta el firmware. Construiremos las bibliotecas, drivers, ejemplos y herramientas que necesita, reportaremos problemas upstream y lo haremos crecer junto con la comunidad de Swift.
- **Hacemos crecer el ecosistema multiplataforma.** Bibliotecas que funcionan en Linux, Windows, Android, WebAssembly y plataformas embebidas, no solo en Apple.
- **Hacemos Swift amigable para agentes.** APIs claras, buena documentación DocC y ejemplos que ayudan tanto a personas como a agentes de programación a escribir Swift correcto al primer intento.
- **Documentamos el camino.** Guías de migración desde C, C++ y otros lenguajes, benchmarks (incluidos los costes de tokens e iteraciones de la IA) y comparaciones honestas, incluidos los casos en que Swift aún no es la opción adecuada.
- **Bajamos la barrera de entrada.** Plantillas, kits de inicio y tareas «good first issue» para quienes quieran contribuir a Swift a nivel de sistemas.
- **Contamos la historia.** Artículos, charlas y casos de éxito que demuestran que Swift es una opción seria más allá del desarrollo de apps.

## Proyectos

| Proyecto | Descripción | Estado |
|---|---|---|
| [SwiftEmbeddedFlatBuffers](https://github.com/nikolay-kapustin/SwiftEmbeddedFlatBuffers) | FlatBuffers para Embedded Swift | Activo |
| [SwiftEmbeddSerialization](https://github.com/nikolay-kapustin/SwiftEmbeddSerialization) | Serialización para Embedded Swift | Activo |
| *Tu proyecto aquí* | [Propón una reescritura](#cómo-participar) | |

**Antes de reescribir, mira a tu alrededor.** Ya existen grandes bibliotecas en Swift, y preferimos construir sobre ellas que duplicarlas:

- [Swift Package Index](https://swiftpackageindex.com): el índice de paquetes Swift con búsqueda, con la compatibilidad de plataformas y versiones de Swift de cada uno.
- [awesome-swift (Wolg)](https://github.com/Wolg/awesome-swift) y [awesome-swift (matteocrippa)](https://github.com/matteocrippa/awesome-swift), incluida su [sección de IA](https://github.com/matteocrippa/awesome-swift#ai).

## Nuestros principios para cada proyecto

1. **Seguro por defecto.** El código `unsafe` es mínimo, aislado, documentado y justificado.
2. **Medido, no proclamado.** Las afirmaciones de rendimiento van acompañadas de benchmarks reproducibles.
3. **Multiplataforma primero.** El soporte de Linux es obligatorio; Windows, Android, Wasm y Embedded cuando tenga sentido.
4. **Con tests y documentación.** Toda API pública tiene tests y documentación DocC.
5. **Licencias permisivas.** Apache 2.0 o MIT, para que cualquiera pueda adoptar el trabajo.
6. **Comunidad respetuosa.** Damos la bienvenida a todos, incluidos los desarrolladores de Rust, C y C++. Especialmente a ellos.

## Cómo participar

- ⭐ **Dale una estrella** a los proyectos que te resulten útiles. La visibilidad importa.
- 🛠 **Contribuye** con código, tests, benchmarks o documentación.
- 💡 **Propón una reescritura:** abre una discusión describiendo una biblioteca o herramienta que debería existir en Swift.
- 📣 **Corre la voz:** escribe sobre tu experiencia con Swift fuera del ecosistema de Apple.
- 🤝 **Trae tu proyecto** a la iniciativa. Consulta [cómo unirse a la organización](https://github.com/SwiftRewriteInitiative/.github/blob/main/JOINING.es.md) para ver la lista de requisitos.

> *El software rápido y seguro no debería tener una sola respuesta. Construyamos juntos la segunda.*

---

<sub>Swift Rewrite Initiative es un esfuerzo comunitario independiente y no está afiliado a Apple Inc. ni al proyecto Swift. Swift y el logotipo de Swift son marcas comerciales de Apple Inc.</sub>
