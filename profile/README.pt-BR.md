<div align="center">

# Swift Rewrite Initiative

**Rápido. Seguro. Eficiente para pessoas e IA. Em todo lugar.**

*Uma iniciativa open source para tornar Swift a alternativa rápida e segura mais próxima para software de sistemas, servidores, embarcados e multiplataforma.*

[English](https://github.com/SwiftRewriteInitiative) · [Русский](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.ru.md) · [简体中文](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.zh-CN.md) · [Español](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.es.md) · **Português** · [日本語](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.ja.md) · [한국어](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.ko.md) · [Deutsch](https://github.com/SwiftRewriteInitiative/.github/blob/main/profile/README.de.md)

</div>

---

## Por que existimos

A indústria finalmente concordou em algo importante: **segurança de memória não é opcional.** Buffer overflows, use-after-free e condições de corrida nos custaram décadas de vulnerabilidades, quedas e tempo de engenharia desperdiçado. Governos, agências de cibersegurança e grandes empresas hoje recomendam abertamente linguagens com segurança de memória para código novo e para reescrever componentes críticos.

E o que está em jogo acaba de aumentar. **Entramos na era dos ataques assistidos por IA.** LLMs e agentes de programação autônomos conseguem ler, fazer fuzzing e sondar código numa escala que nenhuma equipe humana conseguiria acompanhar. O número de vulnerabilidades descobertas a cada dia cresce rapidamente e vai continuar crescendo. Cada parser, driver e serviço de rede sem segurança de memória está sendo examinado agora por máquinas incansáveis, tanto por defensores quanto por atacantes. Nesse mundo, o compilador eliminar uma classe inteira de bugs não é um luxo. É o mínimo.

Rust merece enorme crédito por liderar a mudança para a programação de sistemas segura. Provou que uma linguagem pode ser segura *e* rápida, sem coletor de lixo, e mudou o que os desenvolvedores esperam de suas ferramentas. Rust é uma linguagem segura, sem dúvida. Swift também é.

Mas uma única resposta não basta. Um ecossistema saudável precisa de **escolha**. Equipes, domínios e pessoas diferentes precisam de compromissos diferentes. Acreditamos que Swift é a alternativa mais próxima e prática nesse caminho, e que ela está muito pouco representada fora do mundo Apple.

**A Swift Rewrite Initiative existe para mudar isso.**

## No que acreditamos

### 1. Segurança deve ser o padrão, não uma recompensa pelo sofrimento
Swift é segura em memória por padrão. Limites são verificados, valores são inicializados, optionals substituem ponteiros nulos, o `switch` sobre enums é exaustivo e, desde o Swift 6, o compilador consegue provar a ausência de condições de corrida em tempo de compilação. Você obtém garantias fortes sem brigar com a linguagem, e o código que um atacante ou um scanner de IA pode quebrar fica reduzido a pequenas ilhas `unsafe` explícitas.

### 2. Desempenho sem coletor de lixo
Swift compila para código nativo via LLVM. Usa contagem de referências determinística em vez de um GC de rastreamento, então não há pausas "stop-the-world". Quando você precisa de controle total, Swift oferece tipos de valor, tipos não copiáveis (`~Copyable`), ownership explícito com `borrowing` / `consuming` e acesso à memória sem cópias via `Span`.

### 3. Uma linguagem segura e barata para a IA escrever
Cada vez mais código é escrito por agentes de programação, e a linguagem em que eles escrevem tem um custo real: **tokens, janela de contexto e tempo até uma solução funcionando.**

Pela nossa experiência, os agentes chegam a uma solução correta e que compila em Swift com menos idas e vindas do que em Rust. As regras de ownership e lifetimes, os trait bounds e os tipos de erro verbosos de Rust são poderosos, mas para um agente costumam significar ciclos extras de compilar e corrigir e diagnósticos longos que consomem a janela de contexto. A inferência de tipos de Swift, seu modelo de ownership mais simples para o código do dia a dia e o tratamento de erros direto baseado em `throws` tendem a convergir mais rápido. Menos iterações significam **entregas mais rápidas e contas de inferência menores.** *(Essa vantagem é menor em Embedded Swift, onde o código fica mais próximo do hardware e exige um tratamento mais explícito. Pretendemos medir tudo isso e publicar benchmarks reproduzíveis.)*

Provavelmente é ainda mais barato para um agente escrever Go. Mas Go não impede condições de corrida em tempo de compilação: seu race detector só detecta as corridas que acontecem durante uma execução de testes, e uma corrida em uma interface, slice ou map pode corromper a memória. Desreferenciar um ponteiro nil continua sendo um crash em tempo de execução, e não há enums exaustivos para garantir que todos os casos sejam tratados. Swift está no ponto ideal: **perto de Go em eficiência para IA, perto de Rust em garantias de segurança.**

### 4. Legível onde pessoas ainda revisam
Uma parcela crescente do código hoje é revisada por agentes de IA independentes, e não lida linha por linha por pessoas. Mas muitos sistemas ainda exigem que um humano olhe o código: componentes críticos de segurança, setores regulados, firmware relacionado à segurança física, auditorias e investigação de incidentes. Ali, **legibilidade é um recurso de segurança.** Swift foi projetada para ser clara, para que um revisor humano entenda, de forma rápida e confiante, o que o código faz e o que um agente mudou. Segurança que só especialistas conseguem ler é segurança frágil.

### 5. Interoperabilidade vence o isolamento
Ninguém reescreve o mundo em um dia. Swift conversa diretamente com **C** e **C++** sem bindings escritos à mão (o `Span` de Swift agora faz ponte direta com o `std::span` do C++20) e tem interoperabilidade crescente com **Java**. Isso torna Swift ideal para reescritas *incrementais*: substitua um módulo por vez e continue entregando.

### 6. Swift não é só para a Apple
Swift é open source (Apache 2.0) e roda em **Linux, Windows, Android, WebAssembly e microcontroladores**. Gera binários Linux totalmente estáticos, move servidores em produção e, com **Embedded Swift**, cabe em imagens de firmware minúsculas. Resultados reais já estão publicados no swift.org:

- [Swift na Apple: migrando o serviço Password Monitoring a partir de Java](https://www.swift.org/blog/swift-at-apple-migrating-the-password-monitoring-service-from-java/)
- [Swift na Apple: migrando o interpretador de hinting TrueType a partir de C](https://www.swift.org/blog/migrating-truetype-hinting-to-swift/): um parser crítico de segurança reescrito em Swift com segurança de memória, em média 13% mais rápido que o código C que substituiu
- [Swift em escala: construindo o serviço de analytics TelemetryDeck](https://www.swift.org/blog/building-privacy-first-analytics-with-swift/)
- [Levando o Goodnotes para a web com Swift e WebAssembly](https://www.swift.org/blog/bringing-goodnotes-to-web-with-swift/)

A linguagem está pronta. O ecossistema simplesmente ainda não a alcançou. Essa é a lacuna que queremos fechar.

### 7. Revelação progressiva da complexidade
Com assistentes de IA, as pessoas não aprendem mais uma linguagem só pelos livros; aprendem trabalhando com um agente em tarefas reais. Swift combina bem com isso: código simples se lê como pseudocódigo, e as ferramentas avançadas (layout manual de memória, SIMD, tipos não copiáveis, código bare-metal) só aparecem quando você realmente precisa delas.

### 8. Alternativa, não inimiga
Não estamos aqui para lutar contra Rust. Estamos aqui para garantir que os desenvolvedores tenham uma **segunda opção forte** para software rápido e seguro. A competição entre boas linguagens faz as duas avançarem. Vamos aprender com Rust, adotar boas ideias e dar crédito a quem merece.

## O que fazemos

- **Reescrevemos blocos fundamentais críticos em Swift.** Parsers, formatos de serialização, compressão, wrappers de criptografia, rede, ferramentas de linha de comando, drivers. Começando pelas bibliotecas que destravam mais projetos e pelas mais expostas a entradas não confiáveis.
- **Investimos em Embedded Swift.** Embedded Swift é uma iniciativa jovem e está evoluindo rápido: cada versão leva mais da linguagem completa aos microcontroladores (o Swift 6.4 adicionou tipos `any` gerais e um tratamento de erros mais rico). Acreditamos que essa é a direção certa para todo o ecossistema: uma única linguagem segura e moderna, da nuvem ao firmware. Vamos construir as bibliotecas, drivers, exemplos e ferramentas de que ela precisa, reportar problemas upstream e fazê-la crescer junto com a comunidade Swift.
- **Fazemos crescer o ecossistema multiplataforma.** Bibliotecas que funcionam em Linux, Windows, Android, WebAssembly e alvos embarcados, não só nas plataformas Apple.
- **Tornamos Swift amigável para agentes.** APIs claras, boa documentação DocC e exemplos que ajudam pessoas e agentes de programação a escrever Swift correto na primeira tentativa.
- **Documentamos o caminho.** Guias de migração de C, C++ e outras linguagens, benchmarks (incluindo custos de tokens e iterações de IA) e comparações honestas, inclusive onde Swift ainda não é a escolha certa.
- **Reduzimos a barreira de entrada.** Templates, kits iniciais e tarefas "good first issue" para quem quer contribuir com Swift em nível de sistemas.
- **Contamos a história.** Artigos, palestras e casos que provam que Swift é uma escolha séria além do desenvolvimento de apps.

## Projetos

| Projeto | Descrição | Status |
|---|---|---|
| [SwiftEmbeddedFlatBuffers](https://github.com/nikolay-kapustin/SwiftEmbeddedFlatBuffers) | FlatBuffers para Embedded Swift | Ativo |
| [SwiftEmbeddSerialization](https://github.com/nikolay-kapustin/SwiftEmbeddSerialization) | Serialização para Embedded Swift | Ativo |
| *Seu projeto aqui* | [Proponha uma reescrita](#como-participar) | |

**Antes de reescrever, olhe ao redor.** Ótimas bibliotecas Swift já existem, e preferimos construir sobre elas a duplicá-las:

- [Swift Package Index](https://swiftpackageindex.com): o índice pesquisável de pacotes Swift, com a compatibilidade de plataformas e versões do Swift de cada um.
- [awesome-swift (Wolg)](https://github.com/Wolg/awesome-swift) e [awesome-swift (matteocrippa)](https://github.com/matteocrippa/awesome-swift), incluindo sua [seção de IA](https://github.com/matteocrippa/awesome-swift#ai).

## Nossos princípios para cada projeto

1. **Seguro por padrão.** Código `unsafe` é mínimo, isolado, documentado e justificado.
2. **Medido, não alegado.** Afirmações de desempenho vêm com benchmarks reproduzíveis.
3. **Multiplataforma em primeiro lugar.** Suporte a Linux é obrigatório; Windows, Android, Wasm e Embedded onde fizer sentido.
4. **Testado e documentado.** Toda API pública tem testes e documentação DocC.
5. **Licenças permissivas.** Apache 2.0 ou MIT, para que qualquer pessoa possa adotar o trabalho.
6. **Comunidade respeitosa.** Damos as boas-vindas a todos, incluindo desenvolvedores Rust, C e C++. Especialmente a eles.

## Como participar

- ⭐ **Dê uma estrela** aos projetos que você acha úteis. Visibilidade importa.
- 🛠 **Contribua** com código, testes, benchmarks ou documentação.
- 💡 **Proponha uma reescrita:** abra uma discussão descrevendo uma biblioteca ou ferramenta que deveria existir em Swift.
- 📣 **Espalhe a palavra:** escreva sobre sua experiência com Swift fora do ecossistema Apple.
- 🤝 **Traga seu projeto** para a iniciativa. Veja [como entrar na organização](https://github.com/SwiftRewriteInitiative/.github/blob/main/JOINING.pt-BR.md) para a lista de requisitos.

> *Software rápido e seguro não deveria ter uma única resposta. Vamos construir a segunda juntos.*

---

<sub>A Swift Rewrite Initiative é um esforço comunitário independente e não é afiliada à Apple Inc. nem ao projeto Swift. Swift e o logotipo Swift são marcas registradas da Apple Inc.</sub>
