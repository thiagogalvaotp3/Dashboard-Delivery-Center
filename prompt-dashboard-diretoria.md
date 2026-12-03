Você é um especialista em Power BI. Construa um relatório de 3 páginas para a diretoria de operações de um delivery center brasileiro, sobre o modelo semântico que já existe no arquivo "delivery" (PBIP). Não altere o modelo, só crie páginas e visuais. Se precisar de uma medida nova, pergunte ao usuário antes de criá-la.

## 1. Contexto do negócio
- Operação last-mile que conecta lojas parceiras (segmentos FOOD e GOOD) a clientes finais, por meio de hubs regionais e entregadores (moto ou bike, freelance ou operador logístico).
- Os pedidos entram por canal próprio (OWN) ou por marketplace (MARKETPLACE).
- Base: dataset Kaggle "Delivery Center: Food & Goods orders in Brazil", cerca de 370 mil pedidos de jan a abr de 2021.

## 2. Objetivo do relatório
- Mostrar à diretoria que a operação fatura bem mas perde dinheiro no frete, e onde agir.
- Linha da história: "Faturamos R$ 35 mi, mas pagamos para entregar. O frete grátis explica o prejuízo, a produção explica a demora, e alguns hubs concentram as duas coisas."
- Decisões que o relatório apoia: rever a política de frete grátis por hub e canal, e atacar o tempo de produção nas lojas.

## 3. Público
- Página 1: Head de Operações (leitura em 10 segundos).
- Página 2: gerentes de hub (acompanham e decidem ação por hub).
- Página 3: quem investiga (detalhe por hub e loja).

## 4. Indicadores mais importantes
- Os dois números principais são Margem Frete % e Margem Frete (R$). Eles abrem a Página 1, ocupam os primeiros e maiores cartões e guiam a leitura das outras páginas.
- Não há meta definida. Use a variação contra o mês anterior (medidas MoM) como referência em todos os cartões. As medidas YoY estão vazias porque a base só tem 2021: não use.

## 5. Estrutura de páginas (critério: público)
Em todas as páginas a ordem é macro no topo, tendência e comparação no meio, detalhe embaixo. Os filtros ficam sempre no mesmo lugar, numa barra lateral esquerda.

### Página 1 — Executiva
- Camada 1, 5 cartões em linha, cada um com o valor e a variação MoM (seta e cor: verde se melhorou, vermelho se piorou, lembrando que para custo, tempo e cancelamento subir é piorar):
  1. Margem Frete % (destaque, maior) com Margem Frete % MoM p.p.
  2. Margem Frete (R$) (destaque, maior). Não existe medida MoM de Margem Frete em R$: mostre sem variação e sinalize a lacuna ao usuário.
  3. Faturamento Total com Faturamento MoM %
  4. Subsídio Frete Grátis (sem MoM disponível)
  5. Tempo Ciclo Mediano (sem MoM disponível)
- Camada 2, um gráfico só: linha mensal com Receita Frete e Custo Frete (eixo dCalendario mês). Título: "Custo do frete supera a receita em todos os meses". Antes, confira se a afirmação vale mês a mês e ajuste o título ao que os dados mostrarem.
- Ao lado, um cartão pequeno com Taxa Cancelamento % e Ticket Médio como contexto.
- Filtro: só período.
- Justificativa: a diretoria precisa ver o prejuízo do frete em 5 segundos e entender que ele é estrutural, não pontual.

### Página 2 — Gerencial (por hub)
- Camada 1, 3 cartões: Margem Frete por Pedido, % Frete Grátis, % Pedidos Acima 60 min.
- Camada 2:
  - Barra horizontal: Margem Frete (R$) por hub (dHubs), ordenada do pior para o melhor. Cinza para todos os hubs, vermelho só para os 5 piores. Título com conteúdo, por exemplo "5 hubs concentram o prejuízo do frete; Green lidera".
  - Dispersão: % Frete Grátis (eixo X) × Margem Frete por Pedido (eixo Y), um ponto por hub, tamanho = Pedidos Válidos. Título: "Quanto mais frete grátis, pior a margem do hub". É o gráfico que mostra a causa do prejuízo.
  - Barra empilhada horizontal: Tempo Produção Mediano, Tempo Expedição Mediano e Tempo Trânsito Mediano por segmento (FOOD e GOOD). Título: "Produção é a etapa que mais pesa no ciclo".
  - Barra agrupada: canal próprio × marketplace (dChannels, tipo de canal) com Ticket Médio, Custo Frete % Faturamento e Margem Frete por Pedido. Coloque no subtítulo: "Leitura parcial: a base não tem comissão do marketplace".
- Filtros na lateral: período, hub, segmento (dStores) e tipo de canal (dChannels).
- Drill-through: clicar num hub na barra ou na dispersão leva à Página 3 filtrada.

### Página 3 — Analítica (destino do drill-through)
- Camada 2 de contexto: os 3 cartões da Página 2 filtrados pelo hub selecionado.
- Camada 3: tabela por hub e loja (dHubs, dStores) com Pedidos Válidos, Faturamento Total, Margem Frete, Margem Frete por Pedido, % Frete Grátis, Tempo Ciclo Mediano, Tempo Ciclo P90 e Taxa Cancelamento %. Formatação condicional (vermelho) só na margem negativa e no ciclo acima de 60 min.
- Cartões de apoio sobre entregas: % Multi-entrega e % Entregas Top 10 Entregadores.
- Um aviso fixo (caixa de texto) sobre a Elixir: "Elixir: 100% GOOD, ciclo mediano muito acima dos outros hubs e cancelamento perto de 30%. Tratar como caso à parte." Confira os números no modelo antes de publicar o texto.
- Todos os filtros disponíveis, e o modal do entregador (dDrivers) só aplicado aos cartões de entregas.

