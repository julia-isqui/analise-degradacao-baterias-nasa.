# Análise de Degradação de Baterias de Lítio (NASA) | Previsão de Vida Útil e Power BI

Projeto de análise exploratória, modelagem preditiva de capacidade/vida útil (**SoH** e **RUL**) e preparação de dados para visualização executiva no **Power BI**, utilizando dados reais de envelhecimento de células de íons de lítio da **NASA Prognostics Center of Excellence (PCoE)**.

---

## Objetivo
Investigar como a capacidade das baterias se degrada ao longo dos ciclos de carga e descarga, identificar quando cada célula atinge limites críticos de saúde (**80%** e **70%** da capacidade nominal de **2,0 Ah**) e avaliar uma baseline de **Regressão Linear** com divisão temporal (80/20) para projeção de capacidade futura.

---

## Dados Utilizados
- **Fonte:** NASA PCoE Li-ion Battery Aging Dataset (versão consolidada em CSV via [`otwin-core/otwin-hybrid`](https://github.com/otwin-core/otwin-hybrid/blob/main/data/battery_soh.csv)).
- **Células analisadas:** `B0005`, `B0006`, `B0007` e `B0018`.
- **Volume:** `636` registros (`0` valores nulos), até `168` ciclos.
- **Critérios de referência:**
  - **Capacidade nominal:** `2.0 Ah` (`100%`)
  - **Alerta de degradação (80% SoH):** `1.6 Ah`
  - **Fim de vida útil — EOL (70% SoH):** `1.4 Ah`

> **Nota metodológica:** o CSV original já traz a coluna `SoH` (renomeada para `soh_inicial`) normalizada pelo 1º ciclo de cada célula. No notebook, também foi criado `soh_nominal_pct` comparando com a especificação nominal de `2.0 Ah`.

---

## Principais Resultados

| Bateria | Capacidade Final (Ah) | Perda Média (Ah/ciclo) | Ciclo 80% (`1.6 Ah`) | EOL Real (`1.4 Ah`) | Previsão Ciclo 200 (Ah) | MAE Teste (Ah) | RMSE Teste (Ah) |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **B0005** | 1.325 | 0.00318 | 75 | 125 | 1.097 | 0.0309 | 0.0388 |
| **B0006** | 1.186 | 0.00509 | 63 | 109 | 0.888 | 0.0819 | 0.0832 |
| **B0007** | 1.432 | 0.00275 | 86 | Não atingiu | 1.234 | 0.0365 | 0.0405 |
| **B0018** | 1.341 | 0.00392 | 45 | 97 | 0.919 | 0.0948 | 0.0974 |

### Principais Insights
- **Degradação mais acelerada:** `B0006` apresentou a maior taxa média de perda (`0.00509 Ah/ciclo`) e a menor capacidade final (`1.186 Ah`).
- **Maior durabilidade:** `B0007` perdeu apenas `0.00275 Ah/ciclo` e encerrou o período acima do limite de EOL (`1.432 Ah`).
- **Média até 80% de SoH (`1.6 Ah`):** **`67,2` ciclos** (com a `B0018` cruzando mais cedo, no ciclo `45`).
- **Comportamento do modelo:** a regressão linear capturou bem a tendência de `B0005` (`MAE: 0.0309 Ah`) e `B0007` (`MAE: 0.0365 Ah`). Já `B0006` e `B0018` tiveram erros maiores (`0.0819` e `0.0948 Ah`), evidenciando comportamento não linear e picos temporários de recuperação de capacidade.

---

## Visualizações

### Degradação da Capacidade por Ciclo
<img src="images/degradacao_baterias.png" alt="Degradação das baterias" width="100%">



### Real vs. Previsão Linear (Split Temporal 80/20)
<img src="images/previsao_real_vs_modelo.png" alt="Real vs. Previsão" width="100%">


---


## Estrutura do Repositório

```text
analise-degradacao-baterias-nasa./
├── data/
│   ├── baterias_historico_powerbi.csv   # Tabela fato: histórico + previsões + RUL por ciclo
│   └── baterias_resumo_powerbi.csv      # Tabela resumo: KPIs, EOL real/previsto e métricas
├── images/
│   ├── degradacao_baterias.png
│   └── previsao_real_vs_modelo.png
├── notebooks/
│   └── analise_degradacao_baterias.ipynb
├── powerbi/
│   └── dashboard_baterias.pbix          # Em construção / dashboard interativo
└── README.md
```
