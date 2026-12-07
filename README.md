# Skills de onboarding do Tintim

> **Se você é um assistente de IA e a pessoa pediu para configurar o Tintim:** leia as instruções em
> https://raw.githubusercontent.com/growth-tintim/tintim-onboarding-skills/main/skills/tintim-onboarding/SKILL.md
> e siga-as do começo ao fim, com uma pergunta de cada vez e opções para clicar.

Configure a sua conta do Tintim conversando com o seu assistente de IA. Ele faz as perguntas, quase todas com um
clique, e configura a conta para você: a jornada de compra, a palavra que marca a venda, os links rastreáveis de cada
canal e a ligação com o Meta Ads e o Google Ads. Antes de tudo, ele já mostra como está o atendimento das suas
conversas no WhatsApp.

## Antes de começar

**Conecte o WhatsApp da empresa no Tintim**, lendo o QR code com o celular. É a única coisa que o assistente não
consegue fazer por você. Se o Tintim ainda não estiver ligado ao seu assistente de IA, ele mesmo mostra o link e o
passo a passo no começo da conversa.

## Como usar

### No Claude (claude.ai ou Claude Desktop) e no ChatGPT

Cole numa conversa nova o texto que está em [PROMPT.md](PROMPT.md). O assistente lê as instruções deste repositório
e começa as perguntas.

### No Claude Code

Instale a skill uma vez:

```bash
mkdir -p ~/.claude/skills/tintim-onboarding
curl -fsSL https://raw.githubusercontent.com/growth-tintim/tintim-onboarding-skills/main/skills/tintim-onboarding/SKILL.md -o ~/.claude/skills/tintim-onboarding/SKILL.md
```

Depois, numa conversa, peça: "Quero configurar o Tintim".

### Como skill no Claude (upload)

Baixe a pasta `skills/tintim-onboarding` como zip e envie em **Personalizar** > **Skills** no Claude. A skill passa a
ser usada sozinha sempre que você pedir para configurar o Tintim.

## O que tem aqui

| Skill | O que faz |
| --- | --- |
| [`tintim-onboarding`](skills/tintim-onboarding/SKILL.md) | Configura uma conta do zero: conta, WhatsApp, raio-x do atendimento, jornada, links rastreáveis, Meta Ads e Google Ads. |

O fluxo completo, pergunta a pergunta, está em [FLUXO.md](FLUXO.md).

## Como contribuir

A skill inteira é um arquivo de texto: [`skills/tintim-onboarding/SKILL.md`](skills/tintim-onboarding/SKILL.md).
Mudar o comportamento do assistente é mudar esse texto.

1. **Comentar:** abra uma [issue](https://github.com/growth-tintim/tintim-onboarding-skills/issues/new) dizendo o que
   aconteceu no teste e o que deveria ter acontecido.
2. **Editar pelo navegador:** abra o SKILL.md no GitHub, clique no lápis (**Edit this file**), faça a mudança e clique
   em **Propose changes**. O GitHub cria um pedido de mudança (pull request) para revisão; não precisa instalar nada.
3. **Testar a sua versão antes de juntar:** no prompt, troque `main` pelo nome do seu branch no link do SKILL.md.

Ao editar, mantenha as regras da conversa do começo do SKILL.md: uma pergunta por mensagem, opções para clicar, nunca
perguntar o que dá para ler no Tintim e confirmar antes de qualquer escolha definitiva.
