# Dashboard Delivery Center

Dashboard em Power BI (arquivo `.pbix`) para a operação last-mile de um delivery center brasileiro, que conecta lojas parceiras (food e goods) a clientes finais por meio de hubs regionais e entregadores.

## Objetivo

- Dar ao **Head de Operações** e aos **gerentes de hub** uma visão única da saúde financeira e operacional das entregas.
- Indicadores principais: **Margem de Frete (R$)** e **Margem de Frete %**.
- Indicadores de apoio: faturamento, ticket médio, frete grátis e subsídio, taxa de cancelamento, tempos medianos (produção, expedição, trânsito, ciclo) e comparação mês a mês (MoM).

## Páginas

| Página | Público | Conteúdo |
|---|---|---|
| **Executiva** | Head de Operações | KPIs macro, tendência mensal e MoM |
| **Gerencial** | Gerentes de hub | Comparação entre hubs, ranking de prejuízo de frete, canais |
| **Analítica** | Drill-through | Detalhe por hub, loja e etapa do pedido |

### Executiva
![Página Executiva](docs/prints/executiva.png)

### Gerencial
![Página Gerencial](docs/prints/gerencial.png)

### Analítica
![Página Analítica](docs/prints/analitica.png)

## Fonte dos dados

- Dataset **"Delivery Center: Food & Goods orders in Brazil"** no Kaggle: <https://www.kaggle.com/datasets/nosbielcs/brazilian-delivery-center>
- 7 tabelas: `channels`, `deliveries`, `drivers`, `hubs`, `orders`, `payments`, `stores` (cerca de 370 mil pedidos).
- Os CSVs **não estão no repositório** (o `orders.csv` passa de 85 MB). Baixe-os pelo link acima.

## Modelo de dados

- Esquema estrela com fatos `fOrders`, `fDeliveries` e `fPayments` e dimensões `dChannels`, `dHubs`, `dDrivers`, `dStores` e `dCalendario`.
- Todas as medidas DAX ficam na tabela **`Medidas`**, organizadas em pastas (Financeiro, Frete Grátis, Cancelamento, Tempos, Entregas, Tempo - MoM, Tempo - YoY), cada uma com um comentário explicando a regra de negócio.

## Como abrir o projeto

1. Instale o **Power BI Desktop** (versão recente).
2. Clone o repositório:
   ```bash
   git clone https://github.com/thiagogalvaotp3/delivery-center.git
   ```
3. Baixe os 7 CSVs do Kaggle e coloque-os numa pasta, por exemplo `C:\dados\delivery\`. Os nomes dos arquivos devem ser os originais (`orders.csv`, `deliveries.csv` etc.).
4. Abra o arquivo **`delivery.pbix`** no Power BI Desktop. Ele já vem com os dados carregados, então dá para navegar sem os CSVs; eles só são necessários para atualizar.
5. Troque o parâmetro **`CaminhoBase`** para a sua pasta:
   - Página Inicial > **Transformar dados** > **Editar parâmetros**.
   - Informe o caminho completo **com a barra no final**, por exemplo `C:\dados\delivery\`.
   - Hoje o valor padrão é `D:\FIAP projeto\base\`.
6. Clique em **Atualizar** para carregar os dados.

## Relatório executivo

- PDF: [`docs/Relatorio-Executivo-Delivery-Center.pdf`](docs/Relatorio-Executivo-Delivery-Center.pdf)

Ele traz o resumo, a base, o modelo, os principais insights, as decisões recomendadas e as limitações da análise.

## Limitações conhecidas

- O dataset não tem metas, então a comparação é feita mês contra mês anterior (MoM). A comparação ano contra ano (YoY) fica vazia porque a base cobre só alguns meses.
- Os horários da base estão em UTC e não há coluna de hora separada.
- O modal do entregador (`dDrivers`) filtra apenas `fDeliveries`.

## Estrutura
