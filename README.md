<p align="center">
  <img src="docs/assets/banner.svg" alt="E-commerce Data Pipeline" width="100%">
</p>

<p align="center">
  <a href="https://github.com/silvano-moraes-de-souza/ecommerce-data-pipeline/actions/workflows/ci.yml"><img src="https://github.com/silvano-moraes-de-souza/ecommerce-data-pipeline/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <img src="https://img.shields.io/badge/python-3.11%2B-2a78d6" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/PostgreSQL-16-4169e1?logo=postgresql&logoColor=white" alt="PostgreSQL 16">
  <img src="https://img.shields.io/badge/license-MIT-52514e" alt="MIT">
  <a href="https://github.com/silvano-moraes-de-souza/30-days-data-eng"><img src="https://img.shields.io/badge/30%20dias-dia%2001-0b0b0b" alt="30 Dias de Dados e Engenharia de Software"></a>
</p>

> Arquivos brutos de e-commerce entram, um esquema estrela em PostgreSQL sai. Cada lote carrega em uma transação, reexecuções não mudam nada, e a execução só é marcada como bem-sucedida quando as contagens de linhas e os totais em dinheiro batem entre a origem e o mart.

<table>
<tr>
<td align="center"><b>2,7x</b><br/>carga bruta mais rápida com COPY<br/>do que com INSERT em lotes</td>
<td align="center"><b>3,9M linhas</b><br/>de ponta a ponta em 248 s<br/>(escala 10, mediana de 3)</td>
<td align="center"><b>6 checagens</b><br/>reconciliam contagens e centavos<br/>entre o bruto e o mart</td>
<td align="center"><b>13 testes</b><br/>95% de cobertura, contra<br/>PostgreSQL 16 real</td>
</tr>
</table>

<sub>Todos os números vêm de <a href="bench/run.py">bench/run.py</a> e de <a href="results/">results/</a>. Detalhes em <a href="#results">Resultados</a>.</sub>

