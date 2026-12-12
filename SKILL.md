---
name: trafego-meta
description: Monta, otimiza e pausa campanha Meta Ads pela API com as regras da casa do Cleysson (entrevista antes, Estrutura 1, 2 e 3, nomes, UTM, verba minima, benchmark, so pausar nunca apagar, ABO redistribui, nao pausar abaixo de R$100, 1 escrita a cada 8s, campanha alheia nao mexe, chave do cofre sem imprimir). Use em qualquer pedido de subir campanha, "sobe a Estrutura 1", criar conjunto ou anuncio, otimizar, trocar verba, desligar criativo, pausar campanha ou analisar conta de anuncio de cliente. A skill so PREPARA e mostra a simulacao, nenhuma escrita na Meta sai sem o ok do Cleysson. Tambem campanha de VENDAS (site, checkout Hotmart, Kiwify, Eduzz, Cartpanda, Shopify) e venda pelo WhatsApp, instalar e conferir pixel e API de Conversao, e o metodo de testes de criativo, publico e destino.
---

> Dados da SUA agencia (clientes, servidor, planilhas): se existir `~/.claude/fichas-clientes/notas/trafego-meta.md`, ler antes. Fica fora do repositorio publico.


# trafego-meta

Skill de trafego Meta da agencia. Ela prepara o plano, o script e a simulacao. Quem decide e o Cleysson. Fonte de tudo aqui: o cofre Obsidian em `~/.claude/projects/-Users-cleyssonvieira/memory` (abreviado como `memory/`).

## 0. Travas que valem acima de tudo (HARD)

- **Nada na Meta sem permissao.** A skill monta e mostra, a escrita so roda depois do ok dele no chat. Ordem ja dada no chat vale como ok pra aquela escrita (memory/05-Regras/F04-Trafego-Pago/fb_meta_escrita_por_ssh.md). Fonte: memory/00-Agencias/Cleysson/_Regras.md
- **Meta SO por API.** Nunca Gerenciador, Business Manager ou facebook.com no navegador, nem pra LER. Se a API nao entrega, reportar e perguntar (fb_meta_ads_browser.md).
- **So pausar, nunca apagar.** Nunca `api_delete()` em campanha, conjunto ou anuncio. Sempre `status=PAUSED`. Duplicada vira `ZZ DUPLICADO - <nome>` e fica PAUSED. Rodar `install_no_delete_guard()` do `lib/safety.py` no script. Atencao: `DELETE` de post do Instagram NAO passa pela trava e apaga de verdade, nunca chamar nem como teste (fb_meta_ads_never_delete.md, ref_meta_ads_api_create.md, memory/06-Referencias/F08-Social-Media-e-Conteudo/ref_instagram_post.md).
- **1 escrita a cada 8s, sem rajada, sem tentativa e erro.** Na primeira resposta de limite (erro 17, subcode 2446079) PARA tudo, espera 45 min sem chamada, faz 1 GET leve lendo `x-business-use-case-usage`, `x-app-usage` e `x-ad-account-usage` e so segue abaixo de 40%. Conferir com 1 leitura no fim, nunca uma por item. GET tambem conta (fb_meta_ads_api_rate.md, fb_account_safety_first.md). A nota ref_meta_ads_api_create.md fala em ~2s, a regra HARD de 8s vence.
- **Campanha que nao criamos nao se mexe nem se sugere.** Conferir quem criou pelo registro de atividades (`GET /act_<id>/activities`). O ator "API de Monitoramento" e o NOSSO System User, nao a Meta (memory/06-Referencias/F04-Trafego-Pago/ref_meta_actor_api_monitoramento.md). Cliente com gestor proprio: nao altera nada dele. Campanha rodando que nao esta no registro de escopo: perguntar antes de contar (fb_nao_mexer_campanha_alheia.md, memory/06-Referencias/F04-Trafego-Pago/ref_escopo_campanhas_por_cliente.md).
- **Chaves so do cofre, sem imprimir.** Token Meta em `~/.meta-ads-secrets/.env`, lido pelo `lib/meta_client.py` com `load_dotenv`. No servidor, no .env do cofre de la. Nunca colar valor em script, chat, Trello ou WhatsApp (memory/07-Sistemas-da-Agencia/ref_cofre_chaves.md).
- **Nada vai pro cliente sem o "pode enviar" dele no texto exato.** Pro cliente o sistema e Zeos, nunca GoHighLevel nem Lead Connector. Redistribuicao e pausa aparecem como decisao do Cleysson, nunca do robo (_Orquestrador.md, memory/05-Regras/F10-WhatsApp-e-Atendimento/fb_cliente_nao_sabe_do_robo.md).
- **Nao mexer em automacao nem em GHL em lote** (memory/05-Regras/F09-Funil-CRM-e-Automacao/fb_nao_mexer_automacoes.md, fb_ghl_never_bulk.md).
- **Conta e BM pelo NOME, nao pelo ID** nas mensagens (fb_mostrar_nome_nao_id.md). Conta pre-paga: falar so de SALDO, nunca "suba o limite" (fb_prepaga_sem_limite.md).

