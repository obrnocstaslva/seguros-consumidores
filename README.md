# Expansão do Seguro de Vida vs. Reclamações de Consumidores no Brasil (2025 - 2026).

Análise de dados para identificar os principais padrões, canais e motivos de cancelamento de apólices de Seguro de Vida Individual, apoiando ações preventivas de retenção.

## Objetivo

Entender a evolução mensal do churn, o tempo de permanência até o cancelamento, as diferenças entre canais de venda e o peso dos cancelamentos voluntários versus inadimplência nos últimos 12 meses.

## Estrutura do Projeto

```text
seguros-consumidores/
├── README.md                                   # Visão geral do projeto
├── docs/
│   ├── 01_alinhamento.pdf                      # Escopo, perguntas, métricas e acordos
│   ├── 02extracao.pdf                          # Fontes, JOINs, LGPD e extração inicial
│   ├── 03_modelo_eda_limpeza.docx              # Diagnóstico de qualidade e regras de limpeza
│   ├── 04_modelo_analise_visualizacao.docx     # Achados, rascunhos visuais e limitações
│   └── 05_modelo_validacao_comunicacao.docx	# Validação, resumo executivo e fechamento
├── sql/
│   └── 01_extracao_inicial.sql                 # Query de extração das bases
├── notebooks/
│   ├── 02_eda_limpeza.ipynb                    # EDA, tratamento e geração da base limpa
│   └── 03_analise_rascunhos.ipynb              # Métricas, cruzamentos e gráficos iniciais
└── data/
    └── base_analitica_limpa.parquet            # Base tratada (anonimizada, sem dados sensíveis)

```

## Principais Premissas e Limitações

* **Período analisado:** `01/12/2025` a `30/11/2026`.
* **Exclusões:** contas de teste, apólices canceladas no prazo legal de arrependimento (7 dias) e encerramentos por sinistro.
* **Privacidade (LGPD):** dados identificáveis foram removidos da extração.
* **Limitações:** parte dos registros de cancelamento possui motivo `"Não informado"` e há variação de coleta em `08/2026` (detalhada em `docs/05_validacao_comunicacao.docx`).

## Como Reproduzir

1. Execute `sql/01_extracao_inicial.sql` no ambiente de banco/DW para obter o recorte base.
2. Rode `notebooks/02_eda_limpeza.ipynb` para aplicar as regras de limpeza e gerar `data/base_analitica_limpa.parquet`.
3. Rode `notebooks/03_analise_rascunhos.ipynb` para reproduzir as métricas e visualizações.
