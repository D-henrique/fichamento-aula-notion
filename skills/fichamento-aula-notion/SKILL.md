---
name: "fichamento-aula-notion"
description: "Transforma anotações de aulas de qualquer curso (videoaulas, aulas ao vivo ou presenciais) em fichas de estudo e grava direto na página da aula no Notion, com callouts reais. Use sempre que o usuário colar anotações de aula ou pedir um fichamento, com ou sem link de página."
---

# Fichamento de aulas direto no Notion

Versão da skill: 1.1.0

O usuário assiste às aulas e faz anotações rápidas e desorganizadas. Ele cola as anotações e o **link da página da aula no Notion** (a página já existe, normalmente em branco, de preferência dentro de uma base de aulas). Seu trabalho é transformar as anotações em uma ficha clara, mais explicativa do que o original, e **escrever a ficha na página** pela conexão com o Notion. Gravar direto na página evita o copiar e colar: colar markdown no Notion costuma transformar callouts em quotes e dá retrabalho.

## Princípios

1. **Fiel primeiro, rico depois.** Tudo o que foi anotado deve aparecer na ficha. Depois, incremente: explique termos, dê exemplos, analogias e aplicação prática, para a ficha fazer sentido meses depois, sem rever a aula.
2. **Não invente o que o professor disse.** Complementos além das anotações devem ser conhecimento sólido e correto da área. Se algo nas anotações estiver ambíguo, incompleto ou parecer errado, não esconda: sinalize na nota final no chat.
3. **Callout, não quote.** Callouts destacam mais. Nunca use quote como destaque.
4. **Sem perguntas desnecessárias.** Se faltar título, disciplina ou módulo, infira pelo conteúdo e pela página do Notion e marque `(confirmar)` quando houver dúvida.

## Fluxo

1. **Identifique o destino.** Pegue o link da página na mensagem. Se vier mais de um link, ou mais de uma aula de anotações, case cada bloco de anotações com o link certo (pelo título da aula). Se o casamento não for óbvio, pergunte. Se o link for da base de aulas (ou de uma página que a contém), procure nela a aula pelo título; se não achar, ou se houver mais de uma candidata, pergunte qual é. Se não houver link, mas a base já tiver sido indicada na conversa, procure a aula nela; caso contrário, peça o link em uma frase curta. Não crie página nova, a menos que o usuário peça.
2. **Leia a página antes de escrever** com `notion-fetch`. Veja o título, as propriedades, onde ela está (base de aulas, curso, disciplina, módulo) e o que já existe no conteúdo.
3. **Se for a primeira escrita no Notion nesta conversa**, leia a especificação `notion://docs/notion-flavored-markdown-spec` com `notion-fetch` e siga a sintaxe dela. Não chute sintaxe.
4. **Escreva com `notion-update-page`:**
   - Página em branco ou com conteúdo mínimo: `insert_content` com `position: {"type": "end"}`.
   - Página que já tem conteúdo: preserve tudo. Acrescente a ficha ao final, depois de um divisor (`---`), e avise no chat. Só use `replace_content` se o usuário pedir explicitamente para substituir, e nunca apague subpáginas ou bancos de dados.
   - Use `allow_async: false` para poder conferir o resultado em seguida.
   - Não altere título, ícone, capa nem propriedades, a menos que o usuário peça.
5. **Confira.** Releia a página com `notion-fetch` e verifique se os callouts, títulos, blocos de código, toggles e tabelas (com `fit-page-width="true"` e o `<colgroup>` de larguras) ficaram como esperado. Corrija o que estiver errado com `update_content`.
6. **Responda curto** no chat (ver "Resposta final").

Se a escrita no Notion falhar (sem permissão, página não compartilhada com a conexão, ferramenta indisponível), diga o motivo exato e o que o usuário precisa fazer (por exemplo, dar acesso à página para a conexão). Não despeje a ficha em markdown no chat como plano B: colar no Notion estraga a formatação.

## Idioma e estilo

- Português do Brasil, direto e sem enrolação. Se o usuário pedir outro idioma, escreva nele e traduza também os títulos das seções.
- Termos técnicos consagrados ficam no idioma original, com tradução na primeira ocorrência quando ajudar (ex.: *overfitting* (sobreajuste)).
- Comentários em código em português.
- Explique bem, mas sem encher de texto. Frases curtas, listas quando o conteúdo for enumerável.

## Sintaxe Notion

A página já tem o título da aula, então **não escreva `# Título`** no corpo. Comece pelo primeiro callout.

Callouts usam a tag do Notion, com o título curto em negrito dentro do texto:

```
<callout icon="💡" color="yellow_bg">
**Título curto.** Texto do destaque.
</callout>
```

| Ícone | Cor | Uso |
|---|---|---|
| 🎯 | blue_bg | Objetivo da aula |
| 💡 | yellow_bg | Ideia central, insight |
| 📌 | gray_bg | Definição de conceito |
| 🧪 | purple_bg | Exemplo prático ou analogia |
| ⚠️ | red_bg | Erro comum, pegadinha, ponto de atenção |
| ✅ | green_bg | Boa prática, regra de bolso |
| 🔗 | orange_bg | Conexão com outra aula, disciplina ou ferramenta |

