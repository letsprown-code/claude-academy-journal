# Aula 5 · Introduction to projects (Introdução aos projetos)

| Plataforma | Curso | Aula | Situação | Fonte |
| --- | --- | --- | --- | --- |
| Claude Academy (Anthropic) | Claude 101 | 5 de 13 · bloco Organizing your work and knowledge | 🟡 Material pronto; faltam a reflexão e a marcação na Academy | [Introduction to projects](https://academy.claude.com/courses/claude-101/introduction-to-projects) |

## Introdução

Primeira aula do bloco sobre organizar o trabalho e o conhecimento. Mostra o que é um projeto, quando vale criar um, como montar e como trabalhar em equipe. Tem vídeo com transcrição, texto, passo a passo, exemplos e perguntas de reflexão.

**Ideia central:** um projeto é um espaço próprio onde instruções e arquivos valem para todas as conversas, sem repetir nada.

**Aviso da página sobre o vídeo:** o menu de "estilo" (*Use style*) que o vídeo mostra foi descontinuado; hoje as **skills** (aula 7) fazem esse papel. E hoje você **fixa** (*pin*) um projeto, em vez de marcar com estrela. Onde o vídeo e o texto diferem, vale o texto.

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

Para trabalho que continua, e não para uma pergunta solta. Basta um destes sinais:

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

| Passo | O que fazer, segundo a aula |
| --- | --- |
| 1 · Configurar | **Projects** > **+ New Project**. Nome que descreve o trabalho e descrição curta (o Claude não lê a descrição; ela é para você e o time). Visibilidade: privado ou compartilhado (Claude for Work) |
| 2 · Instruções | **Add** ou **+** ao lado de *Instructions*. Contexto, processo, tom e requisitos. **Save instructions**. Somam com as suas preferências pessoais |
| 3 · Base de conhecimento | Em *Context* ou *Files*, **Add** ou **+**. PDF, DOCX, CSV, TXT, HTML e outros. Google Drive depois de conectar, e só em projetos privados |

**Instruções podem automatizar rotinas**, por exemplo: "Quando eu enviar a transcrição de uma reunião, crie um resumo usando este modelo."

**Dica da aula:** nomes de arquivo que descrevem o conteúdo, porque o Claude usa o nome para achar a informação.

## Conceito 4 · Quando a base fica grande (RAG)

Perto do limite da janela de contexto, o Claude para de carregar tudo e passa a **buscar** só os trechos relevantes para a pergunta (*Retrieval Augmented Generation*, RAG). A capacidade do projeto fica até 10 vezes maior, e para você nada muda.

```mermaid
flowchart LR
    A[Poucos arquivos] -- carrega tudo --> J1[Janela de contexto]
    B[Muitos arquivos, perto do limite] -- busca só o que a pergunta pede --> J2["Janela de contexto<br/>só os trechos relevantes"]
```

*Descrição do diagrama: com poucos arquivos, tudo entra na janela de contexto. Com muitos, o Claude busca só os trechos que a pergunta pede.*

**Ligação com a aula 1:** a mesa fica pequena para o armário inteiro, então o Claude abre só as gavetas que a pergunta pede.

## Conceito 5 · Trabalhar em equipe

Nos planos Claude for Work (Team e Enterprise), o projeto pode ser compartilhado.

| Nível (nome no curso) | O que a pessoa pode fazer |
| --- | --- |
| Can view (pode ver) | Ver o conteúdo, usar os arquivos e conversar, sem mudar nada |
| Can edit (pode editar) | Mudar instruções, atualizar arquivos, gerenciar membros e contribuir |
| Owner (dono) | Tudo, inclusive decidir quem vê: pessoas específicas ou a organização inteira |

**Como compartilhar:** **Share** ao lado do nome do projeto; nome ou e-mail, ou "Everyone at [sua organização]". Quem recebe é avisado por e-mail e acha o projeto em **Shared with you**.

## Conceito 6 · Boas práticas

```mermaid
flowchart LR
    A[Comece focado] --> B[Instruções claras] --> C[Nomes que descrevem] --> D[Cite o arquivo pelo nome] --> E[Base sempre atualizada]
    E -- e vá ampliando --> A
```

*Descrição do diagrama: cinco hábitos em sequência, que se repetem enquanto o projeto cresce.*

**Exemplos de projeto citados na aula:** lançamento de produto, apoio a pesquisas, central de um cliente, organização de evento, gerador de descrições de vaga, criação de curso, finanças pessoais e reforma da casa.

## Reflexão da aula (a responder)

1. Que trabalho contínuo ganharia com um projeto próprio?
2. Que documentos eu reenvio ou explico de novo com frequência?
3. Em equipe, que projetos ganhariam com conhecimento e instruções compartilhados?

## Termos desta aula

Os termos estão no [glossário](../../glossario-glossary.md).
