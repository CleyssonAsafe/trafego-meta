# Estrutura, publicos, orcamento, metricas, negocio local e afiliado

Segunda parte do que foi aprendido no curso Expert Ads 2027 (Filipe Detrey), lida em 12/12/2026. A primeira parte
(vendas, pixel e API de Conversao, metodo de testes) esta em `vendas-pixel-testes.md`. Escrito com as nossas
palavras. As regras da casa (SKILL.md, secao 0) valem por cima de tudo aqui.

## 1. Estrutura da conta (antes de anunciar)

Pecas: perfil pessoal real, pagina do Facebook, Instagram comercial ligado a pagina, portfolio empresarial (o
antigo BM), conta de anuncio, conjunto de dados (pixel) e WhatsApp Business ligado a pagina.

- A maior parte dos bloqueios vem de estrutura mal montada. Conferir a estrutura antes de culpar a campanha.
- Perfil com nome e foto iguais ao documento, secao Sobre preenchida, uso normal, 2 fatores por app autenticador
  no Facebook e no Instagram, identidade confirmada (obrigatoria pra tema social, eleicao e politica).
- Cada negocio com estrutura propria (portfolio, conta, pagina, Instagram, pixel). Misturar negocios na mesma conta
  estraga os dados que o Meta usa pra achar comprador.
- Conta de anuncio criada DENTRO do portfolio, nao a que nasce no perfil. Nome empresa + pais, fuso -3 (Sao Paulo),
  moeda do cartao (real; dolar com cartao brasileiro paga IOF e cambio). Instagram ligado a conta do portfolio,
  senao o impulsionar do app gasta na conta pessoal.
- Pagamento: nunca chargeback de cobranca do Meta. Comecar com boleto ou Pix pode travar o cartao depois. Conta nova
  cobra valores menores e mais vezes.
- Aviso "voce nao pode criar campanhas": quase sempre e o e-mail do portfolio sem confirmar.
- Portfolio exige 2 fatores de quem acessa. Contingencia legitima: 2 ou 3 pessoas de confianca com controle total na
  pagina e no portfolio. Nunca segundo perfil proprio (o Meta permite um por pessoa) nem pagina ou perfil falso
  pra gerar portfolio.
- Pagina presa no portfolio de gestor antigo que ninguem acha: criar pagina nova costuma ser mais rapido.
- Na casa: quem monta e confere estrutura no navegador e o Cleysson ou o cliente. A skill so le pela API (contas,
  pixels, paginas, permissoes) e aponta o que falta.

## 2. Publicos

- **Controles** (o Meta respeita): localizacao, idade minima, exclusoes, idioma.
- **Sugestoes** (o Meta usa como ponto de partida e amplia): faixa de idade, genero, interesses, publicos
  personalizados. Quem segmenta de verdade e o criativo: deixar claro pra quem e o anuncio.
- Interesses: no maximo 5, parecidos entre si. Publicos muito diferentes (ex advogados e medicos) = criativos e
  campanhas separados.
- Localizacao: pino com raio e o mais previsivel pra negocio local; exclusao vence inclusao; desmarcar a opcao que
  entrega pra quem so "tem interesse" na regiao quando o negocio e local.
- Brasileiro no exterior: varios paises na localizacao + idioma Portugues (Brasil e Portugal).
- Regras de valor: sobem ou descem o lance por idade, genero, posicionamento, dispositivo, regiao. Servem pra gastar
  menos com quem nao interessa (ex produto feminino com lance menor pra homem). Encarecem o total. Criativo
  especifico muitas vezes dispensa.
- Publico salvo: mudar ele muda TODOS os conjuntos que usam. Pra testar variacao, salvar como novo.

### Personalizados (remarketing) e semelhantes

- Temperatura por retencao: quente 7 a 15 dias, morno 30 a 60, frio 90 a 180.
- Criar com antecedencia: leva 24 a 48 h pra encher; criado dentro do conjunto nasce vazio e atrasa a entrega.
- Fontes do Instagram: seguidores (sem prazo), interagiu com a conta (inclui visita), visitou o perfil (90 e 180),
  engajou com post ou anuncio (30 e 60), mandou Direct (90 e 180, um dos mais valiosos), salvou post.
