# Getting better results (Como ter resultados melhores)

| Plataforma | Curso | Aula | Situação | Fonte |
| --- | --- | --- | --- | --- |
| Claude Academy (Anthropic) | Claude 101 | 7 de 9 · bloco Make Claude part of your work (antes: 3 de 13, bloco Meet Claude) | ✅ Estudada e marcada na Academy, com o "Check your understanding" feito (nada para revisar) | [Getting better results](https://academy.claude.com/courses/claude-101/getting-better-results) |

**A aula foi reescrita em dezembro de 2026.** O que está abaixo é a versão que estudei. A versão nova (os 4 Ds como hábitos para conduzir o Claude, com os casos de Abeba, Lucia, Kenji e Farid) está em [versões novas das aulas](versoes-novas-dezembro-2026.md).

## Introdução

A aula ensinava o que fazer quando a resposta não sai como você queria, apresentava os 4 Ds do Framework de AI Fluency e mostrava como testar se o Claude é bom numa tarefa sua.

**Ideia central:** a primeira resposta quase nunca é perfeita, e tudo bem: ela é o começo da conversa.

## Conceito 1 · Os 5 problemas mais comuns e como resolver

| Problema | Por que acontece | O que fazer | Exemplo da aula, em português |
| --- | --- | --- | --- |
| Resposta genérica demais | O pedido não trouxe contexto suficiente da sua situação | Dar detalhes do público, do seu papel e dos limites | Em vez de "escreva um e-mail sobre o atraso", dizer para qual cliente, quanto tempo de atraso, que é o segundo atraso e que o tom é profissional, pedindo desculpas |
| Longa (ou curta) demais | O Claude está adivinhando o tamanho certo | Dizer o tamanho | "Resumo em dois parágrafos" · "Menos de 100 palavras" |
| Não seguiu o formato | Entendeu o quê, mas não o como | Mostrar, não só dizer: dar um exemplo do formato | "Use tópicos com título em negrito em cada seção" |
| Informação com cara de certa, mas errada | O Claude às vezes gera algo plausível e incorreto, principalmente em fatos específicos ou temas de nicho | Conferir os fatos importantes por fora, pedir fontes ou o nível de certeza, usar busca na web | — |
| Tom errado | O padrão do Claude é útil e profissional | Descrever o tom em palavras simples ou dar um exemplo de texto | "Mais conversado" · "Formal e com autoridade" |

```mermaid
flowchart LR
    G["Genérica demais"] --> CEN["Completar o cenário"]
    T["Longa ou curta demais"] --> REG["Completar as regras"]
    F["Não seguiu o formato"] --> REG
    TOM["Tom errado"] --> REG
    E["Parece certa, mas está errada"] --> CONF["Conferir por fora:<br/>fontes, nível de certeza, busca na web"]
```

*Descrição do diagrama: quatro problemas se resolvem completando o pedido; só a informação errada pede conferir por fora.*

## Conceito 2 · A mentalidade de iterar

| Hábito de quem usa bem o Claude | O que significa | Meu exemplo |
| --- | --- | --- |
| Tratar a primeira resposta como rascunho (*first draft*) | Revisar o que funcionou e o que não, e então ajustar | Revisar o primeiro material da aula 1 e pedir um conceito por vez |
| Dar retorno específico (*specific feedback*) | "Deixe mais curto" serve, mas "corte os dois primeiros parágrafos e deixe a conclusão mais voltada para a ação" é melhor | "Ajusta pra ter fluxograma, diagrama" |
| Saber quando recomeçar (*start fresh*) | Se a conversa saiu dos trilhos, às vezes é mais rápido abrir uma conversa nova com um pedido mais claro | — |

```mermaid
flowchart TD
    R["Primeira resposta = rascunho"] --> V["Revisar: o que funciona e o que não"]
    V --> D{Saiu dos trilhos?}
    D -- não --> F["Dar retorno específico"]
    F -- nova resposta --> V
    D -- sim --> N["Recomeçar: conversa nova<br/>com um pedido mais claro"]
```

*Descrição do diagrama: a primeira resposta é um rascunho; revise e dê retorno específico, ou recomece se a conversa saiu dos trilhos.*

## Conceito 3 · Os 4 Ds do Framework de AI Fluency

AI Fluency é a capacidade de colaborar bem com ferramentas de IA, com julgamento. O Framework 4D foi criado pelos professores Rick Dakan (Ringling College of Art and Design) e Joseph Feller (University College Cork).

| D (nome no curso) | Português | O que inclui, segundo a aula | Meu exemplo |
| --- | --- | --- | --- |
| Delegation | Delegação | Entender seus objetivos e o que a IA consegue fazer, e escolher como dividir o trabalho | O Claude lê a aula e monta o material; o quiz fica comigo |
| Description | Descrição | Definir com clareza o resultado, guiar o processo e dizer como a IA deve se comportar | O pedido em 3 partes |
| Discernment | Discernimento | Avaliar qualidade, precisão e adequação do que a IA entrega | Conferir as fontes sobre leitura e IA, uma por uma |
| Diligence | Diligência | Fazer escolhas conscientes, ser transparente e assumir a responsabilidade | Dizer no currículo que o SQL foi feito com apoio de IA |

```mermaid
flowchart LR
    D1["Delegation<br/>o que vai para a IA"] --> D2["Description<br/>pedir com clareza"]
    D2 --> D3["Discernment<br/>avaliar o que veio"]
    D3 --> D4["Diligence<br/>responsabilidade e transparência"]
```

*Descrição do diagrama: os 4 Ds em sequência.*

## Conceito 4 · Testar o Claude numa tarefa sua (evals)

*Evals* (avaliações) são testes simples, feitos com tarefas que você já sabe fazer, para comparar o resultado da IA com o seu. É o *Discernment* na prática.

```mermaid
flowchart TD
    A["Escolher uma tarefa que eu já sei fazer"] --> B["Pedir para o Claude fazer"]
    B --> C["Comparar com o meu resultado"]
    C --> D{Ficou bom?}
    D -- falta algo --> E["Ajustar o pedido (Description)"]
    E --> B
    D -- sim --> F["Anotar o jeito testado:<br/>o que incluir e o que eu confiro"]
```

*Descrição do diagrama: escolher uma tarefa conhecida, pedir, comparar, ajustar e anotar o jeito testado.*

**Um eval que eu poderia fazer:** pegar 3 análises de aderência de vagas que já conheço bem, pedir para a IA refazer e comparar.

**O exemplo do Rio (vídeo da versão anterior):** um diretor de programa social testou a IA com dados de um trimestre cuja análise já conhecia; ajustou o pedido, achou um limite (datas de inscrição ausentes) e saiu com um jeito testado de usar a IA. Testar muda o que você decide delegar, e você continua responsável pelo resultado.

## Check your understanding

Fiz em 14/12/2026: os comentários de lembrar, entender e aplicar foram positivos, e o resultado foi "nada para revisar". As respostas não ficam aqui, porque este repositório é público.

## Termos desta aula

Os termos estão no [glossário](../../glossario-glossary.md).
