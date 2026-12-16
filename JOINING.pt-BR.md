# Como entrar na Swift Rewrite Initiative

[English](JOINING.md) · [Русский](JOINING.ru.md) · [简体中文](JOINING.zh-CN.md) · [Español](JOINING.es.md) · **Português** · [日本語](JOINING.ja.md) · [한국어](JOINING.ko.md) · [Deutsch](JOINING.de.md)

Há duas formas de entrar: como **membro** (uma pessoa) ou com um **projeto** (um repositório transferido para a organização ou listado por ela). Em ambos os casos, os mantenedores avaliam o pedido com base nas listas de verificação abaixo.

## Tornando-se membro

Abra uma issue em [`.github`](https://github.com/SwiftRewriteInitiative/.github/issues) com o título `Membership: <seu usuário do GitHub>` e confirme:

- [ ] Li o [manifesto](https://github.com/SwiftRewriteInitiative) e compartilho seus objetivos.
- [ ] Concordo em seguir o Código de Conduta ([Contributor Covenant](https://www.contributor-covenant.org/)).
- [ ] Contribuí com pelo menos um pull request aceito, revisão, benchmark ou artigo para um projeto da iniciativa, **ou** estou trazendo um projeto que atende à lista abaixo.
- [ ] Tenho a autenticação de dois fatores ativada no GitHub.

## Trazendo um projeto

Abra uma issue com o título `Project: <nome do repositório>`, com um link para o repositório e uma breve descrição. O projeto deve atender aos itens a seguir.

### Obrigatório

- [ ] **Propósito.** O projeto se encaixa no manifesto: uma biblioteca, ferramenta ou reescrita em Swift que faz o ecossistema crescer além das plataformas Apple.
- [ ] **Licença.** Apache 2.0 ou MIT. Todo o código pode ser redistribuído sob ela.
- [ ] **Segurança.** As APIs `unsafe` são mínimas e isoladas, e cada uso é comentado com uma justificativa. Compila no modo de linguagem Swift 6 (strict concurrency) sem avisos de condição de corrida.
- [ ] **Linux.** Compila e passa nos testes no Linux.
- [ ] **CI.** Build e testes rodam automaticamente em cada pull request.
- [ ] **Testes.** A API pública é coberta por testes.
- [ ] **Documentação.** Um README com propósito, instalação, um exemplo mínimo e plataformas suportadas. A API pública é documentada (DocC).
- [ ] **Swift Package Manager.** O projeto é um pacote SwiftPM.
- [ ] **Mantenedor.** Pelo menos um mantenedor ativo que responde a issues e pull requests.

### Recomendado

- [ ] Suporta Windows, Android, WebAssembly ou Embedded Swift onde fizer sentido.
- [ ] Afirmações de desempenho são apoiadas por benchmarks reproduzíveis, de preferência comparando com a biblioteca em C, C++ ou Rust que ele substitui.
- [ ] Está listado no [Swift Package Index](https://swiftpackageindex.com).
- [ ] Tem tarefas "good first issue" para novos contribuidores.
- [ ] Inclui um `CONTRIBUTING.md` e uma política de segurança (`SECURITY.md`).

## Avaliação

1. Um mantenedor avalia a issue com base na lista, normalmente em até duas semanas.
2. Os itens faltantes são listados na issue; você pode corrigi-los e pedir uma nova avaliação.
3. Após a aprovação, o repositório é transferido para a organização (ou apenas listado por ela, se você preferir mantê-lo na sua conta), e você mantém os direitos de mantenedor.

Um projeto pode passar para o status "arquivado" se ficar sem manutenção por 12 meses. Os autores originais são sempre creditados.
