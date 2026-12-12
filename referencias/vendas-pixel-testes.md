# Vendas, pixel e testes (playbook)

Aprendido no curso Expert Ads 2027 (Filipe Detrey), modulos "Criando suas Primeiras Campanhas de Vendas",
"Conjuntos de Dados e API de Conversao 2026", "Sua Primeira Campanha Profissional" e "O Segredo das Campanhas de
Resultados" (lido em 12/12/2026, versao do curso de 28/11/2026). Escrito com as nossas palavras e ja com as regras
da casa por cima. Onde a casa e o curso divergem, vale a tabela do fim.

## 1. Qual campanha pra qual negocio

| Negocio | Objetivo | Conversao | Precisa de pixel |
|---|---|---|---|
| Lead pra formulario ou CRM (o nosso padrao) | Leads | Site, evento Lead | Sim |
| Vende pelo WhatsApp (servico, local) | Engajamento ou Vendas com destino Mensagens | Conversas iniciadas | Nao obrigatorio; com CRM marcando lead quente, frio e desqualificado fica melhor |
| Infoproduto (Hotmart, Kiwify, Eduzz, Cartpanda) | Vendas | Site, evento Purchase | Sim, na pagina e no checkout |
| E-commerce (Shopify, loja propria) | Vendas | Site, evento Purchase (+ catalogo) | Sim, na pagina, no carrinho e no checkout |

Regra que vale pra todas: hoje o CRIATIVO segmenta mais que o publico. Publico aberto, criativo que fala com a
persona certa.

## 2. Antes de subir campanha de vendas (checklist)

1. Pixel (conjunto de dados) recebendo atividade e API de Conversao ativa (integracao aparece como "varios"/navegador + servidor).
2. Compra de teste feita e evento Purchase chegando (pode levar ate 8 horas).
3. Pagina e checkout abrindo em ate 2 a 3 segundos NO CELULAR (medir no GTmetrix ou PageSpeed e repetir sempre).
   Pagina lenta queima clique pago.
4. Confianca: checkout de plataforma conhecida, prova social, autoridade, pagina no padrao dos 5 maiores do nicho.
5. Upsell (logo depois da compra), downsell (versao menor ou com desconto), oferta de saida e recuperacao de
   carrinho ligados.
6. UTM configurada no PRIMEIRO anuncio, antes de duplicar (o duplicado leva junto). Ferramenta que cruza venda e
   anuncio (UTMify ou a propria plataforma). O pixel nao conta toda venda; a UTM mostra qual criativo vendeu.
7. Publicos de remarketing: visitas 7 dias, checkout iniciado 14 dias, compradores EXCLUIDOS do frio.
   Semelhante 1% de compradores so depois de ~100 vendas.
8. Custo por venda alvo calculado pelo preco e pela margem antes de subir (o que da pra pagar por venda).

## 3. Montar a campanha de vendas

- Criacao manual, objetivo Vendas, nome com tipo, data e produto (no nosso padrao de nomes).
- Conjunto: local da conversao Site, pixel certo, evento Compra. Atribuicao padrao, sem meta de custo abaixo do
  custo real (lance em volume mais alto).
- Um conjunto POR PERSONA (quem compra e por que), com 3 criativos em sequencia que contam uma narrativa. Nunca
  conjunto com 1 criativo so.
- Imagem, video e carrossel testados em conjuntos separados; uma variavel por teste.
- Anuncio: varias opcoes de texto e titulo, botao Saiba mais em produto digital, midia no tamanho de cada
  posicionamento (quadrado 1080x1080, vertical 9:16), desligar destaque de site e retoques de IA que mudam a peca,
  revisar tudo que a IA gerar.
- Teste de criativo nativo do conjunto: reservar parte da verba e dias, metrica custo por compra; no fim, manter
  o vencedor e reativar os que foram bem.
- Sobe e ESPERA: nao mexer antes de 7 dias.

## 4. Vender pelo WhatsApp

- O servico que mais vende ganha campanha propria, organizada por persona.
- Criativo: gancho, contexto, chamada de BENEFICIO ("agende agora" converte menos), escrito "fale no WhatsApp" na
  arte e botao WhatsApp.
- Copy com dor, promessa, CTA claro e um QUALIFICADOR (atrai o cliente certo, afasta o curioso).
- WhatsApp Business conectado ao Meta, mensagem de abertura configurada, perguntas frequentes com resposta.
- Destino manual so com WhatsApp; meta de desempenho = maximizar conversas.
- Resposta em ate 5 minutos (automacao ou IA). Testar abrir a conversa com texto, audio ou video.

## 5. Pixel e API de Conversao

- Pixel = navegador; API de Conversao = servidor. A API cobre o que o navegador perde (bloqueador, Safari, iPhone).
  O Meta junta os dois pelo ID do evento (event_id) sem duplicar.
- O pixel fica ligado a uma conta de anuncio e NAO se apaga (se reaproveita). Nome que identifica: numero, pagina,
  checkout e data (ex `pxl1 pagina-x hotmart 12-12`).