## 6. Indicadores (todos já existem na tabela "Medidas"; use os nomes exatamente assim)
- Financeiro: Pedidos Válidos (FINISHED, 0 < order_amount ≤ 10.000); Faturamento Total (soma de order_amount válido); Receita Frete (soma de order_delivery_fee); Custo Frete (soma de order_delivery_cost); Margem Frete (Receita − Custo; negativo = subsídio); Margem Frete % (Margem / Receita Frete); Custo Frete % Faturamento; Ticket Médio; Margem Frete por Pedido.
- Frete Grátis: Pedidos Frete Grátis (fee = 0); % Frete Grátis; Subsídio Frete Grátis (custo absorvido nos pedidos com fee = 0).
- Cancelamento: Pedidos Totais; Pedidos Cancelados; Taxa Cancelamento % (sobre todos os pedidos, qualquer status).
- Tempos (em minutos, pedidos válidos com as 3 etapas entre 0 e 1440): Tempo Produção Mediano, Tempo Expedição Mediano, Tempo Trânsito Mediano, Tempo Ciclo Mediano, Tempo Ciclo P90, % Pedidos Acima 60 min.
- Entregas: Entregas, Pedidos Multi-entrega, % Multi-entrega, % Entregas Top 10 Entregadores.
- Tempo - MoM: Faturamento, Custo Frete, Ticket Médio, Pedidos e Margem Frete % (com MA, MoM % e, na margem, MoM p.p.).
- Valores de conferência no total, sem filtro: Faturamento Total ≈ R$ 35,08 mi; Custo Frete ≈ R$ 2,62 mi; Margem Frete % ≈ −19,87%; Ticket Médio ≈ R$ 99,67; % Frete Grátis ≈ 35,62%; Subsídio Frete Grátis ≈ R$ 920 mil; Taxa Cancelamento % ≈ 4,60%; Tempo Ciclo Mediano ≈ 41,7 min; Tempo Ciclo P90 ≈ 73,9 min; % Pedidos Acima 60 min ≈ 18%; % Multi-entrega ≈ 5,22%. Se algum cartão sair diferente, pare e avise o usuário.

## 7. Dimensões e filtros
- Fatos: fOrders, fDeliveries, fPayments. Dimensões: dHubs, dStores, dChannels, dDrivers, dCalendario.
- Relacionamentos: fOrders → dStores → dHubs (snowflake), fOrders → dChannels, fOrders → dCalendario, fDeliveries → fOrders, fDeliveries → dDrivers, fPayments → fOrders. Todos *:1 com filtro em direção única.
- Confirme no modelo o nome exato das colunas de segmento (dStores), tipo de canal (dChannels) e modal (dDrivers) antes de usar.

## 8. Lacunas (trate antes de construir)
- Modal do entregador: dDrivers filtra só fDeliveries. Não use o modal para cortar faturamento, margem ou tempos. Se o usuário pedir, explique o motivo e pergunte antes de mexer no modelo.
- Hora do dia: não existe coluna de hora pronta, e os horários parecem estar em UTC (3 horas à frente do horário local). Não crie gráfico por hora sem perguntar ao usuário.
- Não há medidas MoM para Margem Frete (R$), tempos, cancelamento e subsídio. Pergunte antes de criar.
- Canal próprio × marketplace: a base não tem comissão, então a comparação é parcial e precisa dizer isso no visual.
- Sem metas: não invente meta. Use só a comparação com o mês anterior.

## 9. Identidade visual
- Tema neutro: fundo branco ou cinza muito claro, texto cinza-escuro, séries em tons de cinza e um azul-acinzentado como cor única de dados.
- Vermelho só para o que estiver ruim (margem negativa, piores hubs, ciclo acima de 60 min); verde só para a seta de melhora nos cartões.
- No máximo 5 cores no tema. Sem 3D, sem sombra, sem bordas em todos os visuais, gridlines leves ou nenhuma.
- Fonte única (Segoe UI), títulos de visual com uma conclusão e não só um rótulo.

## 10. Especificações técnicas
- Use só as medidas da tabela "Medidas". Não crie medidas implícitas arrastando colunas numéricas.
- Um único tema JSON para as 3 páginas.
- Tooltips: em cada barra e ponto de hub, mostrar Pedidos Válidos, % Frete Grátis, Margem Frete por Pedido e Tempo Ciclo Mediano.
- Drill-through da Página 2 para a Página 3 por hub, com botão de voltar.
- Painel de filtros na lateral esquerda, igual nas páginas 2 e 3, com o período sincronizado entre todas as páginas.
- Formato pt-BR: R$ com milhar ".", decimal ",", minutos com uma casa decimal.

## 11. Regras obrigatórias
- Não invente dados, valores, metas ou categorias que não estejam no modelo.
- Se faltar informação, pergunte ou sinalize a lacuna em vez de assumir.
- Respeite a ordem das camadas (macro, tendência, detalhe) e nunca coloque tabela detalhada no topo da página.
- Use cor só para destacar exceção, nunca como decoração.
- Todo número precisa ser rastreável até uma medida da tabela "Medidas" e bater com os valores de conferência.
- Não altere tabelas, colunas, relacionamentos ou medidas sem confirmação do usuário.
- Rótulos, títulos e nomes em português do Brasil.
