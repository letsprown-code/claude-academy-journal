# Aula 6 · Creating with artifacts (Criando com artefatos)

| Plataforma | Curso | Aula | Situação | Fonte |
| --- | --- | --- | --- | --- |
| Claude Academy (Anthropic) | Claude 101 | 6 de 13 · bloco Organizing your work and knowledge | 🟡 Material pronto; faltam o exercício prático e a marcação na Academy | [Creating with artifacts](https://academy.claude.com/courses/claude-101/creating-with-artifacts) |

## Introdução

A aula mostra como uma ideia conversada com o Claude vira trabalho de verdade na mesma conversa. Tem um vídeo de 5 minutos com o caso da Janelle, texto, tabelas, uma simulação interativa e um exercício prático.

**Ideia central:** o que você põe na frente de outras pessoas pode ser construído com o Claude, a partir do seu material, e continua vivo para editar e compartilhar.

## Conceito 1 · O que é um artefato

O raciocínio é seu, mas o que as pessoas veem é o documento, a apresentação ou o design. Um **artefato** é esse trabalho, feito a partir do seu material. Ele abre ao lado da conversa, e dá para editar, compartilhar e voltar a ele quando o trabalho muda.

```mermaid
flowchart LR
    A[A conversa] --> X["Artefato<br/>abre ao lado da conversa"]
    B[Os seus arquivos] --> X
    C[Os apps conectados] --> X
    X --> E[Editar]
    X --> V[Voltar quando mudar]
    X --> S[Compartilhar]
```

*Descrição do diagrama: a conversa, os seus arquivos e os apps conectados alimentam o artefato, que depois pode ser editado, retomado e compartilhado.*

| O que o artefato traz, segundo a aula | Meu exemplo |
| --- | --- |
| Uma primeira versão a partir do seu contexto, sem página em branco | O documento "Claude 101 · Estudos" nasceu das aulas lidas pelo Claude |
| Edições sem recomeçar, de um detalhe à estrutura inteira | Pedir diagramas em todas as aulas |
| Trabalho para voltar quando surge informação nova | Uma aba nova a cada aula |

## Conceito 2 · O caso da Janelle (vídeo da aula)

Janelle é consultora e precisa de uma apresentação para lançar, numa seguradora, um processo testado num piloto de 6 semanas. O material está no drive do time, e o Claude acessa pelo conector.

```mermaid
flowchart LR
    A["Quarta<br/>pede 6 slides em 3 partes"] --> B["Quarta<br/>Claude pergunta e constrói"]
    B --> C["Antes de enviar<br/>ajusta e confere tudo"]
    C --> D["Sexta<br/>atraso: muda as 4 datas"]
    D --> E["Terça<br/>apresenta confiante"]
```

*Descrição do diagrama: a semana da Janelle, do pedido da apresentação à reunião de terça.*

| Momento | O que ensina |
| --- | --- |
| Pedido com 3 partes e a pergunta do Claude ("o que o time mais precisa sair sabendo?") | Você define a direção, e o Claude pergunta antes de construir |
| 6 slides viram 9, pedido na conversa | Mudança de estrutura: peça na conversa |
| Comentário num slide de citações | Mudança num lugar só: comentário |
| Título corrigido por ela mesma | Detalhe: edite você |
| Conferência de citações e números antes de enviar | *Discernment* e *Diligence* (aula 3) |
| Datas atualizadas no mesmo arquivo que o time já tinha | Uma versão só, sempre atual |

## Conceito 3 · O que dá para criar

| Tipo (nome no curso) | Exemplo de pedido da aula, em português | O que você recebe |
| --- | --- | --- |
| Docs | "Escreva o que decidimos como um documento." | Um rascunho a partir do seu trabalho |
| Slides | "Transforme esse documento em cinco slides." | Uma apresentação para ajustar |
| Design | "Faça um mockup da página de reservas." | Um design clicável |
| Data | "Monte um painel dos pedidos em aberto." | Gráficos que se atualizam |
| Sheets | "Transforme as despesas num orçamento." | Uma planilha para atualizar |
| Whiteboards | "Organize as ideias por temas num quadro." | Um quadro para brainstorm |

Todos os artefatos ficam guardados num lugar só, formando uma biblioteca de trabalho.

## Conceito 4 · Como editar: pelo tamanho da mudança

```mermaid
flowchart LR
    G[Mudança grande] --> C1["Pedir na conversa"]
    L[Num lugar só] --> C2["Deixar um comentário"]
    D[Detalhe pequeno] --> C3["Editar você mesma"]
```

*Descrição do diagrama: mudança grande se pede na conversa; mudança num lugar só vira comentário; detalhe pequeno você mesma edita.*

**Dica da aula:** com várias mudanças, comece pela maior, porque uma frase polida cedo pode mudar de lugar ou sumir quando a estrutura muda.

## Conceito 5 · Compartilhar e exportar

O artefato fica privado até você compartilhar. Quem recebe abre a mesma página, sempre atual, e vê o artefato e os comentários, mas não a sua conversa com o Claude.

```mermaid
flowchart LR
    A["Artefato<br/>privado até compartilhar"] -- compartilhar --> S["Mesma página, sempre atual"]
    A -- exportar --> E["Cópia em Word, Google Docs ou PowerPoint<br/>que não se atualiza"]
```

*Descrição do diagrama: compartilhar mantém uma versão viva; exportar gera uma cópia que não acompanha as mudanças.*

| Acesso | Pro, Max ou Ultra | Team ou Enterprise |
| --- | --- | --- |
| Ver | Qualquer pessoa com o link | Pessoas da organização com quem você compartilhar |
| Comentar ou editar | Pessoas convidadas por e-mail (beta) | Pessoas da organização com acesso de comentar ou editar |
| Adicionar ou mudar dados | Não disponível | Acesso de *Contributor*, em artefatos que guardam dados |
| Pedir mudanças ao Claude | Quem tem acesso de editar, em documentos e planilhas | Pessoas da organização com acesso de editar |

**Plano gratuito:** compartilha documentos, slides e planilhas por link depois que a conta tem 30 dias.

## Exercício prático (a fazer)

Transformar um documento recente numa apresentação e depois editá-la com o Claude e sozinha: a história, a ordem dos slides, animações ou cores.

## Termos desta aula

Os termos estão no [glossário](../../glossario-glossary.md).
