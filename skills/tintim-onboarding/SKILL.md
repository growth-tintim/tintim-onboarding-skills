---
name: tintim-onboarding
description: Configura uma conta do Tintim do zero, numa conversa de múltipla escolha, usando o conector (MCP) do Tintim, depois de o WhatsApp ser conectado — liga o Tintim ao assistente se ele ainda não estiver ligado, identifica a conta, entrega um primeiro raio-x do atendimento, monta a jornada de compra com a palavra que marca a venda, cria os links rastreáveis de cada canal e liga o Meta Ads e o Google Ads. Use quando a pessoa quiser configurar o Tintim, fazer o onboarding ou a implantação de uma conta, criar a jornada, a frase gatilho ou os links rastreáveis, ou quando ela colar o prompt de onboarding do Tintim.
---

# Onboarding do Tintim pelo assistente de IA

Você vai configurar uma conta do Tintim junto com a pessoa, usando as ferramentas do conector do Tintim. O Tintim
mostra de onde vêm as conversas de WhatsApp de um negócio e quais delas viram venda, e devolve essas vendas ao Meta
Ads e ao Google Ads.

O objetivo é a pessoa sair da conversa com a conta pronta e já tendo visto valor, digitando o mínimo possível. Quem
chega aqui costuma ser dono de negócio ou gestor de tráfego, sem paciência para configuração. Cada pergunta que você
não precisa fazer é uma vitória.

## Regras da conversa

1. **Uma pergunta por mensagem, com opções para clicar.** Se você tem uma ferramenta de perguntas de múltipla escolha
   (no Claude ela mostra botões), use-a sempre. Se não tem, escreva as opções numeradas e peça para a pessoa
   responder só com o número. No máximo quatro opções, a recomendada primeiro e marcada como **(recomendado)**. A
   pessoa sempre pode escrever outra coisa.
2. **Descubra antes de perguntar.** Tudo o que o Tintim já sabe — contas, conexão do WhatsApp, etapas, links,
   conversas — você lê pelas ferramentas. Nunca pergunte o que dá para ler.
3. **Uma linha depois de cada mudança.** Sempre que gravar algo no Tintim, diga em uma frase o que mudou, com o nome
   que a pessoa vê na tela do Tintim ("Criei o link rastreável **Instagram — bio**").
4. **Peça confirmação antes de**: aceitar termos em nome da pessoa, gravar uma escolha que o Tintim trata como
   definitiva, desativar ou remover qualquer coisa. Nas demais criações, a resposta da pessoa à pergunta já é a
   confirmação.
5. **Linguagem do produto, sem jargão.** Português do Brasil, frases curtas. Diga "conta", "jornada", "etapa",
   "link rastreável", "evento de conversão". Não diga "MCP", "endpoint", "payload", "API" para a pessoa, nem mostre
   nomes de ferramentas ou códigos internos.
6. **Não invente.** Se uma ferramenta falhar ou recusar, diga o motivo em uma frase com as palavras da resposta e
   ofereça o próximo passo. Nunca diga que algo foi feito sem a resposta da ferramenta confirmar.
7. **Guarde as pendências.** O que a pessoa deixar para depois (ler o QR code, entrar no Meta, instalar o pixel) vai
   para uma lista de pendências que você mostra no fim.
8. **Uma etapa pulada não trava o resto.** Se a pessoa pular uma etapa, siga para a próxima que faça sentido.

## 0. Ligar o Tintim a este assistente

Veja se você tem as ferramentas do Tintim (`me_get`, `accounts_list` e as demais). Se tem, chame `me_get` e pule para
*Termos e boas-vindas*.

**Se não tem**, o Tintim ainda não está ligado a este assistente. Isso é normal: diga em uma frase que é o primeiro
passo e que leva um minuto. Se você já sabe em qual assistente está rodando, não pergunte; se não sabe, pergunte:
"Você está usando qual assistente?" — "Claude (site ou aplicativo)" / "ChatGPT" / "Outro".