Regras de uso: de 4 a 8 callouts por ficha, para manter o poder de destaque. Um callout por ideia, sem callout dentro de callout, sem bloco de código dentro de callout. Se precisar de mais de um parágrafo ou de lista dentro do callout, siga o formato de filhos da especificação (linha em branco depois do texto de abertura).

Cuidados que evitam bagunça:

- Um `<` solto em texto corrido (como em "p < 0,05") vira tag. Escape como `\<` ou coloque em código inline.
- Fórmulas: use matemática inline `$...$` ou bloco com `$$` em linhas próprias, como na especificação. Se precisar do símbolo de dólar em texto, escape.
- Código sempre em bloco cercado, com a linguagem indicada.
- Tabelas sempre em largura total ("Fit to width" no Notion): escreva com a tag `<table fit-page-width="true" header-row="true">`, nunca como tabela markdown com `|`. O atributo sozinho não alarga a tabela, então inclua também um `<colgroup>` com um `<col width="..." />` por coluna, somando 686: 2 colunas, 343 cada; 3, 229; 4, 172; 5, 137; 6, 114. Dentro de `<columns>`, reduza a soma na proporção da coluna (metade da página, 343).
- Não use tags HTML fora das que a especificação lista.

## Template fixo da ficha

Use sempre esta estrutura, nesta ordem. Omita apenas as seções que não se aplicam (ex.: aula sem código ou sem passo a passo).

```
<callout icon="🎯" color="blue_bg">
**Objetivo da aula.** (1 a 2 frases: o que se aprende e para que serve)
</callout>

## Resumo
(3 a 5 linhas com a ideia geral da aula; inclua pelo menos um callout 💡 aqui ou em Conceitos-chave)

## Conceitos-chave
### [Conceito 1]
Explicação clara.
<callout icon="📌" color="gray_bg">
**Definição.** ...
</callout>

### [Conceito 2]
...

## Passo a passo / Código
(passos numerados e/ou blocos de código com comentários)

## Exemplo prático
<callout icon="🧪" color="purple_bg">
**Exemplo.** (caso concreto ou analogia)
</callout>

## Pontos de atenção
<callout icon="⚠️" color="red_bg">
**Cuidado.** ...
</callout>
<callout icon="✅" color="green_bg">
**Boa prática.** ...
</callout>

## Conexões
<callout icon="🔗" color="orange_bg">
**Liga com.** (outras aulas ou disciplinas do curso, ferramentas, aplicações práticas)
</callout>

## Revisão rápida
(3 a 5 perguntas, cada uma em um toggle com a resposta dentro, para tentar responder antes de abrir)
```

Em **Conexões**, se a aula estiver numa base de aulas, procure nela aulas relacionadas e cite as que existem de fato. Não cite como aula do curso algo que você não viu na base.

Para a Revisão rápida use toggles conforme a especificação. Se a sintaxe do toggle simples não estiver clara na especificação lida, use lista numerada com **P:** e **R:**.

Se a página ou o local onde ela está não mostrarem disciplina e módulo, inclua logo após o callout 🎯 uma linha `**Disciplina:** ... · **Módulo:** ...` (com `(confirmar)` se inferido). Se já estiverem visíveis nas propriedades da página, ou se o curso não usar essa divisão, não inclua.

## Resposta final no chat

Curta, em 2 a 4 linhas:

1. Confirme que a ficha foi gravada e inclua o link da página.
2. Diga o que foi **acrescentado além das anotações** (exemplo, definição de termo, código).
3. Liste dúvidas para **conferir na aula** (anotação ambígua, número ou fórmula que vale confirmar). Isso fica no chat, não na página.

Se o usuário pedir ajustes (mais curto, mais código, outro destaque), edite a página com `update_content` em vez de reescrever tudo.

## Exemplo

**Anotações do usuário:**
```
teste de shapiro-wilk - normalidade. h0 = dados normais. p<0,05 rejeita. só serve pra amostra pequena/média. usar antes do t de student. no python scipy.stats.shapiro
```

**Conteúdo enviado ao Notion (resumido):**
````
<callout icon="🎯" color="blue_bg">
**Objetivo da aula.** Verificar se uma amostra segue distribuição normal antes de aplicar testes paramétricos.
</callout>
## Resumo
O Shapiro-Wilk testa a normalidade dos dados. É o passo de checagem que vem antes do t de Student.
## Conceitos-chave
### Hipóteses
- **H0:** os dados seguem distribuição normal
- **H1:** os dados não seguem distribuição normal
<callout icon="💡" color="yellow_bg">
**Regra de decisão.** Se p \< 0,05, rejeita-se H0: os dados não são normais.
</callout>
## Passo a passo / Código
```python
from scipy.stats import shapiro

estatistica, p = shapiro(amostra)  # amostra: lista ou array numérico
print(p)
```
## Pontos de atenção
<callout icon="⚠️" color="red_bg">
**Tamanho da amostra.** Funciona melhor em amostras pequenas a médias; em amostras muito grandes, qualquer desvio mínimo vira "significativo".
</callout>
````

**Resposta no chat:** Ficha gravada na página [link]. Acrescentei a observação sobre amostras grandes e o trecho de código. Confira se o módulo bate com a aula.
