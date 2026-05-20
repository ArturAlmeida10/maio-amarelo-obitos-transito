# Maio Amarelo — Mortes no Trânsito no Brasil

Análises e gráficos sobre óbitos por acidentes de transporte (CID-10 **V01–V89**)
no Brasil entre **2000 e 2024**, usando dados do **SIM/DATASUS** e do **IBGE**.

Projeto desenvolvido em **R** com foco em `dplyr` + `ggplot2` e caminhos
gerenciados por `here::here()`.

## Estrutura

```
maio_amarelo_mortes_transito/
├── dados/
│   ├── brutos/                   # SIM (parquet por ano) + lookup UFs + pop UF anual
│   └── processados/              # bases agregadas + base_completa
├── outputs/
│   ├── figuras/                  # PNGs dos gráficos
│   └── tabelas/                  # CSVs auxiliares
├── scripts/
│   ├── 00_setup.R                # pacotes, paleta, dirs (sem tema — definido em cada script)
│   ├── 01_download_sim.R         # SIM-DO 2000–2024 via microdatasus
│   ├── 02_download_pop.R         # SIDRA tabela 7358 (projeção IBGE) via sidrar
│   ├── 03_limpeza.R              # consolidação e cálculos de taxa
│   ├── 04_graficos_nacionais.R   # gráficos 1, 2, 7
│   ├── 05_graficos_uf.R          # gráficos 3 (mapa) e 4 (facet)
│   ├── 09_boxplot_sazonalidade.R # boxplot mensal
│   └── 10_calendario_2024.R      # heatmap dia × mês de 2024
└── projeto.Rproj
```

## Como rodar

Abra o `projeto.Rproj` no RStudio e execute na ordem:

```r
source("scripts/01_download_sim.R")     # ~20–60 min (cacheado por ano)
source("scripts/02_download_pop.R")     # ~30 s
source("scripts/03_limpeza.R")          # ~1 min
source("scripts/04_graficos_nacionais.R")
source("scripts/05_graficos_uf.R")
source("scripts/09_boxplot_sazonalidade.R")
source("scripts/10_calendario_2024.R")
```

O `00_setup.R` é carregado automaticamente por cada script.

## Gráficos gerados

| # | Arquivo | Descrição |
|---|---------|-----------|
| 1 | `01_mortes_nacionais.png` | Linha — mortes totais no Brasil (2000–2024) |
| 2 | `02_taxa_nacional_100k.png` | Linha — taxa por 100 mil hab. |
| 3 | `03_mapa_uf_taxa.png` | Mapa coroplético por UF, ano mais recente |
| 4 | `04_facet_uf_taxa.png` | Painel — evolução por UF |
| 7 | `07_heatmap_sazonalidade.png` | Heatmap mês × ano |
| 9 | `09_boxplot_sazonalidade.png` | Boxplot mensal (distribuição entre anos) |
| 10 | `10_calendario_2024.png` | Calendário diário (dia × mês) para 2024 |

## Base de dados final

Após rodar `03_limpeza.R`, ficam disponíveis em `dados/processados/`:

- **`base_completa.parquet`** / **`base_completa.csv`** — granular por
  `ano × mês × UF`, com óbitos e população da UF naquele ano (~7.778 linhas).
- `mortes_br_ano.parquet` — agregado nacional anual.
- `mortes_uf_ano.parquet` — agregado por UF e ano.
- `mortes_br_ano_mes.parquet` — agregado nacional mensal.

## Notas metodológicas

- **Mortes**: óbitos com causa básica CID-10 entre **V01 e V89** — acidentes
  de **transporte terrestre** (pedestres, ciclistas, motociclistas, ocupantes
  de auto/caminhonete/caminhão/ônibus, trens, veículos especiais e não
  especificados). Exclui V90–V97 (aquático e aéreo) e V98–V99 (não
  classificados). Bate exatamente com a metodologia do **ONSV**:
  34.881 mortes em 2023 e 37.150 em 2024.
- **Local**: município de **ocorrência** do óbito (não residência).
- **População**: **SIDRA tabela 7358** — Projeção da população do Brasil e
  UFs, IBGE (revisão 2018). Cobre 2000–2060 em série única e metodologia
  uniforme.
  - ⚠️ É uma **projeção pré-Censo 2022**: os valores para 2022–2024 são
    extrapolações da metodologia antiga e superestimam a população real
    (~5%, já que o Censo apurou ~203 M em vez dos ~213 M projetados).
    A taxa por 100 mil hab. nesses anos fica, portanto, **levemente
    subestimada**.
- **Análises municipais**: removidas — só Brasil e UF.
- **Acidentes não-fatais**: fora do escopo (não há base nacional unificada).

## Fontes

- [SIM/DATASUS](https://opendatasus.saude.gov.br/dataset/sim) — Sistema de
  Informações sobre Mortalidade.
- [SIDRA / tabela 7358](https://sidra.ibge.gov.br/tabela/7358) —
  Projeção da população do Brasil e UFs.
- [geobr](https://github.com/ipeaGIT/geobr) — shapefiles oficiais.