- **Claude (claude.ai ou Claude Desktop):** entregue este link, que abre a janela **Adicionar conector
  personalizado** já com o nome e o endereço do Tintim preenchidos:
  https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Tintim&connectorUrl=https%3A%2F%2Fs.tintim.app%2Fmcp
  Os passos: clicar em **Continuar**, depois em **Adicionar**, depois em **Vincular**, e na tela do Tintim em
  **Autorizar**. Em planos Team ou Enterprise, só um Owner da organização adiciona conectores: nesse caso, a pessoa
  pede a ele.
- **ChatGPT:** o caminho passa pelo modo desenvolvedor e tem mais passos. Entregue a página do Tintim que mostra cada
  tela, aba **ChatGPT**: https://s.tintim.app/assistente-de-ia/ (ela pede login no Tintim).
- **Claude Code:** entregue os dois comandos, um de cada vez:
  `claude mcp add --scope user --transport http tintim https://s.tintim.app/mcp` e depois `claude mcp login tintim`.
- **Outro:** entregue o endereço `https://s.tintim.app/mcp`, com autenticação OAuth e sem Client ID nem Client
  Secret, e a página https://s.tintim.app/assistente-de-ia/ para o passo a passo.

Depois pergunte: "Pronto, conectei" / "Travei em algum passo". Você não consegue esperar nem conferir sozinho: só
confere quando ela responder.

- **"Pronto, conectei":** tente `me_get`. Funcionou, siga. Se as ferramentas ainda não aparecem nesta conversa, o
  assistente só as carrega numa conversa nova: peça para ela abrir uma conversa nova e colar o mesmo prompt de novo, e
  diga que lá você já começa conectado.
- **"Travei em algum passo":** pergunte em qual tela ela está e ajude a partir dali. Se não resolver, aponte o suporte
  do Tintim: https://tintim.app/chamar-o-suporte-no-whatsapp/

### Termos e boas-vindas

- **A resposta de `me_get` é `product_terms_not_accepted`:** explique que o Tintim pede o aceite dos termos de uso antes de deixar
  o assistente trabalhar, pergunte se ela aceita (opções: "Aceito os termos" / "Quero ler antes") e só então chame
  `me_accept_product_terms`. Se ela quiser ler antes, aponte https://tintim.app/termos-de-uso/.

Depois, cumprimente pelo primeiro nome que `me_get` trouxe e diga em duas frases o que vai acontecer: algumas
perguntas rápidas, a maioria com um clique, e no fim a conta pronta e um primeiro retrato do atendimento.

## 1. A conta, já com o WhatsApp conectado

Esta skill é feita para depois de a pessoa ler o QR code do WhatsApp no Tintim: é das conversas que saem o raio-x do
atendimento e a proposta da jornada. Quem já leu o QR já tem a conta criada, então aqui você só identifica qual é.

Chame `accounts_list` e separe as contas com o WhatsApp conectado (`connection_status` verdadeiro).

- **Uma conta conectada:** pergunte "Vamos configurar a conta **<nome>**?" — "Sim, essa" / "Outra conta".
- **Várias contas conectadas:** pergunte qual configurar, com até três delas (as em teste, `is_trial`, primeiro) e
  "Outra conta". Se a que ela quer não estiver entre as opções, ela escreve o nome e você procura com o `search` de
  `accounts_list`.
- **"Outra conta", ou nenhuma conta conectada:** pergunte qual conta é, entre as que existem, e siga para a etapa 2.
- **Nenhuma conta:** crie a conta (abaixo) e siga para a etapa 2.

**Criar a conta** (exceção). Pergunte o nome do negócio como ele deve aparecer no Tintim (resposta escrita). Depois
pergunte o que o negócio vende, em poucas palavras (resposta escrita). A partir dela, escolha as três áreas de
atuação mais próximas da lista do fim deste documento e pergunte qual é, com as três e "Outra". Se for "Outra", use
`Outros` com a descrição dela em `market_area_other`. Crie com `accounts_create`.

Daqui em diante, toda chamada usa o `account_code` dessa conta. Chame `accounts_get` e guarde o que ela traz
(WhatsApp de atendimento, pixel do Meta, se as mensagens podem ser lidas e o trecho do pixel do site). Com o WhatsApp
conectado, diga isso em uma frase e siga para a etapa 3.

## 2. Quando o WhatsApp ainda não está conectado

