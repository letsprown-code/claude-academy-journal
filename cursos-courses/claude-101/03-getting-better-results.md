# Aula 3 · Getting better results (Como ter resultados melhores)

| Plataforma | Curso | Aula | Situação | Fonte |
| --- | --- | --- | --- | --- |
| Claude Academy (Anthropic) | Claude 101 | 3 de 13 · bloco Meet Claude | ✅ Estudada, com o "Check your understanding" feito (nada para revisar) | [Getting better results](https://academy.claude.com/courses/claude-101/getting-better-results) |

## Introdução

A aula ensina o que fazer quando a resposta não sai como você queria, apresenta os 4 Ds do Framework de AI Fluency e mostra como testar se o Claude é bom numa tarefa sua. Tem texto, uma tabela de problemas e soluções e um vídeo de exemplo (tirado do curso AI Fluency for nonprofits).

**Ideia central:** a primeira resposta quase nunca é perfeita, e tudo bem: ela é o começo da conversa.

## Conceito 1 · Os 5 problemas mais comuns e como resolver

Quando a resposta não sai como esperado, é normal: é a chance de ajustar o pedido.

| Problema | Por que acontece | O que fazer | Exemplo da aula, em português |
| --- | --- | --- | --- |
| Resposta genérica demais | O pedido não trouxe contexto suficiente da sua situação | Dar detalhes do público, do seu papel e dos limites | Em vez de "escreva um e-mail sobre o atraso", dizer para qual cliente, quanto tempo de atraso, que é o segundo atraso e que o tom é profissional, pedindo desculpas |
| Longa (ou curta) demais | O Claude está adivinhando o tamanho certo | Dizer o tamanho | "Resumo em dois parágrafos" · "Menos de 100 palavras" |
| Não seguiu o formato | Entendeu o quê, mas não o como | Mostrar, não só dizer: dar um exemplo do formato | "Use tópicos com título em negrito em cada seção" |
| Informação com cara de certa, mas errada | O Claude às vezes gera algo plausível e incorreto, principalmente em fatos específicos ou temas de nicho | Conferir os fatos importantes por fora, pedir fontes ou o nível de certeza, usar busca na web | — |
| Tom errado | O padrão do Claude é útil e profissional | Descrever o tom em palavras simples ou dar um exemplo de texto | "Mais conversado" · "Formal e com autoridade" |

**Ligação com a aula 2:** quase todas as soluções são completar o pedido em 3 partes. Resposta genérica é sinal de que faltou **cenário**; tamanho, formato e tom errados, de que faltaram **regras**. Só a informação errada pede conferir por fora.

```mermaid
flowchart LR
    G["Genérica demais"] --> CEN["Completar o cenário"]
    T["Longa ou curta demais"] --> REG["Completar as regras"]
    F["Não seguiu o formato"] --> REG
    TOM["Tom errado"] --> REG
    E["Parece certa, mas está errada"] --> CONF["Conferir por fora:<br/>fontes, nível de certeza, busca na web"]
```

*Descrição do diagrama: quatro problemas se resolvem completando o pedido (a resposta genérica pede mais cenário; tamanho, formato e tom pedem regras). Só a informação errada pede conferir por fora.*

## Conceito 2 · A mentalidade de iterar

O primeiro pedido raramente dá um resultado perfeito, e tudo bem. Ele é o começo de uma conversa, não um pedido de tiro único.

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

*Descrição do diagrama: a primeira resposta é um rascunho. Revise; se a conversa ainda está no rumo, dê um retorno específico e revise de novo. Se saiu dos trilhos, recomece com uma conversa nova.*

## Conceito 3 · Os 4 Ds do Framework de AI Fluency

AI Fluency (fluência em IA) é a capacidade de colaborar bem com ferramentas de IA: não só saber onde clicar, mas ter julgamento para usar bem a IA em situações diferentes. O Framework 4D foi criado pelos professores Rick Dakan (Ringling College of Art and Design) e Joseph Feller (University College Cork).

| D (nome no curso) | Português | O que inclui, segundo a aula | Meu exemplo |
| --- | --- | --- | --- |
| Delegation | Delegação | Entender seus objetivos e o que a IA consegue fazer, e escolher como dividir o trabalho | O Claude lê a aula e monta o material; o quiz fica comigo |
| Description | Descrição | Definir com clareza o resultado, guiar o processo e dizer como a IA deve se comportar | O pedido em 3 partes da aula 2 |
| Discernment | Discernimento | Avaliar qualidade, precisão e adequação do que a IA entrega, e o que pode melhorar | Conferir as fontes sobre leitura e IA, uma por uma |
| Diligence | Diligência | Fazer escolhas conscientes, ser transparente e assumir a responsabilidade pelo trabalho feito com IA | Dizer no currículo que o SQL foi feito com apoio de IA |

```mermaid
flowchart LR
    D1["Delegation<br/>o que vai para a IA"] --> D2["Description<br/>pedir com clareza"]
    D2 --> D3["Discernment<br/>avaliar o que veio"]
    D3 --> D4["Diligence<br/>responsabilidade e transparência"]
```

*Descrição do diagrama: os 4 Ds em sequência. Delegação decide o que vai para a IA; descrição é pedir com clareza; discernimento é avaliar o resultado; diligência é assumir a responsabilidade e ser transparente.*

**Mais sobre os 4 Ds:** o curso 2 do plano, AI Fluency: Framework & Foundations, aprofunda o framework.

## Conceito 4 · Testar o Claude numa tarefa sua (evals)

Para saber se o Claude é bom numa tarefa sua, a aula propõe *evals* (avaliações): testes simples, feitos com tarefas que você já sabe fazer, para comparar o resultado da IA com o seu. É o *Discernment* na prática.

**Por que testar, segundo a aula:** para saber onde o Claude ajuda mais no seu trabalho, onde você precisa dar mais contexto ou exemplos, e para ganhar confiança nas tarefas que se repetem.

**Perguntas para comparar:** o Claude pegou a informação principal? O tom e o estilo estão certos? O que falta ou pode melhorar?

```mermaid
flowchart TD
    A["Escolher uma tarefa que eu já sei fazer"] --> B["Pedir para o Claude fazer"]
    B --> C["Comparar com o meu resultado"]
    C --> D{Ficou bom?}
    D -- falta algo --> E["Ajustar o pedido (Description)"]
    E --> B
    D -- sim --> F["Anotar o jeito testado:<br/>o que incluir e o que eu confiro"]
```

*Descrição do diagrama: escolha uma tarefa que você já domina, peça ao Claude, compare com o seu resultado. Se faltou algo, ajuste o pedido e repita. Quando ficar bom, anote o jeito testado e o que você mesmo precisa conferir.*

**Um eval que eu poderia fazer:** pegar 3 análises de aderência de vagas que já conheço bem, pedir para a IA refazer e comparar.

### O exemplo do Rio (vídeo da aula)

Rio dirige um programa social e, todo trimestre, analisa presença e emprego dos participantes, o que leva horas. Para testar a IA, ele usou os dados do trimestre passado, cuja análise já conhecia.

| Etapa | O que aconteceu |
| --- | --- |
| Primeira tentativa | A IA achou a relação certa entre presença e emprego, mas deixou passar um ponto importante sobre um tipo de programa |
| Ajuste (Description) | Rio pediu atenção ao tipo de programa, e a IA corrigiu. Ele anotou: nos próximos trimestres, pedir isso sempre |
| Limite encontrado | Sem as datas de inscrição nos dados, a IA tentaria adivinhá-las, e Rio não quer isso |
| Resultado | Um jeito testado de usar a IA, com notas do que incluir e do que ele mesmo precisa conferir |

**O laço delegação–diligência:** testar muda o que você decide delegar. E, mesmo depois de validar, você continua responsável por conferir os números e por ser transparente sobre o papel da IA.

**Se você não domina dados:** a aula sugere pedir à IA que explique cada passo, como faria com um analista de dados do time, até entender o resultado.

## Check your understanding

No fim da aula, o Claude faz 4 perguntas para responder com as próprias palavras e devolve um comentário escrito, sem nota. Fiz em 14/12/2026: os comentários de lembrar, entender e aplicar foram positivos, e o resultado foi "nada para revisar". As respostas não ficam aqui, porque este repositório é público.

## Termos desta aula

Os termos estão no [glossário](../../glossario-glossary.md).