**Conteúdo:** [Problema](#problema) · [Solução](#solucao) · [Quickstart](#quickstart) · [Resultados](#resultados) · [Como funciona](#como-funciona) · [Decisões de engenharia](#decisoes-de-engenharia) · [Testes](#testes) · [Limitações](#limitacoes)

## Problema

Um time de analytics precisa dos dados de pedidos, clientes, produtos e pagamentos num formato que consiga consultar: um esquema estrela com dimensões limpas e fatos numa granularidade conhecida. A carga precisa ser segura para reexecutar depois de uma falha, precisa rejeitar arquivos cuja estrutura mudou a montante, e alguém precisa conseguir provar que nenhum pedido e nenhum centavo se perdeu no caminho.

## Solução

```mermaid
flowchart LR
    SRC[shopflow-datagen<br/>Parquet snapshot] -->|column contract| L[Load<br/>COPY per batch,<br/>one transaction]
    L --> RAW[(raw.*<br/>append-only,<br/>tagged by batch)]
    RAW --> T[Transform<br/>SQL upserts]
    T --> DIM[(dim_date<br/>dim_customer<br/>dim_product)]
    T --> FACT[(fact_orders<br/>fact_order_items)]
    RAW --> R{Reconcile<br/>counts + money}
    FACT --> R
    R --> META[(meta.pipeline_runs<br/>timings, checks, errors)]
```

| Camada | Tabelas | Granularidade |
|---|---|---|
| raw | customers, products, orders, order_items, payments | uma linha por linha da origem, marcada com `_batch_id` |
| mart | `dim_date`, `dim_customer`, `dim_product` | uma linha por dia / cliente / produto (chaves substitutas, SCD tipo 1) |
| mart | `fact_orders` | uma linha por pedido, com pagamento e entrega anexados |
| mart | `fact_order_items` | uma linha por item do pedido, com custo e margem bruta |
| meta | `pipeline_runs` | uma linha por execução: tempos por etapa, contagens de linhas, resultados da reconciliação, erro |

Os dados vêm de [shopflow-datagen](https://github.com/silvano-moraes-de-souza/shopflow-datagen), o dataset compartilhado desta série.

## Quickstart

Com Docker:

```bash
cp .env.example .env
docker compose up -d db
docker compose run --rm pipeline run --scale 1
docker compose run --rm pipeline runs
```

Sem Docker, contra qualquer PostgreSQL:

```bash
uv sync
export DATABASE_URL=postgresql://user:pass@localhost:5432/ecom_pipeline
uv run ecom-pipeline run --scale 1                # gera um snapshot e carrega
uv run ecom-pipeline run --source data/sf1        # carrega um snapshot existente
uv run ecom-pipeline run --scale 1 --method insert
uv run ecom-pipeline runs                         # últimas 20 execuções
```

Os testes não precisam de preparação em Python 3.11 e 3.12: sem `TEST_DATABASE_URL` eles sobem um PostgreSQL 16 embutido ([pgserver](https://github.com/orm011/pgserver)). Em 3.13, que o pgserver ainda não suporta, aponte `TEST_DATABASE_URL` para qualquer PostgreSQL.

```bash
uv run pytest
```

Depois de carregado, o mart responde perguntas como esta (saída real na escala 1):

```sql
SELECT p.category,
       count(DISTINCT f.order_id)                                              AS orders,
       round(sum(f.line_total_cents) / 100.0)                                  AS revenue_brl,
       round(100.0 * sum(f.gross_margin_cents) / sum(f.line_total_cents), 1)   AS margin_pct
FROM mart.fact_order_items f
JOIN mart.dim_product p USING (product_key)
JOIN mart.dim_date d USING (date_key)
WHERE d.year = 2025
GROUP BY p.category
ORDER BY revenue_brl DESC
LIMIT 5;
```

| category | orders | revenue_brl | margin_pct |
|---|---:|---:|---:|
| electronics | 3.522 | 5.042.638 | 41,1 |
| computers | 1.430 | 3.802.596 | 39,6 |
| fashion | 14.676 | 2.444.972 | 39,6 |
| home | 10.509 | 1.936.824 | 39,7 |
| sports | 6.276 | 1.568.845 | 41,7 |

## Resultados

Medido com [`bench/run.py`](bench/run.py): 1 aquecimento e 3 execuções cronometradas por caso, com os arquivos de origem gerados antes e fora da cronometragem. Banco: PostgreSQL 16 embutido no mesmo laptop (Intel Tiger Lake-H, 6 núcleos / 12 threads, 23,8 GB de RAM, Windows 11). Números brutos: [`results/load_copy_vs_insert.json`](results/load_copy_vs_insert.json), [`results/end_to_end_by_scale.json`](results/end_to_end_by_scale.json).

### COPY contra INSERT na carga bruta

| Método | Escala | Linhas | Mediana | Mín / máx | Linhas por segundo |
|---|---:|---:|---:|---:|---:|
| COPY | 0.1 | 40.867 | 0,73 s | 0,69 / 0,81 s | 56.133 |
| INSERT (executemany) | 0.1 | 40.867 | 2,45 s | 2,04 / 2,53 s | 16.706 |
| COPY | 1 | 394.351 | 8,63 s | 8,41 / 9,61 s | 45.715 |
| INSERT (executemany) | 1 | 394.351 | 23,28 s | 17,50 / 26,09 s | 16.940 |

![COPY vs INSERT](docs/assets/load_copy_vs_insert_rows_per_s.png)

COPY é 2,7x mais rápido na escala 1, mesmo com o psycopg fazendo pipelining dos INSERTs. O pipeline usa COPY por padrão; `--method insert` fica para comparação e para os testes, que verificam que os dois métodos constroem um mart idêntico.

### De ponta a ponta por escala

| Escala | Linhas | Total mediano | Mín / máx | Carga | Transformação | Reconciliação | Pico de RSS |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0.1 | 40.867 | 2,55 s | 2,11 / 2,69 s | 1,07 s | 1,40 s | 0,05 s | 219 MB |
| 1 | 394.351 | 25,24 s | 24,62 / 27,30 s | 10,14 s | 16,70 s | 0,38 s | 245 MB |
| 10 | 3.915.163 | 248,43 s | 240,85 / 276,55 s | 89,52 s | 183,48 s | 3,44 s | 354 MB |

<sub>A divisão por etapas vem da última das três execuções; os totais são medianas.</sub>

![De ponta a ponta por escala](docs/assets/end_to_end_by_scale_median_s.png)

O tempo cresce linearmente com o volume: 10x as linhas leva cerca de 10x o tempo. A carga não foi o gargalo: a transformação em SQL leva cerca de dois terços do tempo (66% na escala 10, 61% na escala 1). Seus upserts ordenam cada tabela raw com `DISTINCT ON` e atualizam todas as linhas em conflito. Perfilar e ajustar isso é o assunto do dia 05 (SQL Performance Lab). A memória do Python fica abaixo de 360 MB com 3,9 milhões de linhas porque o Parquet é lido em lotes de 100 mil linhas.

## Como funciona

**Carga.** Cada part file Parquet é verificado primeiro contra uma lista fixa de colunas. Um arquivo com coluna faltando ou sobrando (o drift de esquema a montante que o shopflow-datagen consegue simular) levanta `SchemaMismatchError` antes de qualquer linha entrar. Lotes de 100 mil linhas são convertidos para CSV em memória pelo PyArrow e enviados para `COPY raw.<table> FROM STDIN`. As linhas anteriores do lote são apagadas na mesma transação, então uma reexecução substitui o lote em vez de acrescentar a ele.

**Transformação.** Cinco upserts em uma transação, com chaves naturais: `dim_date` a partir do intervalo de datas dos pedidos, `dim_customer` e `dim_product` como SCD tipo 1 (uma atualização só toca as linhas cujos atributos mudaram), depois `fact_orders` e `fact_order_items`. Linhas duplicadas na origem colapsam com `DISTINCT ON`, mantendo a carga mais recente. As datas de negócio ficam em horário de Brasília.

**Reconciliação.** Seis checagens comparam raw e mart para o lote: contagens de linhas de pedidos e itens, totais de pedidos e de itens em centavos, e o número de fatos apontando para o cliente ou produto Unknown. A execução só é marcada `success` se todas baterem, e cada checagem fica gravada em `meta.pipeline_runs.checks`.

## Decisões de engenharia

| Decisão | Alternativas | Motivo |
|---|---|---|
| ELT: gravar o raw e transformar em SQL | Transformar em pandas antes de carregar | O banco faz os joins e agregações para os quais foi feito, o raw fica disponível para replays e auditorias, e a lógica vive em SQL versionado. |
| COPY para a carga | INSERT, `executemany`, `to_sql` do pandas | 2,7x o throughput dos INSERTs com pipeline no benchmark acima. |
| Apagar e recarregar o lote em uma transação | Upsert em cada linha raw | O raw é um log do que chegou. Substituir o lote atomicamente torna as reexecuções seguras sem precisar de chave em linhas de origem que podem estar duplicadas. |
| Upserts por chaves naturais no mart | Truncar e reconstruir o mart | Outros lotes já presentes no mart ficam intactos, e reexecutar o mesmo lote é no-op. |
| Chaves substitutas mais um membro Unknown (-1) | Só chaves naturais, ou descartar fatos órfãos | Um item cujo produto está faltando ainda carrega e ainda conta no faturamento; a checagem de reconciliação o relata em vez de escondê-lo. |
| Dinheiro como centavos inteiros | `numeric` ou `float` | Somatórios exatos, e a mesma representação da origem. |
| Offset fixo UTC-3 para datas de negócio | `AT TIME ZONE 'America/Sao_Paulo'` | O Brasil não tem horário de verão desde 2019, então o offset é exato para estes dados. Também funciona em builds do PostgreSQL sem banco de fusos, como o servidor embutido usado nos testes no Windows. |
| PostgreSQL real nos testes | SQLite ou mocks | Upserts, `DISTINCT ON`, colunas identity e COPY se comportam diferente ou não existem em outros bancos. pgserver localmente e um service container no CI mantêm os testes honestos. |

## Testes

13 testes (9 do pipeline, 4 das ferramentas de benchmark compartilhadas), 95% de cobertura, todos os testes do pipeline contra PostgreSQL 16:

| Teste | O que prova |
|---|---|
| executar e reconciliar | todas as tabelas carregam, as contagens batem com o manifesto da origem, a execução fica registrada como sucesso |
| reexecução idempotente | rodar o mesmo lote duas vezes deixa as contagens de raw e mart inalteradas |
| COPY vs INSERT | os dois métodos produzem a mesma contagem de pedidos e os mesmos totais |
| invariantes do esquema estrela | toda data de fato existe em `dim_date`, margem = receita − custo em cada linha, `item_count` bate com o fato de itens, nenhum tempo de entrega negativo, datas em horário de Brasília |
| dados sujos | pedidos duplicados colapsam para um fato cada; produtos órfãos carregam contra o membro Unknown e falham a reconciliação |
| drift de esquema | uma coluna renomeada é rejeitada, nada é carregado, a execução fica registrada como falha |
| reconciliação | apagar uma linha de fato é detectado exatamente pelas duas checagens que deveriam disparar |

O CI roda a suíte em Python 3.11, 3.12 e 3.13 contra um service container PostgreSQL, e depois executa o pipeline duas vezes via `docker compose` para verificar a reexecução.

## Limitações

- A transformação é o gargalo (66% do tempo na escala 10) e ainda não foi ajustada.
- Cada execução é um snapshot completo da origem. Carga incremental com change data capture é o dia 03.
- As dimensões são SCD tipo 1: quando o custo de um produto muda, as margens históricas são recalculadas com o novo custo na próxima carga dessas linhas. Dimensões tipo 2 guardariam histórico.
- Qualidade de dados além de estrutura e reconciliação (nulos, outliers, faixas de valores) é o dia 02.
- Os benchmarks rodaram num PostgreSQL embutido no Windows com configuração padrão, não num servidor ajustado.

## Estrutura do projeto

```
src/ecommerce_data_pipeline/
  sql/schema.sql     DDL de raw, mart e meta, membros Unknown
  sql/transform.sql  upserts do esquema estrela
  sql/checks.sql     consultas de reconciliação
  load.py            loaders COPY e INSERT, contrato de colunas
  pipeline.py        orquestração da execução e log
  cli.py             comando ecom-pipeline
tests/               testes de integração em PostgreSQL
bench/               scripts e harness de benchmark
results/             JSON bruto do benchmark
docs/assets/         gráficos gerados a partir de results/
```

## Parte da série

Este é o dia 01 de [30 Dias de Dados e Engenharia de Software](https://github.com/silvano-moraes-de-souza/30-days-data-eng). Anterior: dia 00, [shopflow-datagen](https://github.com/silvano-moraes-de-souza/shopflow-datagen). Próximo: dia 02, Data Quality Engine.

## Autor

Silvano Moraes de Souza · [GitHub](https://github.com/silvano-moraes-de-souza) · [Portfólio](https://silvanomsouza.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/silvano-moraes-de-souza)