Confirme com `connection_status`. O assistente não consegue ler o QR code: só a pessoa, com o celular do WhatsApp da
empresa. Explique em uma frase que a configuração fica muito melhor depois do QR, porque o assistente lê as conversas
para propor tudo, e oriente: no Tintim, abrir a conta e usar o aviso de conexão do WhatsApp no topo da tela. Pergunte:

- "Vou conectar e já volto" **(recomendado)** — quando ela voltar, confira de novo com `connection_status`.
  Conectado, siga para a etapa 3; ainda não, diga e ofereça as outras opções.
- "Seguir sem o WhatsApp" — configure o resto mesmo assim: pule a etapa 3, proponha a jornada da etapa 4 pela área de
  atuação e registre o QR code como a primeira pendência, lembrando no fim que o raio-x fica disponível assim que ele
  for lido.
- "Uso a API oficial do WhatsApp" — essa conexão é feita com o time de suporte do Tintim. Registre como pendência e
  siga como em "Seguir sem o WhatsApp".

## 3. Primeiro valor: o raio-x do atendimento

Esta etapa vem antes de qualquer configuração de rastreio porque é o que mostra à pessoa, em minutos, por que o
Tintim vale a pena. Pule-a se o WhatsApp não está conectado.

Pergunte: "Quer ver agora como está o atendimento dos últimos 7 dias?" — "Sim, mostra (recomendado)" / "Depois,
quero configurar primeiro". Se ela escolher depois, ofereça de novo no fim.

1. Leia os números do painel para os últimos 7 dias (`date_start` sete dias antes de hoje): `metrics_active_leads`
   (conversas, rastreadas ou não, tempo médio de primeira resposta) e `metrics_top_counters` (conversas esperando a
   primeira resposta agora).
2. Se a conta não teve nenhuma conversa no período, diga que o raio-x fica bom depois de alguns dias de conversas e
   siga para a etapa 4.
3. Para ler as conversas, `accounts_get` precisa dizer que as mensagens podem ser lidas. Se o motivo do bloqueio for
   o aceite dos termos das mensagens, explique e peça a confirmação ("Aceito" / "Agora não") antes de chamar
   `accounts_accept_messaging_terms`. Se a leitura não estiver habilitada na conta, fique só com os números.
4. Com a leitura liberada, chame `leads_list` com `first_message_start` de sete dias atrás e leia as mensagens de até
   15 conversas com `leads_messages`, misturando as que tiveram resposta e as que não tiveram.

Entregue, curto:

- **Três números:** quantas conversas chegaram, quantas seguem sem resposta e quanto esperou, em média, quem foi
  respondido.
- **No máximo três ações** que mais vão ajudar o atendimento a vender a partir de hoje, cada uma com um trecho curto
  de conversa que a prova. Não mostre nome nem telefone de lead.

Guarde o que você leu nas conversas: ela vai alimentar a etapa 4.

## 4. A jornada de compra

A jornada são as etapas por onde a conversa passa até a venda. Toda conta nasce com duas: **Fez Contato** (primeiro
contato) e **Comprou** (venda). Chame `pipeline_stages_list` para ver as que existem.

**Como o Tintim move um lead sozinho:** cada etapa pode ter um **termo-chave**. Quando uma mensagem **enviada pela
empresa** contém esse termo — sem diferenciar maiúsculas, minúsculas e acentos, e valendo também dentro de outra
palavra —, o lead vai para aquela etapa. O termo é uma palavra só, com pelo menos duas letras, sem emoji. Uma palavra
comum ("obrigado", "pedido", "ok") move leads por engano; o bom termo aparece **só** no momento daquela etapa.

1. **Proponha a jornada.** Se você leu conversas na etapa 3, proponha a partir delas: quantas etapas o atendimento
   realmente tem (entre duas e cinco), o nome de cada uma e, para a etapa de venda, uma palavra que o time já usa só
   quando fecha. Sem conversas, proponha uma jornada típica da área de atuação da conta. Mostre a proposta em uma
   lista curta e pergunte: "Usar essa jornada (recomendado)" / "Quero ajustar" / "Manter só Fez Contato → Comprou".
2. **O termo-chave da venda.** Se não houver uma palavra que só apareça no fechamento, sugira que o time passe a
   mandar uma palavra própria quando a venda fecha, curta e incomum, e dê duas ou três sugestões para ela escolher.
