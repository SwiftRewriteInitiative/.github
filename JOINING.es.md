# Cómo unirse a Swift Rewrite Initiative

[English](JOINING.md) · [Русский](JOINING.ru.md) · [简体中文](JOINING.zh-CN.md) · **Español** · [Português](JOINING.pt-BR.md) · [日本語](JOINING.ja.md) · [한국어](JOINING.ko.md) · [Deutsch](JOINING.de.md)

Hay dos formas de unirse: como **miembro** (una persona) o con un **proyecto** (un repositorio que se transfiere a la organización o que esta incluye en su lista). En ambos casos, los mantenedores revisan la solicitud según las listas de comprobación siguientes.

## Hacerse miembro

Abre un issue en [`.github`](https://github.com/SwiftRewriteInitiative/.github/issues) con el título `Membership: <tu usuario de GitHub>` y confirma:

- [ ] He leído el [manifiesto](https://github.com/SwiftRewriteInitiative) y comparto sus objetivos.
- [ ] Acepto seguir el Código de Conducta ([Contributor Covenant](https://www.contributor-covenant.org/)).
- [ ] He aportado al menos un pull request aceptado, una revisión, un benchmark o un artículo a un proyecto de la iniciativa, **o** traigo un proyecto que cumple la lista de abajo.
- [ ] Tengo activada la autenticación en dos pasos en GitHub.

## Traer un proyecto

Abre un issue con el título `Project: <nombre del repositorio>`, con un enlace al repositorio y una breve descripción. El proyecto debe cumplir lo siguiente.

### Obligatorio

- [ ] **Propósito.** El proyecto encaja con el manifiesto: una biblioteca, herramienta o reescritura en Swift que hace crecer el ecosistema más allá de las plataformas de Apple.
- [ ] **Licencia.** Apache 2.0 o MIT. Todo el código puede redistribuirse bajo ella.
- [ ] **Seguridad.** Las APIs `unsafe` son mínimas y están aisladas, y cada uso está comentado con su justificación. Compila en el modo de lenguaje Swift 6 (strict concurrency) sin advertencias de condiciones de carrera.
- [ ] **Linux.** Compila y pasa los tests en Linux.
- [ ] **CI.** La compilación y los tests se ejecutan automáticamente en cada pull request.
- [ ] **Tests.** La API pública está cubierta por tests.
- [ ] **Documentación.** Un README con el propósito, la instalación, un ejemplo mínimo y las plataformas soportadas. La API pública está documentada (DocC).
- [ ] **Swift Package Manager.** El proyecto es un paquete SwiftPM.
- [ ] **Mantenedor.** Al menos un mantenedor activo que responda a issues y pull requests.

### Recomendado

- [ ] Soporta Windows, Android, WebAssembly o Embedded Swift cuando tiene sentido.
- [ ] Las afirmaciones de rendimiento están respaldadas por benchmarks reproducibles, idealmente frente a la biblioteca en C, C++ o Rust que sustituye.
- [ ] Está listado en [Swift Package Index](https://swiftpackageindex.com).
- [ ] Tiene tareas «good first issue» para nuevos colaboradores.
- [ ] Incluye un `CONTRIBUTING.md` y una política de seguridad (`SECURITY.md`).

## Revisión

1. Un mantenedor revisa el issue según la lista, normalmente en un plazo de dos semanas.
2. Los puntos que falten se indican en el issue; puedes corregirlos y pedir una nueva revisión.
3. Una vez aprobado, el repositorio se transfiere a la organización (o se enlaza desde ella, si prefieres mantenerlo en tu cuenta), y conservas los permisos de mantenedor.

Un proyecto puede pasar al estado «archivado» si permanece sin mantenimiento durante 12 meses. Siempre se reconoce a los autores originales.