- Video: por % assistido (25, 50, 75, 95), varios videos do mesmo produto juntos, funciona olhando pra tras.
- Pixel: visitantes 90 dias menos compradores 30; checkout iniciado 180 dias menos compradores.
- Lista de clientes (CSV do CRM ou da plataforma): so clientes proprios, nome com a data, publico NOVO a cada
  atualizacao. Usar pra excluir compradores e gerar semelhante. Nunca lista de terceiros.
- Nome do publico: perfil ou fonte + evento + dias (+ data).
- Semelhante precisa de 100 pessoas no pais e so rende com base de ~100 compradores. Antes disso, publico aberto.
- Na casa: lookalike so com semente verificada e lista de contatos so com ordem explicita (SKILL.md).

## 3. Orcamento

- Comecar pelo objetivo e pelo LUCRO liquido do produto: dele sai o custo maximo por venda.
- Campanha de mensagem: custo por conversa x conversas por venda = custo por venda (R$2 x 10 = R$20).
- Vendas: verba inicial de 30 a 40% do preco do produto por dia. Nunca comecar com a verba maxima.
- Salto grande de verba (R$30 pra R$100) volta a campanha pro aprendizado. Depois de 7 dias bons, +20% por dia.
- No leilao, mais verba encarece o resultado. Margem pra escalar = teto de custo por venda menos o custo atual.
- Plato: mais verba nao traz mais venda. Volta a verba anterior, duplica o conjunto, troca os criativos e reinicia
  com R$50 por dia.
- ROAS = receita / gasto. ROI considera o lucro depois de todos os custos. Nao confundir no relatorio.
- Na casa: verba nova e sempre do Cleysson; a skill calcula e propoe.

## 4. Metricas (regua de leitura)

| Metrica | Leitura |
|---|---|
| Janela de atribuicao | 7 dias como padrao; 1 dia prejudica aprendizado |
| Custo por resultado | so do evento PRINCIPAL; secundarios sao pontilhados |
| Frequencia | 1,3 a 1,5 saudavel, ate 2 aceitavel, acima de 2 so se der lucro (expandir publico ou trocar criativo) |
| Custo por venda estimado | impressoes por venda x (CPM / 1000) |
| CTR de link | acima de 1% bom; acima de 3% pode ser curioso; 7% ou mais, desalinhado com a oferta |
| CTR todos x link | se o todos da 2%, o de link deve dar pelo menos 1%; diferenca grande = gente indo ao perfil e nao ao site |
| Visualizacao da pagina / clique no link | 89% bom, abaixo de 75% ruim (pagina lenta ou quebrada) |
| Velocidade da pagina | 1,5 a 2 s |
| Video | queda menor que 50% entre 25, 50, 75 e 95%; ThruPlay = 15 s ou ate o fim |

- Clique caro + criativo desalinhado = menos venda. Antes de mexer em publico ou verba, ajustar o criativo.
- Clique pro perfil ou WhatsApp ja foi pago: o destino tem que convencer.
- Video que retem: gancho, dor ou beneficio, prova e objecoes, CTA; entregar valor nos 10 a 15 s. Achar o padrao
  dos videos de maior retencao e repetir.
- Quebrar por posicionamento, idade e regiao pra ver onde vende e onde custa menos; levar pro proximo criativo.
- Comparar semanas; conferir filtros ativos que escondem dados.
- Na casa: decisao de pausa continua sendo custo por lead QUALIFICADO e piso de R$100 (SKILL.md secao 4). Esta
  tabela e diagnostico, nao gatilho de pausa.

## 5. Negocio local

- Base: cliente chegando ate voce + prova social. Organizar Instagram, WhatsApp e atendimento ANTES do anuncio.
- Objetivos:
  - Engajamento com destino WhatsApp: mais conversas, mais baratas, lead mais curioso (servico, imobiliaria, seguro,
    convite pra ir ao local).
  - Vendas com destino Mensagens: lead mais pronto, mais caro, menos volume.
  - Comparar os dois uma semana cada e ficar com o que trouxe mais CLIENTES.
  - Nunca objetivo Trafego pra gerar conversa.
  - Trafego pra visitas ao perfil (raio do local) como aquecimento continuo, so com perfil bom e stories diarios.
  - Reconhecimento com raio de 1 a 5 km so pra marca em mercado disputado (nao gera conversa).
