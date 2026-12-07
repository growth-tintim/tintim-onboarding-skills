# Skills de onboarding do Tintim

Configure a sua conta do Tintim conversando com o seu assistente de IA. Ele faz as perguntas, quase todas com um
clique, e configura a conta para você: a jornada de compra, a palavra que marca a venda, os links rastreáveis de cada
canal e a ligação com o Meta Ads e o Google Ads. Antes de tudo, ele já mostra como está o atendimento das suas
conversas no WhatsApp.

## Antes de começar

1. **Conecte o WhatsApp da empresa no Tintim**, lendo o QR code com o celular. O assistente não consegue fazer essa
   parte por você.
2. **Conecte o Tintim ao seu assistente de IA.** No Tintim, abra **Assistente de IA** > **Comece por aqui** e siga a
   aba do assistente que você usa (Claude, ChatGPT, Cursor, VS Code).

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
