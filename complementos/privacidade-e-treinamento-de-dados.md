# Privacidade e treinamento com os meus dados

| Tema | Fonte | Conferido em |
| --- | --- | --- |
| Se as conversas com o Claude são usadas para treinar modelos | Central de privacidade e documentação da Anthropic (links abaixo) | 24/12/2026 |

## Introdução

Durante o quiz do Claude 101, surgiu a dúvida: o que eu compartilho com o Claude vai para algum lugar para deixá-lo mais inteligente? Pesquisei nas páginas oficiais. Este é o meu resumo; a regra pode mudar, então confira os links.

## Resumo

```mermaid
flowchart TD
    A["Minha conversa"] --> B{"Plano?"}
    B -->|"Free, Pro, Max"| C{"Opção de melhorar o Claude ligada?"}
    B -->|"Team, Enterprise, API"| D["Não treina, salvo programa específico"]
    C -->|Sim| E["Pode ser usada no treinamento<br/>guardada sem identificação por até 5 anos"]
    C -->|Não| F["Não é usada em treinamentos futuros"]
```

*Descrição do diagrama: o uso da conversa no treinamento depende do plano e, nos planos individuais, da opção escolhida nas configurações de privacidade.*

| Situação | O que acontece |
| --- | --- |
| Planos individuais (Free, Pro, Max) | A pessoa escolhe se permite usar as conversas para melhorar o Claude |
| Opção ligada | Os dados podem ficar guardados, sem identificação, por até 5 anos para treinamento |
| Opção desligada | Conversas antigas e novas não entram em treinamentos futuros |
| Conversa excluída do histórico | Não entra em treinamentos futuros, mas continua nos treinamentos já em andamento ou concluídos |
| Chat anônimo (incógnito) | Nunca é usado para melhorar o Claude, mesmo com a opção ligada |
| Conectores do Google (Gmail, Drive, Agenda) | Os dados dos conectores não são usados para treinar. O que eu copio e colo deles na conversa pode ser usado, se a opção estiver ligada |
| Botões 👍 / 👎 | A conversa inteira pode ficar guardada por até 5 anos |
| Planos Team, Enterprise e API | Não são usados para treinar, a não ser que a empresa entre num programa específico |

## O que fazer na prática

- Conferir a minha escolha em **Configurações → Privacidade**.
- Usar um chat anônimo para assuntos sensíveis.
- Não colocar na conversa senhas, dados pessoais de terceiros ou informações de clientes que não precisam estar lá.

## Fontes oficiais

- [Is my data used for model training? (planos individuais)](https://privacy.claude.com/en/articles/10023580-is-my-data-used-for-model-training)
- [How long do you store my data?](https://privacy.claude.com/en/articles/10023548-how-long-do-you-store-my-data)
- [Who can view my conversations?](https://support.claude.com/en/articles/8325621-i-would-like-to-input-sensitive-data-into-my-chats-with-claude-who-can-view-my-conversations)
- [Use Google Workspace connectors](https://support.claude.com/en/articles/10166901-use-google-workspace-connectors)
- [Is my data used for model training? (planos comerciais)](https://privacy.claude.com/en/articles/7996868-is-my-data-used-for-model-training)
- [Updates to Consumer Terms and Privacy Policy](https://www.anthropic.com/news/updates-to-our-consumer-terms)
