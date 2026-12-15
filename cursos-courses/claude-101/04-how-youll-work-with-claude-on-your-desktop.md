# Aula 4 · How you'll work with Claude on your desktop (Como você vai trabalhar com o Claude no desktop)

| Plataforma | Curso | Aula | Situação | Fonte |
| --- | --- | --- | --- | --- |
| Claude Academy (Anthropic) | Claude 101 | 4 de 13 · bloco Meet Claude | ✅ Estudada, com a reflexão feita | [How you'll work with Claude on your desktop](https://academy.claude.com/courses/claude-101/claude-desktop-app-chat-cowork-code) |

## Introdução

A aula mostra que o trabalho com o Claude no app de desktop tem 3 formatos e ensina a reconhecer qual formato uma tarefa pede antes de começar. Texto de cerca de 10 minutos, com uma tabela-resumo e perguntas de reflexão.

**Ideia central:** antes de escolher a aba, perceba o tipo de trabalho que você tem na frente; a aba vem depois.

## Conceito 1 · Os 3 jeitos de trabalhar

| Formato (nome no curso) | Como funciona | Para quem |
| --- | --- | --- |
| Turno a turno (*working with Claude, turn by turn*) | Você pergunta, o Claude responde, você direciona, ele revisa. O pensamento acontece na troca | A maioria das pessoas, no dia a dia |
| Entregar o trabalho (*handing work off*) | Você descreve o resultado; o Claude planeja, executa e volta com o resultado. Você revisa o plano e a entrega | A maioria das pessoas, no dia a dia |
| Construir software (*building software with Claude Code*) | O Claude trabalha direto no código: lê, escreve, testa e roda comandos | Quem programa |

**Onde fica cada um no app hoje (aviso da aula):** se a caixa de mensagem mostra as opções **Chat** e **Cowork**, o turno a turno fica no Chat e o trabalho entregue roda no Cowork. Se não mostra (planos Pro, Max e Ultra), é a **nova experiência do Claude**: os dois tipos de trabalho acontecem em qualquer conversa, e você entrega uma tarefa só descrevendo o que quer. Nesse caso, Chat e Cowork são dois **tipos de trabalho**, não dois lugares. Em Team e Enterprise, quem decide é a empresa.

**Limites citados pela aula:** entregar trabalho exige plano pago; pastas do computador, o navegador do app e o uso do computador precisam do app de desktop aberto; programar fica na aba **Code**.

## Conceito 2 · Turno a turno: o Claude como parceiro de pensamento

O valor está na própria troca. É o *thinking partner* da aula 1.

| Use quando… | O que significa |
| --- | --- |
| A resposta muda a sua próxima pergunta | Você não conseguiria escrever o pedido inteiro antes, porque ainda não sabia |
| Você quer ficar junto | Rascunhar, editar, pensar em voz alta: o que importa é o seu julgamento em cada rodada |
| É rápido | Uma pergunta, uma reescrita, um "o que isso quer dizer?" |

**Recursos do app de desktop:** entrada rápida (duas vezes a tecla Option, no Mac), prints e compartilhar janela (Mac), ditado (Mac) e conectores do desktop.

```mermaid
flowchart LR
    P[Você pergunta] --> R[Claude responde]
    R --> D[Você direciona]
    D --> V[Claude revisa]
    V -- "nova rodada, até a resposta servir" --> P
```

*Descrição do diagrama: um ciclo de quatro passos (você pergunta, o Claude responde, você direciona, o Claude revisa) que se repete até a resposta servir.*

## Conceito 3 · Entregar o trabalho ao Claude

Em vez de fazer uma pergunta, você entrega a tarefa inteira. A aula diz que isso é **delegar**, não só conversar.

| Use quando… | O que significa |
| --- | --- |
| A tarefa tem vários passos em sequência | Buscar dados, comparar, rascunhar e formatar viram uma instrução só |
| O resultado são arquivos prontos, no lugar certo | Arquivos renomeados, planilha salva na pasta, PDF formatado. Um documento ou apresentação sozinho vira artefato em qualquer conversa (aula 6) |
| O trabalho passa por várias ferramentas | Notas num lugar, conversa no Slack, números numa planilha |
| Deve acontecer num horário ou enquanto você faz outra coisa | Um resumo toda sexta, um briefing toda segunda |

**Entregar não é largar a tarefa:** o Claude pode perguntar o escopo e o formato, mostra o plano, deixa você acompanhar e corrigir o rumo e, quando configurado para pedir antes de agir, espera a sua aprovação nas ações importantes, como enviar um e-mail ou compartilhar um arquivo.

```mermaid
flowchart LR
    A[Você descreve o resultado] --> B[Perguntas de escopo e formato]
    B --> C[O Claude mostra o plano]
    C --> E[O Claude executa os passos]
    E --> F{Ação importante?}
    F -- sim --> G[Espera a sua aprovação]
    G --> H[Entrega pronta]
    F -- não --> H
```

*Descrição do diagrama: você descreve o resultado; o Claude pergunta escopo e formato, mostra o plano e executa. Numa ação importante, ele espera a sua aprovação antes de entregar.*

**O que o Cowork oferece hoje, segundo a aula:**

| Recurso (nome no curso) | O que é |
| --- | --- |
| Acesso a pastas (*Local folder access*) | O Claude lê uma pasta sua e salva o resultado nela mesma; o Chat devolve arquivos para baixar |
| Tarefas agendadas (*Scheduled tasks*) | Tarefa que roda sozinha no horário definido, até com o computador dormindo; se usar arquivos do computador, o app precisa estar aberto |
| Subagentes (*Subagents*) | Num trabalho grande, ajudantes em paralelo e um resultado só |
| Projetos (*Projects*) | Espaço com arquivos, instruções e memória próprios para tarefas relacionadas |
| Uso do navegador (*Browser use*) | Com o Claude in Chrome, o Claude navega em sites e traz o que encontra |
| Uso do computador (*Computer use*) | Sem conector, o Claude opera o computador, pedindo permissão para cada app |
| Plugins | Pacotes prontos de skills, conectores e agentes para uma área |

## Conceito 4 · Construir software com o Claude Code

Na aba **Code**, o Claude lê o projeto, escreve e altera código e roda comandos, com o git guardando cada versão.

| Escolha | Opções, segundo a aula |
| --- | --- |
| Onde o trabalho acontece | **Local:** uma pasta do computador · **Nuvem:** um repositório do GitHub, e a sessão continua com o app fechado |
| Quanto o Claude faz sozinho | **Aprovar manualmente** · **Aceitar edições** · **Plano** (planeja antes de mudar) |

**Para quem não programa, a aula resume:** é uma aba separada, e este curso não precisa dela. O curso *Claude Code in Action* aprofunda o assunto.

## Conceito 5 · Escolher o formato certo

```mermaid
flowchart TD
    S[Que trabalho está na sua frente?] --> Q1{Vai escrever, testar ou rodar código?}
    Q1 -- sim --> C[Construir software · aba Code]
    Q1 -- não --> Q2{Tem vários passos, gera arquivos prontos,<br/>passa por várias ferramentas ou roda num horário?}
    Q2 -- sim --> E[Entregar o trabalho · Cowork ou a nova experiência]
    Q2 -- não --> T[Turno a turno · Chat]
```

*Descrição do diagrama: se a tarefa é de código, o formato é construir software. Se não, e ela tem vários passos, gera arquivos, passa por várias ferramentas ou roda num horário, o formato é entregar o trabalho. Nos outros casos, é turno a turno.*

## Minha reflexão

**Pedidos desta semana:** eu já trabalho com os dois formatos combinados. O brainstorm e o briefing são turno a turno (decidimos juntos o escopo); a execução é entregue ao Claude, que faz os passos e para para pedir o meu aval. Não mando tarefas aos pedaços: primeiro decidimos, depois eu entrego.

**Tarefa que eu mais gostaria de tirar das mãos:** produzir imagens de conteúdo para as redes sociais. É cansativo e toma tempo. Tem vários passos, passa por várias ferramentas e se repete, então é uma tarefa para entregar. O resultado que eu descreveria: posts prontos da Let's Code, no design system, para eu aprovar antes de publicar.

## Termos desta aula

Os termos estão no [glossário](../../glossario-glossary.md).
