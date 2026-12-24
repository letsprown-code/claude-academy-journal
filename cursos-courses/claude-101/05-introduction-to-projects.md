# Reach your goals with projects (antes: Introduction to projects)

| Plataforma | Curso | Aula | Situação | Fonte |
| --- | --- | --- | --- | --- |
| Claude Academy (Anthropic) | Claude 101 | 5 de 9 · bloco Extend Claude's capabilities (antes: 5 de 13) | ✅ Marcada na Academy · falta a reflexão | [Reach your goals with projects](https://academy.claude.com/courses/claude-101/introduction-to-projects) |

**A aula foi reescrita em dezembro de 2026.** O que está abaixo é a versão que estudei em 15/12/2026. A versão nova (caso da Misha, memória do projeto e coordenador de projeto) está em [versões novas das aulas](versoes-novas-dezembro-2026.md).

## Introdução (versão anterior)

Primeira aula do bloco sobre organizar o trabalho e o conhecimento. Mostra o que é um projeto, quando vale criar um, como montar e como trabalhar em equipe.

**Ideia central:** um projeto é um espaço próprio onde instruções e arquivos valem para todas as conversas, sem repetir nada.

**Aviso que a página trazia sobre o vídeo:** o menu de "estilo" (*Use style*) foi descontinuado; as **skills** fazem esse papel. E você **fixa** (*pin*) um projeto, em vez de marcar com estrela.

## Conceito 1 · O que é um projeto

Um espaço de trabalho separado, com histórico de conversas, base de conhecimento, instruções e memória próprios.

| Parte do projeto (nome no curso) | O que é, segundo a aula | Meu exemplo |
| --- | --- | --- |
| Instruções (*project instructions*) | Como o Claude deve se comportar em todas as conversas do projeto | O projeto "Certificado Claude" pede fluxogramas e diagramas sempre que possível |
| Base de conhecimento (*project knowledge*) | Arquivos que o Claude consulta junto com cada pedido, em todas as conversas | A base do "Certificado Claude" ainda está vazia |
| Conversas (*chats*) | Cada conversa no projeto já usa as instruções e os arquivos | Esta trilha de estudos |

**Atenção, segundo a aula:** o que se conversa num chat não passa para os outros chats do projeto, a não ser que vire arquivo da base. E um arquivo enviado dentro de uma conversa fica só nela.

```mermaid
flowchart LR
    subgraph P["Projeto"]
        I[Instruções]
        B[Base de conhecimento]
        M[Memória do projeto]
    end
    P --> C1[Conversa 1]
    P --> C2[Conversa 2]
    P --> C3[Conversa 3]
```

*Descrição do diagrama: instruções, base de conhecimento e memória ficam dentro do projeto e valem para todas as conversas dele.*

## Conceito 2 · Quando vale criar um projeto

| Sinal (segundo a aula) | Exemplos da aula |
| --- | --- |
| Materiais de referência que você usa de novo | Notas de reunião, pesquisas, relatórios, dados históricos |
| Regras fixas de resposta | Sempre linguagem formal, sempre citar fontes, sempre seguir o modelo |
| Trabalho em equipe | Várias pessoas a partir da mesma base |

## Conceito 3 · Criar um projeto em 3 passos

```mermaid
flowchart LR
    A["1 · Configurar<br/>nome, descrição, visibilidade"] --> B["2 · Instruções<br/>contexto, processo, tom, requisitos"]
    B --> C["3 · Arquivos<br/>PDF, DOCX, CSV, TXT, HTML, Drive"]
    C --> D["Conversar<br/>tudo já vale em cada conversa"]
```

*Descrição do diagrama: configurar, escrever as instruções e enviar os arquivos; depois disso, tudo vale em cada conversa do projeto.*

**Instruções podem automatizar rotinas**, por exemplo: "Quando eu enviar a transcrição de uma reunião, crie um resumo usando este modelo." **Dica:** nomes de arquivo que descrevem o conteúdo.

## Conceito 4 · Quando a base fica grande (RAG)

Perto do limite da janela de contexto, o Claude passa a **buscar** só os trechos relevantes para a pergunta (*Retrieval Augmented Generation*, RAG). A capacidade do projeto fica até 10 vezes maior.

```mermaid
flowchart LR
    A[Poucos arquivos] -- carrega tudo --> J1[Janela de contexto]
    B[Muitos arquivos, perto do limite] -- busca só o que a pergunta pede --> J2["Janela de contexto<br/>só os trechos relevantes"]
```

*Descrição do diagrama: com poucos arquivos, tudo entra na janela de contexto. Com muitos, o Claude busca só os trechos que a pergunta pede.*

## Conceito 5 · Trabalhar em equipe

| Nível (nome no curso) | O que a pessoa pode fazer |
| --- | --- |
| Can view (pode ver) | Ver o conteúdo, usar os arquivos e conversar, sem mudar nada |
| Can edit (pode editar) | Mudar instruções, atualizar arquivos, gerenciar membros e contribuir |
| Owner (dono) | Tudo, inclusive decidir quem vê |

## Conceito 6 · Boas práticas

```mermaid
flowchart LR
    A[Comece focado] --> B[Instruções claras] --> C[Nomes que descrevem] --> D[Cite o arquivo pelo nome] --> E[Base sempre atualizada]
    E -- e vá ampliando --> A
```

*Descrição do diagrama: cinco hábitos em sequência, que se repetem enquanto o projeto cresce.*

## Reflexão da aula (a responder)

1. Que trabalho contínuo ganharia com um projeto próprio?
2. Que documentos eu reenvio ou explico de novo com frequência?
3. Em equipe, que projetos ganhariam com conhecimento e instruções compartilhados?

## Termos desta aula

Os termos estão no [glossário](../../glossario-glossary.md).
