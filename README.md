# Athena: motor DuckDB (preview) vs. engine v3 — custo, tempo e resultados

Benchmark que compara, na mesma conta e sobre as **mesmas tabelas do Glue Data Catalog**, o novo motor **DuckDB** do Amazon Athena (em preview) com o **Athena engine version 3** (Trino).

Tudo está no notebook [`athena_duckdb_custo.ipynb`](athena_duckdb_custo.ipynb).

## O que o notebook faz

1. Gera um modelo estrela sintético em Parquet: `clientes` (100 mil), `produtos` (5 mil) e `pedidos` (**30 milhões**, particionada por mês em 24 partições, ~351 MB).
2. Sobe os dados para o S3 e registra as tabelas no Glue.
3. Cria dois workgroups (`wg-duckdb-teste` e `wg-v3-teste`).
4. Roda **9 consultas analíticas**, 3 vezes em cada motor, cada uma no dialeto do motor (`QUALIFY`, `PIVOT`, `GROUP BY ALL` e `quantile_cont` no DuckDB; equivalentes Trino no v3).
5. Valida os resultados: v3 × DuckDB × referência local com o pacote `duckdb`.
6. Lê o consumo real de DPU (`DpuConsumedInMillis`) e calcula o custo de cada consulta e a projeção para 1 milhão de execuções.
7. Gera gráficos de custo, tempo, dados lidos e DPU.

| Consulta | O que exercita |
|---|---|
| `lookup_cliente` | consulta pequena com partição + filtro (agentes, dashboards) |
| `receita_categoria_estado` | join de 3 tabelas + agregação |
| `top3_produtos_categoria` | ranking com função de janela |
| `coorte_retencao` | CTEs, primeira compra, retenção mensal |
| `media_movel_mensal` | janela com frame (média móvel) e acumulado |
| `percentis_ticket` | percentis por segmento |
| `pivot_estado_ano` | `PIVOT` × agregação condicional |
| `clientes_inativos` | anti-join com `NOT EXISTS` |
| `varredura_completa` | leitura da tabela inteira |

## Modelo de custo usado

- **v3:** `max(bytes lidos, 10 MB) × US$ 5/TB`
- **DuckDB:** `DpuConsumedInMillis ÷ 3.600.000 × US$ 0,35/DPU-hora` (DPU real, lido das estatísticas da consulta)

> Preços divulgados no lançamento do preview. Confira a página de preços do Athena; o valor oficial aparece no Cost Explorer.

## Resultados (us-east-1, 30 M pedidos, 3 repetições)

**Validação:** as 9 consultas retornaram resultados idênticos nos dois motores e na referência local ✅

| Consulta | DuckDB (US$/1M exec.) | v3 (US$/1M exec.) | Mais barato | Economia | Tempo mediano DuckDB | Tempo mediano v3 |
|---|---:|---:|---|---:|---:|---:|
| `varredura_completa` | 87 | 984 | DuckDB | **91%** | 2,0 s | 3,4 s |
| `coorte_retencao` | 94 | 898 | DuckDB | **90%** | 1,9 s | 2,0 s |
| `pivot_estado_ano` | 98 | 759 | DuckDB | **87%** | 2,1 s | 2,6 s |
| `top3_produtos_categoria` | 91 | 534 | DuckDB | **83%** | 2,1 s | 2,4 s |
| `percentis_ticket` | 124 | 673 | DuckDB | **82%** | 2,7 s | 4,1 s |
| `media_movel_mensal` | 67 | 308 | DuckDB | **78%** | 1,5 s | 1,4 s |
| `receita_categoria_estado` | 199 | 508 | DuckDB | **61%** | 3,8 s | 3,1 s |
| `clientes_inativos` | 132 | 208 | DuckDB | **37%** | 1,9 s | 1,7 s |
| `lookup_cliente` | 97 | 77 | v3 | 21% | 1,7 s | 1,4 s |
| **Total (9 consultas)** | **~991** | **~4.949** | DuckDB | **~80%** | | |

Custo real da rodada inteira (54 execuções): **v3 US$ 0,0148 × DuckDB US$ 0,0030**.

### Principais conclusões

- **DuckDB foi mais barato em 8 de 9 consultas**, com economia de até **91%** na varredura completa e **~80% no total**.
- Todas as consultas DuckDB rodaram em **1 DPU** (pico), com uso médio de ~0,52 DPU. Para empatar com o v3, o DuckDB precisaria usar de 1,3 a 5,6 DPU, dependendo da consulta.
- Quanto **mais dados a consulta lê**, maior a vantagem do DuckDB: o v3 cobra por byte; o DuckDB, por tempo de processamento.
- A exceção foi o `lookup_cliente`: com a partição bem filtrada, o v3 lê pouco (paga o mínimo de 10 MB) e sai ~21% mais barato.
- Em tempo, os dois motores ficaram próximos (1,4 s a 4 s). O DuckDB foi mais rápido em percentis (2,7 s × 4,1 s) e na varredura completa (2,0 s × 3,4 s).
- Os resultados foram **idênticos**, inclusive nos percentis.

## Como rodar

```bash
pip install boto3 pandas numpy pyarrow duckdb matplotlib
```

1. Configure credenciais AWS com permissão em Athena, Glue, S3 e STS.
2. Ajuste `REGION`, `N_PEDIDOS` e `REPEAT` na seção **1. Configuração**.
3. Rode o notebook de cima para baixo. A seção 9b espera alguns minutos até o Athena publicar o DPU das consultas DuckDB.
4. Rode a seção **13. Limpeza** ao final para apagar tabelas, banco do Glue e dados de teste.

> ⚠️ Roda na AWS de verdade e gera custo (centavos na escala padrão). Durante o preview, o motor DuckDB não suporta tabelas governadas pelo **Lake Formation**.

## Limitações

- Dados sintéticos e uma única região (us-east-1).
- Apenas 3 repetições por consulta; tempos sujeitos a variação de fila e cold start.
- Preços do preview podem mudar.