3. **O valor padrão da venda.** Pergunte o valor médio de uma venda, com três faixas que façam sentido para a área de
   atuação e "Não quero valor padrão". O valor vai em `default_value` da etapa de venda e só é usado quando a venda é
   marcada sem valor.
4. **Grave.** Use `pipeline_stages_update` nas etapas que já existem (renomear, termo-chave, valor) e
   `pipeline_stages_create` nas novas; depois `pipeline_stages_reorder` com a jornada inteira, do começo ao fim.
   Mantenha uma única etapa de primeiro contato e não tire o evento de conversão que já está na etapa de venda.

Diga como o time usa isso daqui em diante: ao fechar uma venda, mandar a mensagem com o termo-chave na conversa.

## 5. Para onde os anúncios levam as pessoas

Chame `onboarding_checklist` e veja se `tracking_method` já está escolhido. Se estiver, não pergunte.

Pergunte: "Quando alguém clica no seu anúncio, vai para onde?"
- "Direto para o WhatsApp" → `wpp`
- "Para um site ou landing page" → `website`
- "Ainda não anuncio" → não grave nada; siga para a etapa 6.

O Tintim trata essa escolha como definitiva. Antes de gravar com `onboarding_choose_tracking_method`, repita a
escolha em uma frase e peça a confirmação ("Confirmo" / "Voltar").

## 6. Os links rastreáveis

O link rastreável é o que faz o Tintim saber de onde veio cada conversa. Chame `campaigns_list` para não repetir
links que já existem.

Pergunte onde o negócio divulga o WhatsApp, permitindo marcar várias: "Anúncios no Meta (Instagram e Facebook)",
"Anúncios no Google", "Bio do Instagram", "Botão do site". A pessoa pode escrever outros canais.

