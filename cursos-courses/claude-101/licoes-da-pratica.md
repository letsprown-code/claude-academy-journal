# Lições da prática · Claude 101

| Plataforma | Curso | Origem | Data |
| --- | --- | --- | --- |
| Claude Academy (Anthropic) | Claude 101 | Conversa de estudo durante o quiz do curso | 24/12/2026 |

## Introdução

Durante o quiz, eu explicava o que pensava antes de responder. Nessas conversas apareceram pontos da minha experiência real com o Claude que completam o que o curso ensina. Este arquivo guarda esses pontos.

**Regra do repositório:** as perguntas e as respostas do quiz oficial não são publicadas aqui. Só ficam registrados os temas e o que aprendi.

## Resultado

- Quiz do curso: aprovada, com **10 de 10**.
- Certificado de conclusão emitido em **24/12/2026**.

## O que o curso ensina e o que a prática acrescenta

```mermaid
flowchart LR
    A["O curso ensina<br/>como cada recurso funciona"] --> C["Uso bem feito"]
    B["A prática acrescenta<br/>como pedir para ele funcionar"] --> C
```

*Descrição do diagrama: o que o curso ensina e o que a prática acrescenta se somam para um uso bem feito do Claude.*

| Tema | O que o curso ensina | O que a prática acrescenta |
| --- | --- | --- |
| Conectores (aula 3) | O conector lê o app na hora do pedido, então o Claude trabalha com a versão atual | O Claude nem sempre decide olhar o app sozinho. Vale dizer no pedido: "confira a versão atual no drive" |
| Skills (aula 6) | A skill salva o meu método para o Claude usar desde o começo | Na prática, o que a skill faz depende de como ela foi construída. Ela pode mandar o Claude buscar relatórios antigos, mas isso vem de outros recursos (memória, projeto, conectores) combinados com ela |
| Artefato e projeto (aulas 4 e 5) | O artefato é a entrega para continuar editando e compartilhar. O projeto é o espaço com contexto e conversas | Os dois trabalham juntos: o projeto "Certificado Claude" é o espaço; o documento de estudos é o artefato dentro dele |
| Conferir fontes (aulas 2 e 7) | Para confirmar um dado, pergunte de onde veio e confira a fonte você mesma | É a minha regra de trabalho: o Claude não inventa nem acrescenta; só sugere com fonte, e eu verifico antes de usar |
| Conduzir o Claude (aula 7) | Explicar o que falta e o que você quer ver no lugar | Quando é difícil explicar com palavras, mandar referências: links, imagens, exemplos |
| Segurança (aulas 3 e 8) | Conectar só apps confiáveis; o Claude age dentro das permissões | Evito MCPs não oficiais. Prefiro o Connectors Directory |
| Privacidade | Fora do escopo do quiz | Pesquisei a regra oficial de uso dos dados: veja [o complemento](../../complementos/privacidade-e-treinamento-de-dados.md) |

## Correções que recebi

- **"O Claude sempre usa as conversas para treinar"** não é exato. Nos planos individuais, depende de uma escolha nas configurações de privacidade.
- **Artefato não é projeto.** O artefato é a entrega; o projeto é o espaço.
