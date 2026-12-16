# Análise de Degradação de Baterias de Lítio com Python | NASA

Análise de 4 baterias de lítio 18650 da NASA, cicladas até o fim de vida, para entender como a capacidade se perde a cada ciclo e prever a vida útil restante.

**Stack:** Python, pandas, matplotlib, seaborn, scikit-learn, Power BI
**Dataset:** NASA Ames Prognostics Center - Li-ion Battery Aging Dataset (B0005, B0006, B0007, B0018)
**Feito no:** Google Colab

---

## 🎯 Problema

Baterias de lítio perdem capacidade a cada ciclo de carga e descarga. A NASA considera fim de vida quando a bateria chega a 70% da capacidade nominal, ou seja, de 2.0 Ah para 1.4 Ah.

Pergunta do projeto: **Qual bateria degrada mais rápido e em quantos ciclos ela chega no fim de vida?**

---

## 📊 O que eu fiz

1.  Carreguei os dados de capacidade por ciclo das 4 baterias no Colab
2.  Calculei o SoH (State of Health) = Capacidade Atual / 2.0 Ah * 100
3.  Plotei a curva de degradação de cada bateria
4.  Identifiquei em qual ciclo cada bateria cruzou 1.4 Ah (70%)
5.  Treinei um modelo de Regressão Linear com os primeiros 80% dos dados para prever os 20% finais

---

## 📈 Resultados

### Degradação da Capacidade por Ciclo

![Degradação da Capacidade por Ciclo](images/degradacao_baterias.png)

Dá pra ver que as 4 baterias começam em ~2.0 Ah e caem, mas não no mesmo ritmo. A B0005 foi a que degradou mais rápido.

### Real x Previsão Linear (Split Temporal 80/20)

![Real x Previsão Linear](images/previsao_real_vs_modelo.png)

O modelo linear consegue acompanhar a tendência de queda, mas não captura as oscilações reais da bateria. Isso mostra que a degradação não é 100% linear.

---

## 💡 Principais Insights

* **B0005:** Atingiu o fim de vida primeiro, mostrando a maior perda média por ciclo.
* **B0018:** Foi a bateria mais durável entre as 4 analisadas.
* **Padrão:** Todas perdem capacidade de forma contínua, mas a velocidade da perda muda ao longo dos ciclos.
* **Limitação do modelo:** A Regressão Linear é um bom baseline, mas um modelo não-linear (como Random Forest) tende a prever melhor a degradação real.

---

## 🛠️ Como rodar

1.  Abra o notebook no Google Colab
2.  Rode as células em ordem
3.  Os gráficos são gerados automaticamente

**Dataset usado:** Versão limpa do dataset da NASA em CSV.

---

## 📚 Referência

Saha, B. & Goebel, K. (2007). *Battery Data Set.* NASA Ames Prognostics Data Repository, NASA Ames Research Center, Moffett Field, CA.