## 1. Antes de montar: entrevista (obrigatoria)

Nenhuma campanha sem as 5 respostas: **investimento, diario, estrutura, destino e publico** (memory/00-Agencias/Cleysson/_Regras.md). A entrevista roda pela skill **entrevista-campanha** (`~/.claude/skills/entrevista-campanha/SKILL.md`), que devolve a ficha e grava a aprovada em `memory/01-Clientes/<Cliente>/trafego/fichas/AAAA-MM-DD-<campanha>.md`. Sem a ficha gravada, esta skill nao monta nada: abrir o arquivo e montar pelo que esta nele, nao pelo que lembra do chat. Ficha antiga de outra campanha nao vale pra campanha nova. Antes de otimizar ou pausar, ler tambem as ultimas linhas de `memory/01-Clientes/<Cliente>/trafego/decisoes.md` pra saber o que ja foi feito por esta skill. Ele nao e o historico inteiro: pausa do robo e botao de sugestao do Adao ficam no `pause_log.json` do Adao, e mexida manual so aparece no registro de atividades da Meta. Junto, confirmar na tela conta de anuncio, Pagina e Instagram do cliente com a trava `confirm_client_setup` (digitar SIM) do `lib/safety.py` (fb_meta_ads_client.md).

Conferir tambem:
- CPL historico da conta (`get_insights(level='campaign', date_preset='maximum')`). Se verba do conjunto < 2x CPL, avisar no resumo com o numero (memory/06-Referencias/F04-Trafego-Pago/ref_abo_cbo_2026_orcamento.md).
- Nicho restrito (ex poker): nada do nicho na campanha, conjunto, titulo e texto, o formulario pode (fb_nicho_restrito_sem_palavra.md).
- Titulo e copy passam pela skill **copy-anuncio**.

## 2. Montar

**Antes de montar, conforme o caso** (curso Expert Ads 2027, ja com as regras da casa por cima):
- Estrutura da conta, publicos (controles x sugestoes, remarketing, semelhante), orcamento pelo lucro, regua de
  metricas, negocio local, afiliado, IA e copy de venda: `referencias/estrutura-publicos-metricas.md`.
- Venda no site ou checkout, venda pelo WhatsApp, pixel e API de Conversao, metodo de testes:
  `referencias/vendas-pixel-testes.md`.

**Campanha de VENDAS (site/checkout) ou venda pelo WhatsApp:** seguir `referencias/vendas-pixel-testes.md`
(checklist antes de subir, pixel e API de Conversao por plataforma, conjunto por persona, metodo de testes,
escala de +20%/dia depois de 7 dias). Objetivo `OUTCOME_SALES`, conjunto `OFFSITE_CONVERSIONS`,
`promoted_object = {pixel_id, custom_event_type: "PURCHASE"}`. As travas da secao 0 valem igual.

**Objetivo (lead, o padrao):** funil sempre `OUTCOME_LEADS`, conjunto `OFFSITE_CONVERSIONS`, `promoted_object = {pixel_id, custom_event_type: "LEAD"}`. Nunca trafego nem visualizacao. Objetivo nao se edita depois (fb_meta_ads_optimization.md).

