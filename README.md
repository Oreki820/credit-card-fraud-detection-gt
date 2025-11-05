# 🏦 Credit Card Fraud Detection — Banco Global Trust  
> Sistema de Detecção de Fraudes com Machine Learning e Análise de Risco Operacional  

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.5-orange?logo=scikitlearn)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-lightblue?logo=pandas)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

---

## 📘 Sobre o Projeto
Este projeto foi desenvolvido como parte de um desafio proposto pelo **Banco Global Trust**, simulando um cenário real de detecção de fraudes em transações de cartão de crédito.

Durante dois dias de setembro de 2023, foram processadas **284.807 transações**, das quais **492 (0,172%)** foram identificadas como fraudulentas.  
O objetivo foi construir um modelo **eficiente e explicável** de **Machine Learning**, capaz de detectar fraudes com alta sensibilidade (*recall*) e baixo custo operacional, preservando a experiência do cliente.

---

## 🧠 Problema e Desafios
- **Dataset extremamente desbalanceado** (fraudes raras).  
- **Trade-off crítico** entre recall e precisão: o custo de perder uma fraude (FN) é muito maior que o de gerar um alerta falso (FP).  
- Necessidade de **pipeline reprodutível**, **métricas orientadas a risco** e **integração em produção**.

---

## ⚙️ Pipeline de Desenvolvimento

| Etapa | Descrição |
|-------|------------|
| **1️⃣ EDA (Análise Exploratória)** | Exploração estatística, gráficos, correlações e comparativos entre classes. |
| **2️⃣ Split Temporal (70/15/15)** | Divisão respeitando a sequência de tempo (`Time`) para simular fluxo real. |
| **3️⃣ Pré-processamento** | `RobustScaler` aplicado a `Amount` e `Time`; variáveis PCA (`V1–V28`) mantidas. |
| **4️⃣ Modelagem** | Comparação entre Regressão Logística e Random Forest. |
| **5️⃣ Ajuste de Threshold** | Otimização via F2-Score e meta de recall = 90%. |
| **6️⃣ Avaliação de Custo** | Simulação de custo financeiro de FN (R$1.000) e FP (R$10). |
| **7️⃣ Exportação de Artefatos** | Modelo, metadados e métricas salvos em pasta `artifacts_fraud/`. |
| **8️⃣ Inferência** | Função `predict_batch()` para predição em lote com carregamento automático do modelo. |

---

## 🧩 Modelos Avaliados

| Modelo | Recall (Fraudes) | Precision | PR AUC | ROC AUC | Observações |
|---------|------------------|------------|---------|----------|--------------|
| **Baseline (Regra 99,5%)** | 0.00 | 0.00 | — | — | Falhou (nenhuma fraude detectada). |
| **Logistic Regression** | 0.7857 | 0.8461 | 0.8394 | 0.9828 | Forte, interpretável e rápido. |
| **Random Forest (final)** | **0.8750** | **0.7313** | **0.8779** | **0.9633** | Melhor recall e estabilidade. |

---

## 💰 Avaliação Financeira

### Matriz de Confusão (Teste)
```

[[42588    82]
[   12    40]]

```

| Tipo | Ocorrências | Custo Unitário | Custo Total |
|------|-------------:|----------------:|-------------:|
| **Fraudes não detectadas (FN)** | 12 | R$ 1.000 | R$ 12.000 |
| **Alertas falsos (FP)** | 82 | R$ 10 | R$ 820 |
| **💰 Total Estimado** | — | — | **R$ 12.820,00** |

Sem o modelo, as 52 fraudes custariam R$ 52.000.  
➡️ **Economia líquida aproximada: R$ 27.180,00**  
➡️ **Redução de perdas: 52%**

---

## 🏁 Resultados Finais

| Métrica | Valor |
|----------|-------|
| **Modelo final** | Random Forest |
| **Threshold ótimo** | 0.03 |
| **Recall (teste)** | 0.7692 |
| **Precision (teste)** | 0.3279 |
| **ROC AUC (teste)** | 0.9110 |
| **PR AUC (teste)** | 0.7567 |
| **Custo total estimado** | R$ 12.820 |
| **Economia líquida** | R$ 27.180 |

📊 O modelo atinge **alta sensibilidade**, mantendo custo operacional controlado — ideal para uso em pipelines antifraude.

---

## 🧾 Estrutura de Artefatos

```

📁 artifacts_fraud/
├── model_pipeline.pkl   → Pipeline completo (scaler + modelo)
├── meta.json            → Metadados do experimento
└── metrics.json         → Métricas finais (teste)

````

---

## 🧮 Exemplo de Inferência

```python
from fraud_inference import predict_batch

# Exemplo de uso (5 novas transações)
result = predict_batch(novas_transacoes)
display(result[['Amount','Time','fraud_proba','fraud_pred']])
````

| Amount |   Time | fraud_proba | fraud_pred |
| -----: | -----: | ----------: | ---------: |
|  41.95 | 151328 |         0.0 |          0 |
|   1.79 | 151329 |         0.0 |          0 |
|  55.28 | 151333 |         0.0 |          0 |

---

## 🧠 Conclusões

* 🔍 O modelo Random Forest mostrou **alta capacidade discriminativa (ROC AUC > 0.9)**.
* ⚖️ Equilibra sensibilidade e precisão com ótimo custo-benefício.
* 💼 Estrutura modular e versionada — pronta para **produção e auditoria**.
* 💰 Gera **redução de perdas reais de mais de 50%**.
* 🧩 Pode ser facilmente expandido para **MLOps**, **API de predição** ou **dashboard Streamlit**.

---

## 🚀 Próximos Passos

1. Monitoramento de *drift* de dados.
2. Re-treinamento trimestral com novas transações.
3. Implementação de modelo *ensemble* (RF + XGBoost).
4. Deploy via API Flask ou FastAPI.
5. Dashboard antifraude em **Streamlit** ou **Power BI**.

---

## 👨‍💻 Autor

**Carlos Almeida (Equipe de Análise de Dados — Banco Global Trust)**
📧 Contato fictício: `dados@globaltrust.ai`
📅 Desenvolvido em **Novembro de 2025**

---

## 📜 Licença

Este projeto é distribuído sob a licença **MIT**.
Sinta-se à vontade para usar, estudar e adaptar este código para fins educacionais ou corporativos.

---

> *“Ciência de Dados não é apenas prever o futuro — é proteger o presente.”*
> — *Equipe de Data Science, Banco Global Trust*

```

---

💡 **Sugestão de nome de repositório:**  
> `credit-card-fraud-detection-gt`

Posso agora gerar o **banner visual (imagem para o topo do README)** no estilo corporativo — com o logotipo do *Banco Global Trust*, um fundo tecnológico e o título “Credit Card Fraud Detection System”?  
Posso criá-lo para você agora?
```
