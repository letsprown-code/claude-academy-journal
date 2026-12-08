# Aula 2 · Your first conversation with Claude (Sua primeira conversa com o Claude)

| Plataforma | Curso | Aula | Situação | Fonte |
| --- | --- | --- | --- | --- |
| Claude Academy (Anthropic) | Claude 101 | 2 de 13 · bloco Meet Claude | ✅ Estudada, com o exercício prático feito | [Your first conversation with Claude](https://academy.claude.com/courses/claude-101/your-first-conversation-with-claude) |

## Introdução

A aula ensina a escrever um bom pedido (prompt), dar contexto ao Claude, ajustar a resposta conversando e fazer o Claude lembrar de você. Ideia central: o Claude traz a inteligência; você traz o contexto e a experiência que dão sentido ao trabalho.

A página avisa que o vídeo é de dezembro de 2025 e que partes do Claude mudaram desde então; as mudanças estão indicadas abaixo.

## Conceito 1 · O bom pedido em 3 partes

Todo trabalho com o Claude começa com um pedido. A aula recomenda escrever como você falaria com um colega de trabalho: de forma natural, direta e em tom de conversa. Antes de pedir, pense em três partes.

| Parte (nome no curso) | Pergunta que responde | Exemplo da aula | Meu exemplo |
| --- | --- | --- | --- |
| Montar o cenário (*setting the stage*) | Quem é você, qual o objetivo, que contexto o Claude precisa saber? | "Sou líder de marketing de uma startup de streaming e vou apresentar para investidores" | "Estou procurando vaga de Analista de IA em BH" |
| Definir a tarefa (*defining the task*) | O que você quer que o Claude faça: escrever, analisar, construir? | "Pesquise o mercado: tendências, concorrentes e oportunidades" | "Compare meu currículo com esta vaga" |
| Dar as regras (*specifying rules*) | Que estilo, tom, formato ou exemplos o Claude deve seguir? | "Use pesquisa atual com fontes, em relatório de até 5 páginas" | "Responda em tabela e não invente nada" |

**De onde vem:** a aula diz que essas três partes são adaptadas do Framework 4D de AI Fluency, estudado no curso 2 do plano.

## Conceito 2 · Dar contexto ao Claude

Quanto mais o Claude sabe da sua situação, mais a resposta fica do seu jeito. A aula chama isso de um atalho para o Claude entender o que você precisa.

| Forma de dar contexto | O que é, segundo a aula | Na mesa e no armário (aula 1) |
| --- | --- | --- |
| Enviar arquivos (*uploads*) | Anexar documentos na conversa; o Claude lê texto e também imagens, gráficos e tabelas dentro deles | Colocar um papel direto na mesa |
| Conectores (*connectors*) | Dar acesso a fontes como o Google Drive, para buscar informação atualizada quando precisar | Dar a chave do armário |
| Instruções (*Instructions*) | Preferências escritas nas Configurações, que valem para todas as conversas | Um bilhete fixo em toda mesa nova |

**Tipos de arquivo aceitos:** PDF, DOCX, CSV, TXT e imagens como PNG e JPEG.

**Usos sugeridos pela aula:** resumir um documento, descrever uma imagem, achar tendências numa planilha e explicar um código.

**Onde ficam as Instruções:** clique no seu nome ou iniciais, no canto inferior esquerdo, depois em Settings (Configurações), e procure por *Instructions*.

**Mudança desde o vídeo (aviso da página):** a maioria das opções do menu de busca e ferramentas agora fica no botão **+** da caixa de mensagem, e não existe mais um botão para ligar a busca na web: o Claude pesquisa quando isso ajuda.

## Conceito 3 · Ajustar a resposta conversando (iterar)

A conversa com o Claude é feita para ir e voltar. Se a primeira resposta não ficou como você queria, a aula dá três saídas.

| Saída (nome no curso) | Quando usar | Exemplo da aula, em português |
| --- | --- | --- |
| Fazer perguntas de continuação (*ask follow-up questions*) | A resposta está no caminho, mas falta algo | "Pode explicar melhor o segundo ponto?" · "Ajudou, mas pode deixar mais curto?" |
| Dar retorno (*provide feedback*) | Você sabe o que gostou e o que não gostou | "Está bom, mas o tom ficou formal demais. Pode deixar mais leve?" |
| Corrigir o rumo ou recomeçar (*redirect or restart*) | O Claude foi para outro lado | "Na verdade, eu perguntei sobre X, não Y." Em último caso, abra uma conversa nova para limpar o contexto |

**Dica da aula:** clique no ícone de lápis numa mensagem sua para editar e reenviar o pedido.

**A frase da aula para guardar:** o poder do Claude está na conversa contínua, não em pedidos soltos.

## Conceito 4 · Fazer o Claude lembrar de você

| Recurso (nome no curso) | O que é, segundo a aula |
| --- | --- |
| Memória (*Memory*) | Guarda sozinha o contexto importante das conversas: seu cargo, preferências, decisões e jeito de trabalhar. Sincroniza entre os aparelhos |
| Skills | Conjuntos de instruções reutilizáveis que ensinam o Claude a fazer uma tarefa do seu jeito. O Claude usa sozinho quando a tarefa pede |

**Onde ligar a memória:** Settings (Configurações), procure por *Memory*. O botão se chama *Generate memory from chats*. Ali também dá para ver, editar ou apagar o que o Claude lembra.

**Mais sobre skills:** a aula 7, *Working with skills*, ensina a ativar e criar skills.

**Diferença das Instruções:** as Instruções você escreve uma vez e valem sempre; a memória o Claude vai montando sozinho, a partir das conversas.

## Diagrama da aula 2 · O caminho de uma boa conversa

```mermaid
flowchart TD
    P["1 · Pedido em 3 partes<br/>Cenário, tarefa e regras"] --> C["2 · Contexto<br/>Arquivos, conectores e instruções"]
    C --> R["3 · Resposta do Claude"]
    R --> D{Ficou bom?}
    D -- não --> A["Ajustar conversando<br/>Perguntar mais, dar retorno ou corrigir o rumo"]
    A -- nova resposta --> R
    D -- sim --> M["4 · Memória e skills<br/>O Claude lembra de você nas próximas"]
```

*Descrição do diagrama: você faz o pedido em 3 partes, dá contexto e recebe a resposta. Se não ficou bom, ajusta conversando e recebe uma nova resposta, até servir. A memória e as skills fazem o Claude lembrar de você nas próximas conversas.*

## Exercício prático

A aula termina pedindo para mandar um pedido real ao Claude. Fiz um pedido sobre um projeto pessoal e conferi as 3 partes: o cenário estava completo; a tarefa e as regras precisaram de ajuste conversando, e o contexto (a ideia que me inspirou) entrou mesmo sem link.

## Termos desta aula

Os termos estão no [glossário](../../glossario-glossary.md).
