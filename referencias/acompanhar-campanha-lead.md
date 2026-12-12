# Acompanhar e melhorar campanha de LEAD (formulario ou Typebot, Estrutura 1)

Para campanhas de lead em que o pixel de Lead so dispara no lead QUALIFICADO, Estrutura 1 a R$10 por criativo.
Tirado do curso Expert Ads 2027 (12/12/2026). Onde o curso diverge da regra da casa, vale a CASA (marcado ❌).
So leitura e proposta: nenhuma escrita na Meta sem o ok (SKILL.md secao 0).

## 1. O que olhar em cada leitura

| Olhar | Limite | Casa |
|---|---|---|
| Janela | 7 dias, comparada com a semana anterior; nunca 1 dia | ✅ bate |
| Custo por resultado | so o evento principal = lead qualificado | ✅ bate |
| CTR de link | >1% bom; >3% conferir se vira qualificado; >=7% criativo promete outra coisa | 🔸 regua da casa 2 a 5% |
| CTR todos x CTR link | todos 2% pede link >=1%; diferenca grande = vai ao perfil e nao ao formulario | 🆕 |
| Visualizacao da pagina / clique no link | 89% bom, <75% formulario lento ou quebrado; abrir em ate 2 s no celular | 🆕 |
| Frequencia | 1,3 a 1,5 saudavel, ate 2 aceitavel, >2 desgaste: trocar criativo | 🔸 casa 1,5 a 2,5 |
| Video | queda <50% entre 25, 50, 75 e 95%; o que mais retem vira modelo | ✅ |
| Quebra | posicionamento, idade, regiao: onde o qualificado sai mais barato | ✅ |
| Filtros | conferir filtro ativo escondendo dado | ✅ |

Pela API: `inline_link_clicks`, `clicks`, `ctr`, `inline_link_click_ctr`, `actions` com `landing_page_view`,
`frequency`, `video_p25/50/75/95_watched_actions`, breakdowns `publisher_platform`, `age`, `region`.
Gasto em chamada separada (SKILL.md secao 4).

## 2. Quando mexer e o que mexer primeiro

1. Criativo primeiro, antes de publico ou verba. ✅ bate (E1, cada criativo e um teste).
2. Trocar criativo: curso troca com CTR <1% sem conversao em 2 a 3 dias. ❌ casa: nunca pausar abaixo de R$100
   gasto; CTR baixo so acende alerta pra deixar o substituto pronto.
3. Clica e nao preenche: problema e o destino (velocidade, numero de campos, campos visiveis), nao a campanha.
4. O que da qualificado nao se mexe; teste novo em conjunto separado. ✅ bate.
5. Escala: 7 dias bons e +20% por dia, sem salto (salto volta ao aprendizado). 🔸 verba nova so com o ok.
6. Plato (mais verba, nao vem mais lead): voltar a verba anterior e duplicar com criativos novos (como proposta).
7. Desligou criativo: verba vai pros vivos. ✅ ja e regra (ABO redistribui).

## 3. O que testar

- Pelo menos 6 criativos novos por semana, reservas prontos antes do desgaste (~10 campeoes em 100). 🆕
- Criativos realmente diferentes: video, imagem e carrossel; gancho nos 3 s, desdobramento ligado ao gancho, CTA;
  dor ou desejo; modelar quem ja tem resultado no nicho, sem copiar. Copy pela skill copy-anuncio.
- Formulario: menos campos, menos obrigatorios, abertura diferente, velocidade. Uma variavel por teste.
- Ideias: anuncios de concorrente ativos ha mais de 20 dias na Biblioteca de Anuncios (pela API `ads_archive`).

## 4. Nao se aplica aqui

- CBO com 3 criativos por conjunto: a casa usa Estrutura 1 a R$10 por criativo.
- Posicionamento automatico: casa so Facebook e Instagram.
- Ler pelo Gerenciador no navegador: casa so API.
- Verba inicial de 30 a 40% do preco: e de campanha de venda, nao de lead.