**Estruturas** (memory/06-Referencias/F04-Trafego-Pago/ref_meta_ads_campaign.md):
- **Estrutura 1:** varios conjuntos, 1 anuncio por conjunto, verba no CONJUNTO (ABO). Sem verba total dita: cada criativo vira conjunto a R$10/dia, TODOS sobem e todos ativos (a campanha fica pausada ate o sim). Resumo com 3 numeros: quantos na pasta, quantos subiram, quantos ativos e quanto em cada (fb_estrutura1_todos_ativos.md).
- **Estrutura 2:** 1 conjunto com todos os anuncios, verba na CAMPANHA (CBO).
- E1 e E2 SEMPRE com cargo (`work_positions`).
- Catalogo amplo ABO-01 a CBO-08: memory/06-Referencias/F04-Trafego-Pago/ref_meta_ads_estruturas.md

**Publico** (`config/defaults.json` e fb_meta_ads_targeting.md):
- Advantage+ Audience ligado, `age_min 25`, `age_max 65`, sugestao `age_range [25, 55]`, `publisher_platforms` SEMPRE explicito: `["facebook","instagram"]` ou, quando o pedido for so Instagram, `["instagram"]`. NUNCA Messenger, Audience Network, Threads nem outro, nem Advantage+ posicionamentos; nunca mandar `messenger_positions` nem `audience_network_positions`. Conjunto existente com algum deles: propor tirar e avisar (05-Regras/F04-Trafego-Pago/fb_sem_audience_network.md).
- Cargo SEMPRE dentro de `targeting["flexible_spec"] = [{"work_positions": [...]}]`, nunca solto no topo com Advantage, senao aprova e nao entrega (fb_cargo_dentro_flexible_spec.md).
- So mulheres ou so homens: ai desliga o Advantage.
- Lookalike so com semente verificada (fb_lookalike_so_com_semente_verificada.md). Lista de contatos so com ordem explicita (fb_lista_cliente_sempre.md).

**Verba minima:** verba total menor que o minimo por conjunto: sobe todos a R$10 e ativa so o que cabe (R$50 = 5 conjuntos) (fb_orcamento_minimo_conjunto.md). Mais de 10 criativos: sugerir pro cliente 10 a R$10 = R$100/dia, mensagens diferentes, o resto de reserva (fb_sugerir_10_criativos_100_dia.md). "Teto" e referencia dele, nunca `spend_cap`.

**Nomes** (sempre pelo `lib/naming.py`: `campaign_name`, `ad_set_name`, `ad_name`) (fb_meta_ads_campaign.md):
- Campanha `[origem] [objetivo] - DD/MM`, ex `[typebot] [lead] - 08/07`. `[CVS]` so em campanha que ele subiu pessoalmente, nada de `[IA]`.
- Conjunto `[Publico] [ads N]`, ex `[Aberto] [ads 1]`.
- Anuncio `NN - Tipo`, ex `01 - Video`.
- Retomada pelo `campaign_id` do `created.json`, nunca pelo nome (a data muda e duplica).

**UTM** em todo anuncio, ja na criacao (fb_meta_ads_utm_padrao.md):
```
utm_source={{site_source_name}}&utm_medium={{adset.name}}&utm_campaign={{campaign.name}}&utm_content={{ad.name}}&utm_term={{placement}}
```
Post existente: no `url_tags` do criativo. Teste final confere que os 5 campos GRAVAM no CRM.

**CTA:** `LEARN_MORE` (Saiba Mais). Formulario instantaneo `ON_AD`: `SIGN_UP` (fb_meta_ads_cta_saiba_mais.md).

**Video:** minimo 720x1280, HEVC vira H.264 antes de subir (fb_meta_video_resolucao.md, ref_meta_video_hevc_estoura_cota.md).

**Detalhes de API** (ref_meta_ads_api_create.md): campanha com `special_ad_categories="[]"` e, em ABO, `is_adset_budget_sharing_enabled="false"`. Conjunto com `daily_budget` em centavos e `bid_strategy="LOWEST_COST_WITHOUT_CAP"`. Instagram no criativo por `instagram_user_id` no topo. `degrees_of_freedom_spec` copiado de criativo bom da mesma conta. Tudo nasce PAUSED.

## 3. Ativar (so com o sim dele)

