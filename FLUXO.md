# O fluxo da conversa, pergunta a pergunta

Resumo legível do que a skill [`tintim-onboarding`](skills/tintim-onboarding/SKILL.md) faz. A fonte de verdade é o
SKILL.md: se os dois divergirem, vale o SKILL.md, e este arquivo deve ser corrigido.

Regras gerais: uma pergunta por mensagem, no máximo quatro botões, o recomendado primeiro. O assistente lê no Tintim
tudo o que dá para ler e só pergunta o resto. O que a pessoa deixa para depois vira pendência e aparece no fim.

**Antes da conversa:** a pessoa lê o QR code do WhatsApp no Tintim e cola o [prompt](PROMPT.md) numa conversa nova.

| Etapa | Pergunta | Botões (★ = recomendado) | O assistente faz sozinho |
| --- | --- | --- | --- |
| **0. Ligar o Tintim** (só se o conector não estiver ligado) | Você está usando qual assistente? | Claude (site ou aplicativo) · ChatGPT · Outro | Entrega o link do conector (Claude) ou a página do passo a passo (ChatGPT) |
| | Me avisa quando terminar | Pronto, conectei · Travei em algum passo | Confere a conexão; se as ferramentas não aparecem, pede uma conversa nova |
| | Aceita os termos de uso do Tintim? (só se pendente) | Aceito os termos · Quero ler antes | Cumprimenta pelo primeiro nome |
| **1. Qual conta** | Vamos configurar a conta X? | Sim, essa · Outra conta | Lista as contas e separa as com WhatsApp conectado |
| | (sem conta) nome, o que vende, área de atuação | escrito · escrito · 3 áreas + Outra | Cria a conta |
| **2. WhatsApp fora** (só se não conectado) | A configuração fica melhor com o WhatsApp conectado | ★ Vou conectar e já volto · Seguir sem o WhatsApp · Uso a API oficial | Confere de novo quando a pessoa volta |
| **3. Raio-x** | Quer ver como está o atendimento dos últimos 7 dias? | ★ Sim, mostra · Depois, quero configurar primeiro | Lê os números e até 15 conversas; entrega 3 números e até 3 ações com trechos, sem nome nem telefone |
| | Aceita os termos das mensagens? (só se bloqueado) | Aceito · Agora não | |
| **4. Jornada** | Pelas conversas, a jornada é: … | ★ Usar essa jornada · Quero ajustar · Manter só Fez Contato → Comprou | Cria, renomeia e ordena as etapas |
| | Qual palavra o time manda só quando fecha? (se não houver uma natural) | 2 ou 3 sugestões | Grava o termo-chave na etapa de venda |
| | Valor médio de uma venda | 3 faixas · Não quero valor padrão | Grava o valor padrão |
| **5. Destino dos anúncios** (se ainda não escolhido) | Quando alguém clica no anúncio, vai para onde? | Direto para o WhatsApp · Site ou landing page · Ainda não anuncio | |
| | Confirma? (a escolha é definitiva no Tintim) | Confirmo · Voltar | Grava a escolha |
| **6. Links rastreáveis** | Onde vocês divulgam o WhatsApp? (várias) | Anúncios no Meta · Anúncios no Google · Bio do Instagram · Botão do site | Cria um link por canal e entrega a URL certa de cada um |
| | (se site) Instalou o pixel do Tintim? | Já instalei o pixel · Vou instalar depois | Marca o pixel como instalado |
| **7. Meta e Google** | Quais plataformas de anúncio vocês usam? | Só Meta · Só Google · Meta e Google · Nenhuma por enquanto | |
| | Meta: tem o número do pixel e o token? (se faltar) | Tenho os dois · Não sei onde achar · Faço depois | Grava pixel e token; confere o evento Purchase na etapa de venda |
| | Google: abra o link de autorização em até 10 minutos | Já autorizei · Faço depois | Gera o link |
| | Qual conta do Google Ads recebe as conversões? | até 3 contas · Outra | Grava a conta |
| | Qual ação de conversão representa a venda? | até 3 ações · Outra | Cria o evento e liga à etapa de venda |
| **8. Fechamento** | Configurar mais alguma conta? | Configurar outra conta · Por hoje é só | Entrega o que ficou pronto, as pendências e 3 frases de próximo valor |

## O que o assistente não faz

- Ler o QR code do WhatsApp.
- Entrar com o Facebook dentro do Tintim, que é o que libera campanhas e criativos do Meta.
- Esperar ou conferir algo sozinho: ele só age quando a pessoa responde.
- Aceitar termos, gravar escolhas definitivas ou desativar algo sem confirmação.

## Ainda a conferir

- O caminho inteiro numa conta real.
- Se o Claude e o ChatGPT carregam o conector adicionado no meio da conversa, ou só numa conversa nova.
- O envio da skill como arquivo em **Personalizar** > **Skills** no Claude.