- Anotar ID do conjunto de dados e o token da API (o token pode ser gerado de novo sem mudar o destino). Guardar
  no cofre, nunca em chat.
- Ligar correspondencia avancada automatica. Na integracao manual da API, marcar os eventos usados, valor, moeda,
  LTV e numero de itens nos eventos de dinheiro, e todos os dados do cliente (e-mail, telefone, fbc, fbp, ID
  externo, ID do evento) em todos os eventos. Isso sobe a nota de qualidade, mas nao vale perseguir nota alta.
- Eventos padrao: PageView, ViewContent, Lead, InitiateCheckout, Purchase (+ Contact, CompleteRegistration).
  PageView e sempre o maior numero. Evento personalizado tem icone de etiqueta.
- Checkout mostrar MAIS vendas que o gerenciador e normal; o contrario indica instalacao errada.
- Onde instalar:
  - Pagina (Greatpages e parecidos): Integracoes > Facebook, ID + token + PageView.
  - WordPress: PixelYourSite OU plugin oficial do Meta, nunca os dois.
  - Hotmart: no produto, Ferramentas > Pixel de rastreamento; venda realizada, todos os pagamentos, valor, envio web +
    API com token verificado. Um pixel por produto ajuda o remarketing.
  - Kiwify: Produtos > produto > Configuracoes > Pixels; desligar Purchase na geracao de Pix e boleto.
  - Cartpanda: Rastreamento e scripts > Pixels; modo Padrao + API; Purchase desligado em boleto e Pix; vincular
    ao produto.
  - Eduzz: pixel no link do produto, token na API, CNAME no DNS, sempre enviar valor.
  - Shopify: app do Meta, conjunto de dados + API + catalogo.
- Conferir: extensao Meta Pixel Helper (so ve o navegador; ID da pagina tem que bater com o do conjunto de dados).
  O lado servidor confere-se nos eventos recebidos.
- Na casa: Meta so por API. Criar pixel, gerar token e ler eventos pela API quando der (`/act_<id>/adspixels`,
  `/<pixel_id>/stats`, `last_fired_time`); o que so existe no Gerenciador de Eventos o Cleysson faz.

## 6. O metodo de testes

1. **Criativo primeiro, sempre.** Pack de 5 a 10 criativos realmente diferentes (video, imagem, carrossel de 4 a 5
   cards; catalogo no e-commerce). Ritmo de pelo menos 6 criativos novos por semana.
2. Estrutura do criativo: gancho (3 primeiros segundos), desdobramento ligado ao gancho, CTA. Todo criativo fala
   de uma dor ou de um desejo; descobrir com pesquisa e conversa com cliente. Modelar quem ja vende no nicho,
   sem copiar. Angulos: o mesmo produto em situacoes diferentes do dia a dia.
3. Verba de teste separada da verba de escala, sem esperar retorno nela. Ajustar ao preco do produto.
4. Teste de criativo: publico aberto, um conjunto por formato, mesma configuracao em todos. Padrao esperado: 1 se
   destaca, 1 mediano, o resto abaixo. Vencedor por vendas, cliques e CTR. Nunca pausar o que vende.
5. Teste de publico so com criativo ja validado. Publico que nao comprou pode responder a outro criativo: muitas
   vezes o problema e a comunicacao, nao o publico.
6. Teste de destino: velocidade, headline, VSL (com, sem, outra), ordem dos blocos (mesmo dominio); no WhatsApp,
   rapidez e abertura; no formulario, poucos campos e visivel.
7. Poucos campeoes saem de muitos testes (~10 em 100). Ter criativos de reserva prontos antes do desgaste.
8. Ler por janela de 7, 15 e 30 dias, nunca por um dia. CPM e termometro. Estimativa do painel nao e promessa.
9. Escala: com 7 dias bons, +20% por dia. Teto: quando o custo por venda sobe e a venda para de crescer, volta a
   verba anterior e duplica a estrutura. O que deu certo deixa de ser teste e vira campanha normal.

## 7. Onde a casa e o curso divergem (vale a CASA)

| Ponto | Curso | Casa (vale) |
|---|---|---|
| Campanha de lead | CBO, conjunto por persona, 3 criativos | Estrutura 1 (ABO, 1 criativo por conjunto a R$10), 2 (CBO) ou 3 (ABO), escolhida na entrevista |
| Posicionamento | Advantage+ automatico | So Facebook e Instagram explicitos, nunca Messenger, Audience Network ou Threads |
| Trocar criativo | CTR < 1% sem conversao em 2 a 3 dias | Nunca pausar abaixo de R$100 gasto; decisao por custo por lead QUALIFICADO |
| Verba minima | R$15/dia por campanha | R$10 por conjunto (ABO); avisar se verba < 2x CPL historico |
| Gerenciador de Eventos | Tudo pelo navegador | Meta so por API; o resto o Cleysson faz |

Campanha de VENDAS (site e checkout) e nova na casa: segue este playbook, com as travas da casa (pausar nunca
apagar, 1 escrita a cada 8s, so FB e IG, ok antes de escrever, piso de R$100 por criativo).
