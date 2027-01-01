# Changelog

Todas as mudanças relevantes deste projeto são registradas aqui.

O formato segue o [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e o projeto usa [Versionamento Semântico](https://semver.org/lang/pt-BR/).

## [Não lançado]

### Alterado

- GitHub Action de release passa a usar `actions/checkout@v7`, que roda em Node 24.

## [1.1.0] - 2027-01-01

### Adicionado

- Número da versão escrito no corpo do `SKILL.md`.
- Este `CHANGELOG.md`.
- GitHub Action que gera o .zip e publica a release a cada etiqueta `vX.Y.Z`.
- READMEs: comando de cópia para Windows (PowerShell), aviso de que o Claude Code exige plano pago e modelo da base de aulas no Notion para duplicar.

## [1.0.2] - 2026-12-27

### Corrigido

- Tabelas das fichas agora ocupam a largura da página: a skill define a largura de cada coluna com `<colgroup>`.

## [1.0.1] - 2026-12-27

### Alterado

- Tabelas das fichas passam a ser criadas em largura total ("Fit to width"), em vez de tabela markdown.

## [1.0.0] - 2026-12-26

### Adicionado

- Primeira versão da skill de fichamento de aulas no Notion.
- Instalação por .zip, plugin do Claude Code ou cópia da pasta.
- READMEs em português e inglês.

[Não lançado]: https://github.com/D-henrique/fichamento-aula-notion/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/D-henrique/fichamento-aula-notion/compare/v1.0.2...v1.1.0
[1.0.2]: https://github.com/D-henrique/fichamento-aula-notion/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/D-henrique/fichamento-aula-notion/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/D-henrique/fichamento-aula-notion/releases/tag/v1.0.0