- Funil inteiro testado ponta a ponta antes: formulario, pixel, webhook com UTM, aula certa. Link do criativo batido com o `publicId` vivo do Typebot e HTTP 200 (fb_so_ativar_campanha.md).
- `assert_geo(ad_set_id, esperado=("BR",))` do `lib/safety.py` antes de ativar. Geo do cliente se for regional (fb_sempre_verificar_geo.md).
- Ativacao grande: cooldown, poucos GETs, conferir "todos ativos" por ANUNCIO, nao por conjunto (ref_meta_ads_api_create.md, fb_estrutura1_todos_ativos.md).
- Lista vazia da API nao prova ausencia, reconsultar antes de afirmar.

## 4. Otimizar e pausar

- **Acompanhar e melhorar campanha de LEAD (formulario/Typebot, E1 a R$10):** o que olhar, quando mexer e o que testar em `referencias/acompanhar-campanha-lead.md`.
- Metodo de testes (criativo primeiro, depois publico, depois destino), leitura por 7/15/30 dias e escala: `referencias/vendas-pixel-testes.md` secao 6. Pack novo de criativos toda semana.

- Decisao e por **custo por lead QUALIFICADO na janela recente**, nunca CPM, CPL bruto ou acumulado (fb_criativo_novo_conjunto_separado.md, memory/05-Regras/F12-Dados-e-Relatorios/fb_lead_sempre_com_qualificado.md).
- **Gasto em chamada separada (HARD):** `/insights` com `time_increment=1` e janela de 2 dias ou mais devolve spend 0 nas linhas com actions em parte das contas. Pedir gasto numa chamada e acoes noutra, juntando por `ad_id` e `date_start`, senao o CPL sai perto de zero (memory/06-Referencias/F12-Dados-e-Relatorios/ref_meta_gasto_zerado_com_actions.md).
- **Nunca pausar criativo por zero conversao com gasto abaixo de R$100** (regra do Cleysson 07/12, nao R$250) (memory/05-Regras/F04-Trafego-Pago/ref_criativo_zero.md).
- **Benchmark e regua de diagnostico, nao de pausa:** CTR link 2 a 5%, CPM R$5 a R$15, frequencia frio 1,5 a 2,5, hook 3s com 40% na regra da casa, abaixo de 20% e gancho ruim. Lead de WhatsApp nao usa carrinho, checkout nem ROAS (memory/06-Referencias/F04-Trafego-Pago/ref_benchmark_meta_ads.md).
- Criativo novo vai em conjunto SEPARADO com verba propria.
- **ABO, desligou criativo:** na mesma acao a verba do conjunto que ficou vazio volta pros conjuntos vivos da mesma campanha, proporcional, reais inteiros, minimo R$10, mantendo o total que entregava e nunca acima do aprovado. Pausa tambem o conjunto vazio. CBO nao precisa (fb_abo_desligou_redistribui.md).
- Otimizacao com dado na mesa: decidir e avisar o que vai ser feito com o numero, sem botao de opcao. Gasto novo, CRM, fluxo, cliente e apagar continuam sendo dele (fb_decisao_nao_pergunta.md). Mesmo decidido, a escrita so roda depois do ok.
- Teto de CPL do Adao: memory/07-Sistemas-da-Agencia/ref_tetos_clientes_confirmados.md. Mexer em teto, robo ou isencao do Adao e pela skill **adao-config**.

## 5. Scripts reais

Projeto principal `~/Documents/Projetos/meta-ads-campaigns` (memory/07-Sistemas-da-Agencia/prj_meta_ads_campaigns.md):
- `lib/meta_client.py` (`init_api`, le o cofre), `lib/meta_actions.py` (`create_campaign`, `create_ad_set`, `clone_ad_set`, `upload_video`, `create_video_ad_creative`, `create_ad_creative`, `create_ad`), `lib/naming.py`, `lib/targeting.py`, `lib/safety.py` (`confirm_client_setup`, `assert_geo`, `install_no_delete_guard`, `assert_no_delete`), `config/defaults.json`
- `create_campaign.py` (fluxo interativo), `list_active_campaigns.py`, `list_bad_lead_ads.py`, `list_bad_lead_campaigns.py`, `sync_accounts.py`
- `pause_zero_lead_ads.py`: usar SO em leitura (sem `--apply` ele roda em dry run). NUNCA com `--apply`: ele varre todas as contas de uma vez, corta em `SPEND_THRESHOLD = 90.0` (abaixo do piso de R$100), olha o acumulado (`date_preset maximum`) e nao filtra nao cliente nem campanha alheia