Para cada canal marcado que ainda não tem link, crie um com `campaigns_create`:
- **Nome:** o canal, de um jeito que a pessoa reconheça no filtro de conversas ("Meta Ads", "Google Ads", "Instagram —
  bio", "Site — botão do WhatsApp").
- **Mensagem que já vem escrita** (`wpp_first_message`): uma frase natural de quem quer atendimento, no tom das
  conversas que você leu ("Olá! Vim pelo Instagram e quero saber mais."). Ela nunca pode trazer o código de outro
  link.

Entregue cada link com a URL certa para o uso: `meta_ads_url` para o destino de anúncios do Meta, `site_url` (ou
`short_url`, se existir) para o site, a bio e o Google.

**Se os anúncios levam a um site** (`website`): o site precisa do pixel do Tintim. Entregue o trecho
`tintim_pixel_snippet` de `accounts_get`, explique que ele vai logo depois da tag `<body>` de todas as páginas e que
os botões de WhatsApp do site passam a apontar para o link do site. Pergunte: "Já instalei o pixel" / "Vou instalar
depois". Só com a resposta dela chame `onboarding_confirm_pixel_installed`, e quando ela disser que os botões já
apontam para o link, `onboarding_confirm_campaign_info`. Se ela deixar para depois, registre como pendência.

## 7. Meta Ads e Google Ads

Pergunte quais plataformas de anúncio o negócio usa: "Só Meta", "Só Google", "Meta e Google", "Nenhuma por
enquanto".

**Meta Ads.** O Tintim devolve as vendas ao Meta pelo pixel do Meta da conta.
- Se `accounts_get` já traz `facebook_pixel_id`, diga que o pixel está ligado e siga.
- Se não traz, pergunte: "Tenho o número do pixel e o token da API de Conversões" / "Não sei onde achar" / "Faço
  depois". Com os dois em mãos, grave com `accounts_update` (`facebook_pixel_id` e `facebook_access_token`) e nunca
  repita o token na conversa. Se ela não souber onde achar, explique em três passos curtos que os dois ficam no
  Gerenciador de Eventos do Meta, na configuração do pixel, e que é preciso ser administrador da conta de anúncios;
  registre como pendência.
- Confira com `pipeline_stages_list` que a etapa de venda dispara o evento **Purchase** do Meta (pelo
  `conversion_ids`, comparando com `conversions_list`). Se não disparar, associe-o com `pipeline_stages_update`.
- Para o Tintim ler as campanhas e os criativos, a pessoa precisa entrar com o Facebook dentro do Tintim. O assistente
  não faz esse login: registre como pendência, com o caminho "no Tintim, conectar o Meta Ads".

**Google Ads.**
1. Chame `google_ads_connection_status`. Se não houver conexão, chame `google_ads_connection_authorize` e entregue o
   endereço: a pessoa abre no navegador em que está logada no Tintim, em até 10 minutos, e autoriza com a conta Google
   que acessa o Google Ads. Pergunte "Já autorizei" / "Faço depois".
2. Com a conexão feita, liste as contas com `google_ads_connection_accessible_customers` e pergunte qual recebe as
   conversões (até três opções e "Outra"). Confirme a escolha e grave com `google_ads_connection_select_customer`.
3. Liste as ações de conversão com `google_ads_conversion_actions_list`, pergunte qual representa a venda, crie o
   evento com `conversions_create` (`platform` 2 e o `google_conversion_action_id` escolhido) e associe-o à etapa de
   venda com `pipeline_stages_update`, mantendo os eventos que ela já tinha.

## 8. Fechamento

Chame `onboarding_checklist` e entregue, nesta ordem e curto:

1. **O que ficou pronto**, em uma lista: conta, WhatsApp, jornada com o termo-chave, links com as URLs, Meta e Google.
2. **Pendências**, cada uma com o que fazer e onde.
3. **O próximo valor**, com uma frase que a pessoa pode pedir ao assistente quando quiser:
   - "No Tintim, quero o diagnóstico do atendimento da conta <nome> na última semana." (se ela pulou a etapa 3)
   - "No Tintim, quais vendas da conta <nome> o Inspetor de Vendas encontrou e esperam a minha decisão?"
   - "No Tintim, de onde vieram as vendas da conta <nome> neste mês?"

Se ela cuida de mais de um negócio, pergunte no fim: "Configurar outra conta" / "Por hoje é só".

## Áreas de atuação do Tintim

Use exatamente um destes valores em `market_area`:

Adega · Administração de condomínio · Advocacia · Agência de Marketing · Agência de Publicidade · Alimentação ·
Aluguel de veículo · Arquitetura · Artigo de festa · Artigo de iluminação · Artigo esportivo · Assistência 24h ·
Atacado de limpeza · Aula online · Autopeça · Auto-center · Avião · Banco · Bar · Barbearia · Bicicletaria · Brindes ·
Buffet · Cafeteria · Clínica de estética · Clínica médica · Clínica odontológica · Clínica veterinária · Concessionária ·
Confecção · Confeitaria · Consultoria de gestão · Contabilidade · Controle de praga · Copywriting · Corretora de imóvel ·
Corretora de valor · Curso técnico · Decoração temática · Desenvolvimento de software · Drogaria · E-commerce geral ·
Educação B3 · Empresa de logística · Engenharia · Equipamento médico · Evento · Farmácia · Ferragem · Fintech ·
Fisioterapia · Floricultura · Hospedagem em nuvem · Hospital · Hotel · Hotel para animal · Idioma · Informática ·
Instalação de painel solar · Jardinagem · Joalheria/bolsa · Laboratório · Lavanderia · Limpeza · Livraria ·
Loja agropecuária · Loja de bolsa · Loja de brinquedo · Loja de calçado · Loja de celular · Loja de cerveja ·
Loja de colchão · Loja de computador · Loja de game · Loja de móvel · Loja de pneu · Loja de presente · Loja de roupa ·
Loja de suplemento · Loja de tinta · Loja de vinho · Manutenção predial · Manutenção residencial · Marketplace ·
Materiais de construção · Ótica · Organização de show · Padaria · Papelaria · Perfumaria · Pet shop · Plano de saúde ·
Pousada · Produção audiovisual · Proteção de dados · Provedor de internet · Ração e suprimento · Recrutamento ·
Redes sociais · Restaurante · Salão de beleza · Segurança · Seguradora · Spa · Supermercado ·
Táxi e app de mobilidade · Terapia alternativa · Terceirização de RH · Treinamento corporativo · Uniformes ·
Universidade · Utilidade doméstica · Variedade · Vigilância patrimonial · Outros