- Montagem: 1 campanha, conjunto aberto + conjunto direcionado (ate 5 interesses coerentes), pelo menos 3
  criativos por conjunto, video e imagem em conjuntos separados, CTA no anuncio E na legenda.
- Desmarcar a expansao de localizacao, senao aparece pra outra cidade.
- Post em collab ou com musica bloqueada nao pode virar anuncio.
- Mensagem automatica de abertura termina com uma PERGUNTA.
- Angulos que funcionam: video curto do local, UGC, bastidores, depoimento, print de conversa (sem dado do
  cliente), qualidade do servico, sorteio.
- Perfil: 3 posts por semana no minimo e stories todo dia com anuncio rodando; bio com nome pesquisavel, o que faz,
  endereco, horario e link do WhatsApp; destaques de localizacao, depoimentos, servicos e promocoes.
- WhatsApp Business com catalogo, foto, descricao e horario; fora do horario so mensagem de ausencia.
- Descobrir de onde vem o cliente (pesquisa, QR na mesa, oferta exclusiva do Instagram) e comparar semana a semana
  conversas e custo.
- Datas fortes do nicho planejadas com 40 a 45 dias de antecedencia.
- Verba de referencia do curso pra local: R$150 a R$300 por dia (R$50 e pouco). Na casa: a verba sai da entrevista.

## 6. Afiliado e produto digital

- Comecar vendendo 1x1 no WhatsApp: as perguntas e objecoes (preco, dinheiro, medo de nao funcionar) viram texto da
  pagina e da VSL. Depois, venda direta no automatico.
- Produto pra comecar: R$97 a R$397, comissao acima de 50%. Barato vende direto; caro vende melhor no 1x1. Custo por
  venda sempre abaixo da comissao.
- Produto validado: produtor ativo, vendas saindo, outros afiliados rodando, demanda na Biblioteca de Anuncios.
- Criativo pronto do produtor ja rodou em muitas contas: risco de bloqueio. Editar antes.
- Perfil de nicho ou de especialista, nunca com o nome do produto; ~20 posts antes de anunciar.
- Mesmo pixel na pagina e no checkout; checkout conhecido aumenta confianca.
- Campanha que validou nao se pausa nem se apaga: teste novo nasce ao lado.

## 7. IA na gestao

- A IA executa, a decisao e de quem gere. Sempre conferir o que ela fez.
- A IA tende a concordar com voce: pedir o contraponto antes de decidir.
- Uma conversa por conta de anuncio.
- Pedidos uteis: resumo de 7 dias contra a semana anterior; cruzar os criativos que mais venderam com anuncios de
  concorrentes ativos ha mais de 20 dias na Biblioteca de Anuncios.
- Na casa: a skill ja trabalha assim (simula, mostra, so escreve com o ok).

## 8. Copy de venda (bonus)

- Sequencia de venda: promessa (dor e solucao), prova, conexao (autoridade, afinidade, reciprocidade),
  justificativa (emocional e racional), oferta (empilhamento, ancoragem, valor, preco), quebra de objecoes,
  atendimento.
- Esqueleto curto: "nao estou falando de...", "isso funciona porque...", uma historia, CTA.
- Narrativa: conexao, historia, abrir e fechar loop, beneficio, avatar transformado.
- Na casa: copy passa pela skill copy-anuncio.

## O que nao veio

Modulos so em video, sem texto na pagina: Novo Gerenciador de Anuncios 2026, Meta Ads Andromeda, Campanhas na
Pratica (Afiliado), Funil de Vendas On-line, Paginas de Vendas e os bonus Fabrica de Criativos, Contingencia e
Desbloqueio (so titulos). Os PDFs de apoio (50 angulos, 50 ganchos, 20 CTAs, ficha de cliente ideal) nao foram
baixados.
