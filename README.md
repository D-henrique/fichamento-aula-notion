# Fichamento de aulas no Notion

Uma [skill do Claude](https://code.claude.com/docs/en/skills) que transforma anotações rápidas de aula em uma ficha de estudo organizada e grava direto na página da aula no Notion. Serve para qualquer curso: faculdade, pós, curso online ou livre.

Você cola as anotações e o link da página. O Claude monta a ficha com objetivo, resumo, conceitos-chave, exemplo prático, pontos de atenção, conexões e perguntas de revisão, usando callouts reais do Notion.

## O que você precisa

1. **Claude** (app, claude.ai ou Claude Code).
2. **Conta no Notion conectada ao Claude** ([como conectar](#conectar-o-notion)).
3. **Uma base de aulas no Notion** que o Claude possa acessar ([como montar](#a-base-de-aulas)). É o que dá o melhor rendimento.

## A base de aulas

Crie uma base de dados no Notion em que **cada aula é uma página**. Com ela, o Claude entende de qual curso e disciplina é a aula, encontra a página pelo título e faz conexões com aulas que você já fichou.

Um modelo simples:

| Propriedade | Tipo | Para quê |
|---|---|---|
| Aula | Título | Nome da aula |
| Curso ou disciplina | Seleção | Agrupar e relacionar aulas |
| Módulo | Texto ou seleção | Opcional |
| Data | Data | Opcional |

A base pode ser uma página solta ou ficar dentro de outra página (um "Diário de Aulas", por exemplo). Organize como preferir: a skill não depende desses nomes. Só confirme que a conexão do Claude tem acesso a ela.

A skill também funciona com o link de uma página avulsa, mas sem o contexto das outras aulas.

## Instalação

Escolha **uma** das opções.

### App do Claude ou claude.ai

1. Baixe o [fichamento-aula-notion.zip](https://github.com/D-henrique/fichamento-aula-notion/releases/latest/download/fichamento-aula-notion.zip).
2. Em **Settings > Capabilities**, ative a execução de código e criação de arquivos.
3. Abra **Customize > Skills**, clique em **+** e envie o .zip. Em versões mais novas, o caminho é **Plugins > Add**.

Os nomes dos menus mudam com o tempo; se não encontrar, veja o [guia oficial](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### Claude Code, como plugin

```bash
claude plugin marketplace add D-henrique/fichamento-aula-notion
```

```bash
claude plugin install fichamento-aula-notion@fichamento-aula-notion
```

### Claude Code, copiando a pasta

```bash
git clone https://github.com/D-henrique/fichamento-aula-notion.git
```

```bash
mkdir -p ~/.claude/skills && cp -r fichamento-aula-notion/skills/fichamento-aula-notion ~/.claude/skills/
```

## Conectar o Notion

**App ou claude.ai:** nas configurações de conectores, procure por **Notion**, conecte e autorize o seu workspace.

**Claude Code:**

```bash
claude mcp add --scope user --transport http notion https://mcp.notion.com/mcp
```

Depois, dentro do Claude Code, rode `/mcp` e conclua o login.

## Como usar

1. Crie a página da aula na sua base (pode ficar em branco).
2. No Claude, cole as anotações e o link da página:

```text
Ficha essa aula: https://www.notion.so/sua-pagina

teste de shapiro-wilk - normalidade. h0 = dados normais. p<0,05 rejeita.
só serve pra amostra pequena/média. usar antes do t de student.
```

3. O Claude grava a ficha na página e responde no chat com o que acrescentou e o que vale conferir na aula.

Se a página já tiver conteúdo, a ficha é acrescentada ao final, sem apagar nada.

## Personalize

A skill é um único arquivo de texto: [`SKILL.md`](skills/fichamento-aula-notion/SKILL.md). Edite à vontade:

- **Template da ficha:** adicione, remova ou reordene seções.
- **Callouts:** troque ícones, cores e a quantidade por ficha.
- **Idioma e tom:** o padrão é português do Brasil.
- **Seu curso:** descreva disciplinas, professores ou o nome da sua base para o Claude acertar mais.

Se você instalou pelo .zip, edite o arquivo, compacte a pasta `fichamento-aula-notion` de novo e reenvie.

## Bom saber

- As anotações e o conteúdo das páginas acessadas são processados pelo Claude. Não inclua dados sensíveis.
- A ficha completa o que você anotou com explicações e exemplos. Confira os pontos importantes com o material da aula.

## Contribuições

Sugestões e problemas: abra uma [issue](https://github.com/D-henrique/fichamento-aula-notion/issues) ou um pull request.

## Licença

[MIT](LICENSE)
