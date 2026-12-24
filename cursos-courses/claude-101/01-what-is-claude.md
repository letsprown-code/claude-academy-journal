# Aula 1 · What is Claude? (O que é o Claude?)

| Plataforma | Curso | Aula | Situação | Fonte |
| --- | --- | --- | --- | --- |
| Claude Academy (Anthropic) | Claude 101 | 1 de 9 · bloco Collaborate with Claude effectively (antes: 1 de 13, bloco Meet Claude) | ✅ Estudada e marcada na Academy | [What is Claude?](https://academy.claude.com/courses/claude-101/what-is-claude) |

**A aula foi reescrita em dezembro de 2026.** O que está abaixo é a versão que estudei, com o exercício interativo feito (6 de 6). A versão nova (o Claude como colaborador: de onde parte, como pensa, o que produz) está em [versões novas das aulas](versoes-novas-dezembro-2026.md).

## Introdução

A aula mostra que o Claude é mais do que um chatbot de perguntas e respostas: é um parceiro de pensamento, treinado com princípios, que aceita direção e consegue ler muito material de uma vez.

Cada conceito abaixo tem a explicação em português, um exemplo do dia a dia e os termos em inglês que aparecem no quiz. O que não vem da aula fica marcado como **Complemento**, com a fonte.

## Conceito 1 · Caixa de busca × parceiro de pensamento

Muita gente começa usando o Claude como se fosse o Google e aproveita pouco. O valor aparece quando você traz o problema inteiro e pensa junto com ele.

| | Caixa de busca (*search box*) | Parceiro de pensamento (*thinking partner*) |
| --- | --- | --- |
| Tipo de pergunta | Tem uma resposta pronta | Não tem resposta pronta |
| Exemplo | "Quanto está o dólar hoje?" | "Essa vaga tem aderência com o meu currículo?" |
| O que acontece | Você recebe a resposta | Vocês analisam, discordam e chegam juntos a uma conclusão |

**Na prática:** no começo eu usava o Claude como uma busca do Google; hoje uso como parceiro de pensamento, por exemplo para comparar o currículo com uma vaga.

**Na página da aula (versão anterior):** um exercício interativo com 6 pedidos reais, em que você decide qual precisa de caixa de busca e qual precisa de parceiro de pensamento. Fiz em 14/12/2026 e classifiquei os 6 do jeito que a aula esperava. A lição que fica: o tema não decide nada; o que separa os dois lados é se a tarefa precisa do seu contexto e de ida e volta.

## Conceitos 2 e 3 · Constitutional AI e steerable

Os dois trabalham juntos: um é o caráter que o Claude traz do treinamento, o outro é o jeito de trabalhar que você combina com ele.

| | Constitutional AI (IA Constitucional) | Steerable (direcionável) |
| --- | --- | --- |
| O que é | Treinamento com um conjunto de princípios, como uma "constituição" | O Claude aceita direção sobre tom, personalidade e comportamento |
| Quem define | A Anthropic | Você |
| Quando | No treinamento, antes de você usar | Na hora de usar |
| Efeito segundo a aula | Evita respostas ofensivas ou discriminatórias e não ajuda em nada ilegal ou antiético | Você chega ao resultado que quer com menos esforço |
| Exemplo na prática | O Claude alertar que inventar resultados no portfólio era um risco | Minhas preferências: "não invente, não modifique nada sem aprovação, sugira só com fonte oficial" |

**Para memorizar:** Constitutional AI = caráter; steerable = jeito de trabalhar.

## Conceito 4 · Janela de contexto (context window)

A janela de contexto é tudo o que o Claude consegue ter aberto ao mesmo tempo numa conversa. Segundo a aula, ela tem mais de 200 mil tokens, cerca de 500 páginas, e chega a 1 milhão de tokens nos planos pagos com alguns modelos.

```mermaid
flowchart LR
    subgraph A["Armário (fontes)"]
        G[GitHub]
        D[Google Drive]
        P[Pastas conectadas]
    end
    subgraph M["Mesa (janela de contexto)"]
        S[Suas mensagens]
        R[Minhas respostas]
        L[Arquivos que eu li]
    end
    A -- "Eu pego" --> M
    M -- "Você salva" --> A
    A --- N["Não se perde: fica guardado no armário"]
    M --- T["Tamanho da mesa: 200 mil tokens, cerca de 500 páginas"]
```

*Descrição do diagrama: o armário guarda as fontes (GitHub, Google Drive, pastas conectadas) e nada se perde lá. O Claude pega o que precisa e coloca na mesa, a janela de contexto, junto com as mensagens e respostas da conversa. A mesa tem tamanho limitado. O que importa você salva de volta no armário.*

Conectar o GitHub, o Drive ou uma pasta dá acesso ao armário; o Claude só trabalha com o que pegou e colocou na mesa. Token é o pedaço de texto que mede o tamanho da mesa: mais tokens, mais texto cabe.

**Para memorizar:** o armário guarda, a mesa trabalha.

## Conceito 5 · Onde o Claude existe

O Claude é a mesma inteligência em vários lugares; muda só a "porta" por onde você entra, cada uma feita para um tipo de tarefa. O foco do curso Claude 101 é o claude.ai e os apps.

| Onde (nome no curso) | Para que serve, segundo a aula |
| --- | --- |
| Claude.ai e os apps (web, desktop, celular) | Conversar, escrever, pesquisar, analisar e criar arquivos |
| Claude Code | Feito para quem programa, mas mexe em qualquer arquivo do computador: edita arquivos, roda comandos e salva versões |
| Claude Tag | Leva o Claude para dentro do Slack: você marca o Claude nas conversas da equipe |
| Claude Design | Transforma ideias em telas e protótipos interativos |
| Claude for Microsoft 365 | Coloca o Claude como barra lateral no Excel, PowerPoint, Word e Outlook |

**Para memorizar:** um só Claude, várias portas. Você escolhe a porta pelo lugar onde a tarefa está.

## Complemento (fonte externa) · Limite de uso × limite de tamanho

Não é conteúdo da aula 1: vem da [central de ajuda do Claude](https://support.claude.com/en/articles/11647753). Quando a mesa enche, o Claude resume as mensagens antigas e a conversa continua; só uma mensagem grande demais pede um chat novo.

```mermaid
flowchart TD
    E[Você envia uma mensagem] --> U{O limite de uso acabou?}
    U -- sim --> W["Esperar a renovação (a cada 5 horas ou semanal)"]
    U -- não --> G{A mensagem é grande demais?}
    G -- sim --> V["Aviso de limite de tamanho: anexe menos ou abra um chat novo"]
    G -- não --> C{A mesa está quase cheia?}
    C -- sim --> K["Claude compacta e continua (resume o histórico antigo)"]
    C -- não --> OK[Claude responde normalmente]
```

*Descrição do diagrama: primeiro se verifica o limite de uso (se acabou, é preciso esperar). Depois, o tamanho da mensagem (se for grande demais, aparece o aviso para anexar menos ou abrir um chat novo). Por fim, se a mesa está quase cheia, o Claude resume o histórico antigo e continua; se não, responde normalmente.*

O limite de uso mede quanto você usa o Claude num período e se renova a cada 5 horas e a cada semana. Quando ele acaba, abrir um chat novo não resolve; é preciso esperar.

## Termos desta aula

Os termos estão no [glossário](../../glossario-glossary.md).
