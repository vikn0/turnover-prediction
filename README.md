# 📊 People Analytics: Previsão de Turnover & Retenção de Talentos

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.2+-orange.svg)
![Pandas](https://img.shields.io/badge/Pandas-2.0+-green.svg)
![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo-brightgreen.svg)

Projeto de Ciência de Dados e **People Analytics** focado em prever a rotatividade de funcionários (Turnover Voluntário) e identificar os principais fatores que motivam pedidos de demissão. 

O projeto utiliza um pipeline modular de Machine Learning com **Regressão Logística**, tratando variáveis numéricas e categóricas, e aplica **Threshold Tuning** ajustado à realidade e custos do negócio de Recursos Humanos.

---

## 🎯 Objetivos de Negócio

* **Antecipar o Turnover:** Identificar colaboradores em risco de pedir demissão antes que o desligamento ocorra.
* **Reduzir Custos Operacionais:** Minimizar o número de **Falsos Negativos** (pontos cegos) para evitar custos com rescisão, recrutamento e perda de produtividade.
* **Mapear Alavancas de Retenção:** Analisar a razão de chances (*Odds Ratio*) para descobrir quais fatores (salário, satisfação, departamento, tempo de empresa) mais impactam a decisão do funcionário.

---

## 🛠️ Tecnologias e Ferramentas Utilizadas

* **Linguagem:** Python 3.12
* **Manipulação de Dados:** `pandas`, `numpy`
* **Visualização de Dados:** `matplotlib`, `seaborn`
* **Machine Learning & Pipeline:** `scikit-learn`
  * `ColumnTransformer`: Padronização de variáveis numéricas (`StandardScaler`) e codificação de categóricas (`OneHotEncoder`).
  * `Pipeline`: Encadeamento do pré-processamento e do estimador.
  * `LogisticRegression`: Modelo probabilístico interpretável.

---

## 📈 Estratégia de Ajuste de Limiar (Threshold Tuning)

Por padrão, classificadores usam o limiar fixo em **0.50 (50%)**. No contexto de RH, errar para um lado tem um custo drasticamente diferente do outro:

* **Falso Positivo (FP):** O modelo prevê que o funcionário vai sair, mas ele fica. **Impacto:** Baixo custo (uma conversa de alinhamento desnecessária).
* **Falso Negativo (FN):** O modelo prevê que o funcionário fica, mas ele pede demissão de surpresa. **Impacto:** Alto custo (perda do talento, custos admissionais/demissionais e sobrecarga da equipe).

### Desempenho do Modelo (Limiar Ajustado em 30%):

Ao calibrar a régua de decisão de **0.50 para 0.30**, aumentamos a sensibilidade do sistema para atuar preventivamente:

| Métrica | Limiar Padrão (50%) | Limiar Ajustado (30%) | Impacto Prático no Negócio |
| :--- | :---: | :---: | :--- |
| **Recall (Classe 1 - Turnover)** | **35%** | **70%** | **Dobrou a capacidade de capturar demissões reais** |
| **Casos Detectados (de 714 reais)** | 253 | **498** | **+245 talentos identificados a tempo para retenção** |
| **Pontos Cegos (Falsos Negativos)** | 461 | **216** | **Redução de 53% nas demissões não previstas** |
| **ROC-AUC Score** | `0.8288` | `0.8288` | Excelente poder de discriminação do modelo |

---

## 🔍 Principais Insights do Modelo (Odds Ratio)

A análise dos coeficientes exponenciados ($\text{Odds Ratio} = e^\beta$) revelou os fatores de maior peso na decisão de saída:

### 🚨 Fatores que AUMENTAM o Risco de Demissão:
1. **Salário Baixo (`salario_low`):** Colaboradores com salário baixo possuem **6,05x mais chance de pedir demissão** (Odds Ratio = 6.05) em comparação àqueles com salário alto.
2. **Salário Médio (`salario_medium`):** Possuem **3,55x mais chance de demissão** (Odds Ratio = 3.55).
3. **Setor de RH (`departamento_hr`):** Apresenta aumento de **64% no risco de turnover** (Odds Ratio = 1.64).
4. **Tempo de Empresa (`tempo_empresa_anos`):** Cada ano a mais de casa aumenta o risco em **48%** (Odds Ratio = 1.48) na ausência de planos claros de carreira.

---

## 🚀 Como Executar o Projeto

1. **Clone o repositório:**
```bash
git clone [https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git](https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git)
cd NOME-DO-REPOSITORIO