Analise so leitura em `~/Agencia/02-Rotinas/analise-campanhas` (memory/06-Referencias/F12-Dados-e-Relatorios/ref_analise_campanhas_todas.md):
- `coleta.py` (numeros das campanhas de lead ativas, tira ex-cliente, nao cliente e campanha alheia, saida `dados.json` e `resumo.txt`) e `flags.py` (melhor anuncio, anuncio pra desligar e cansaco por campanha). A flag DESLIGAR do `flags.py` dispara com R$80 sem lead, abaixo do piso de R$100: serve de pista, quem decide e o custo por lead qualificado
- Modelo de escrita lenta com parada no limite: `~/scripts-temporarios/analise-campanhas/galuppo_link_lento.py`


Criativos estaticos: `~/Agencia/03-Ferramentas/trafego-meta-criativos/build.py` gera PNG 1080x1350 pelo Chrome headless.

## 6. Saida padrao da skill

1. Respostas da entrevista e conta, Pagina e Instagram pelo nome
2. Simulacao: estrutura, nomes, publico, verba por conjunto e total, UTM, CTA, alerta de 2x CPL
3. Lista de escritas na ordem, com o numero de chamadas e o tempo a 8s cada
4. Pergunta unica pedindo o ok. Sem o ok, nada roda.
5. Depois que o lote roda, 1 linha no registro de decisoes (secao 7).

## 7. Registro de decisoes (so acrescenta linha)

Todo lote aprovado ganha UMA linha em `memory/01-Clientes/<Cliente>/trafego/decisoes.md`. Lote e o conjunto de escritas que saiu de um ok so (montar campanha, ativar, pausar, trocar verba, redistribuir ABO).

- Quando: depois da leitura final de conferencia do lote, com os IDs que a Meta devolveu. Ok dado e nada rodou (parou no limite, erro, desistencia): a linha entra igual, com o resultado dizendo o que nao rodou e por que.
- So ACRESCENTA. Abrir em modo de acrescentar (`open(caminho, "a")` ou `>>`). Nunca reescrever, reordenar, apagar nem corrigir linha velha. Errou: linha nova com "Corrige a linha de DD/MM HH:MM".
- Arquivo nao existe: criar com o cabecalho do modelo `~/.claude/skills/trafego-meta/modelo-decisoes.md` e depois acrescentar a linha. `<Cliente>` e a mesma pasta que ja existe em `01-Clientes/`, nunca pasta nova por conta propria.
- Colunas, nesta ordem: data e hora (Sao Paulo) | conta pelo NOME | ficha (nome do arquivo, ou "sem ficha, otimizacao") | frase EXATA do ok entre aspas | antes | depois | IDs criados | IDs pausados | resultado.
  - Frase do ok e a que liberou ESTE lote (resposta a pergunta do passo 4 da secao 6, ou a ordem ja dada no chat), nao o botao da ficha. Copiada do chat sem mudar uma letra. Quebra de linha vira " / ", barra vertical vira `\|`.
  - Antes e depois com numero: status, verba por conjunto ou campanha, quantos ativos. Ex antes "camp PAUSED, 12 conj a R$10", depois "camp ACTIVE, 12 conj a R$10".
  - Pausa por desempenho: o "antes" leva o gasto e os leads qualificados da janela de cada um que foi pausado (prova do piso de R$100 e do custo por lead qualificado).
  - IDs criados e pausados com o tipo na frente: `camp:`, `conj:`, `ad:`, separados por espaco. Nenhum: "nenhum".
  - Resultado: "ok", "PARCIAL, parou no limite no item N" ou "nao executado, motivo".
- Uma linha so por lote, nunca uma por item. Lote grande: os IDs vao todos na mesma linha.
- Nunca chave, token ou senha na linha. Sem travessao.
- Pausa feita pelo robo do Adao (auto kill, origem robo) e acao aprovada no botao de sugestao do Adao (origem sugestao) NAO entram aqui, elas ja ficam no `pause_log.json` do Adao. Aqui entra so o que passou por esta skill com o ok dele.
