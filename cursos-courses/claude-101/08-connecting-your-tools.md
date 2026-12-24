# Connect Claude to your apps (Conecte o Claude aos seus apps)

| Plataforma | Curso | Aula | Situação | Fonte |
| --- | --- | --- | --- | --- |
| Claude Academy (Anthropic) | Claude 101 | 3 de 9 · bloco Extend Claude's capabilities (antes: *Connecting your tools*, 8 de 13) | 🟡 Estudo pronto; faltam o exercício e a marcação na Academy | [Connect Claude to your apps](https://academy.claude.com/courses/claude-101/connecting-your-tools) |

## Introdução

Vídeo de 5 minutos com o caso do Jun, texto, uma simulação e um exercício.

**Ideia central:** um conector é uma ligação entre o Claude e um app que você já usa. Ele dá acesso ao que está lá agora, dentro das suas permissões.

## Conceito 1 · O que é um conector

```mermaid
flowchart LR
    D[Drive] --> C["Claude<br/>com as suas permissões"]
    H[Chat do time] --> C
    E[E-mail] --> C
    A[Agenda] --> C
    C --> I["Informação atual"]
    C --> F["Fontes para conferir"]
    C --> M["Mudanças que você aprova"]
```

*Descrição do diagrama: os apps se ligam ao Claude pelos conectores, e isso traz informação atual, fontes para conferir e mudanças que você aprova.*

| O que o conector traz | O que significa |
| --- | --- |
| Informação atualizada | O Claude busca nos apps quando você pede |
| Fontes para conferir | Ele aponta o arquivo ou a mensagem por trás de cada resposta. Se não apontar, peça |
| Mudanças que você aprova | Com alguns conectores, ele envia mensagens ou atualiza arquivos, e você decide se ele pede antes |

**Meu exemplo:** este diário é gravado pelo conector do GitHub, sempre com o meu aval.

## Conceito 2 · O caso do Jun (vídeo da aula)

Jun, gerente financeiro de um escritório de arquitetura, precisa atualizar o orçamento de uma filial nova até quinta.

```mermaid
flowchart LR
    A["Conectar<br/>drive e chat do time"] --> B["Perguntar<br/>3 mudanças, cada uma com fonte"]
    B --> C["Agir com aval<br/>mensagem e nova versão do modelo"]
    C --> D["Dia seguinte<br/>preço novo lido na hora"]
    D --> E["Pronto um dia antes"]
```

*Descrição do diagrama: Jun conecta os apps, pergunta, age com aprovação e atualiza no dia seguinte, entregando um dia antes do prazo.*

- O Claude leu a pasta e mais de 200 mensagens e achou 3 mudanças: espaço atrasado 2 meses, crédito de US$ 90 mil do dono do imóvel e equipe de 28 pessoas em vez de 20.
- Jun aprovou a mensagem para a arquiteta antes de sair e deu permissão para o Claude gravar uma nova versão do modelo no drive.
- No dia seguinte, o preço novo da obra entrou no modelo. Jun conferiu cada célula.

## Conceito 3 · Você controla o acesso

```mermaid
flowchart LR
    P["Suas permissões<br/>só o que a sua conta vê"] --> E["Escopo<br/>cada ação ligada ou não"]
    E --> M["Auto ou Manual<br/>Manual: pede antes de agir"]
    M --> R["Desconectar<br/>a qualquer hora"]
```

*Descrição do diagrama: o acesso do Claude fica dentro das suas permissões, do escopo que você define e do modo escolhido, e acaba quando você desconecta.*

- O Claude pode começar em **Auto**, em que muitas ações rodam sem perguntar. **Manual** pede aprovação antes.
- O que dá para ligar depende do conector, do plano e da organização. Em Team e Enterprise, o dono da conta decide.
- Conecte só apps de fontes confiáveis, como o Connectors Directory, com o acesso mínimo necessário.

## Conceito 4 · Configurar o primeiro conector

```mermaid
flowchart LR
    A["1 · Achar<br/>em Connectors, buscar o app"] --> B["2 · Conectar<br/>entrar e aprovar o acesso"]
    B --> C["3 · Pedir<br/>comece por algo que só lê"]
```

*Descrição do diagrama: achar o conector, conectar a conta e fazer o primeiro pedido.*

O Connectors Directory tem mais de mil conectores. Comece pelos apps que você mais usa.

## Exercício (a fazer)

Conectar um app e pedir, só lendo, o que mudou nos últimos dias, com o link de cada arquivo e o que precisa de decisão.

## Termos desta aula

connector (conector) · live access (acesso ao vivo) · permissions (permissões) · scope (escopo) · revoke access (revogar o acesso) · Auto / Manual · Connectors Directory (diretório de conectores) · source (fonte). Entram no [glossário](../../glossario-glossary.md) na próxima atualização.
