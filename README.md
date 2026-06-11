# Módulo 30 - Técnicas de Avaliação de Modelos e Hiperparâmetros

## 📖 Sobre o Módulo

Este repositório contém os estudos, exercícios e anotações do **Módulo 30** do curso de **Cientista de Dados da EBAC**.

Neste módulo foram abordados conceitos fundamentais para avaliação de modelos de Machine Learning, métricas de classificação e técnicas de otimização de hiperparâmetros.

---

## 🎯 Objetivos de Aprendizagem

- Entender as principais métricas de avaliação de modelos de classificação.
- Interpretar matrizes de confusão.
- Compreender Precisão, Recall, F1 Score e Acurácia.
- Analisar Curvas ROC e AUC.
- Aprender o conceito de hiperparâmetros.
- Comparar técnicas de busca de hiperparâmetros.

---

## 📚 Conceitos Estudados

### Acurácia (Accuracy)

A acurácia representa a proporção de previsões corretas realizadas pelo modelo em relação ao total de previsões.

**Fórmula:**

```text
Acurácia = Previsões Corretas / Total de Previsões
```

---

### Precisão (Precision)

A precisão mede quantas previsões positivas realizadas pelo modelo realmente eram positivas.

**Fórmula:**

```text
Precisão = VP / (VP + FP)
```

Onde:

- VP = Verdadeiros Positivos
- FP = Falsos Positivos

---

### Recall (Sensibilidade)

O recall mede a capacidade do modelo em identificar corretamente os exemplos positivos.

**Fórmula:**

```text
Recall = VP / (VP + FN)
```

Onde:

- VP = Verdadeiros Positivos
- FN = Falsos Negativos

---

### F1 Score

O F1 Score combina Precisão e Recall em uma única métrica.

É especialmente útil quando existe desequilíbrio entre classes.

**Fórmula:**

```text
F1 = 2 × (Precisão × Recall) / (Precisão + Recall)
```

---

### Curva ROC

A Curva ROC (Receiver Operating Characteristic) demonstra a relação entre:

- Taxa de Verdadeiros Positivos (TPR)
- Taxa de Falsos Positivos (FPR)

Ela permite avaliar o desempenho de modelos de classificação binária em diferentes limiares de decisão.

---

### AUC (Area Under the Curve)

A AUC representa a área sob a Curva ROC.

Quanto mais próximo de 1.0, melhor o modelo consegue distinguir entre as classes.

Interpretação geral:

| AUC | Qualidade |
|------|------------|
| 0.50 | Aleatória |
| 0.60 - 0.70 | Fraca |
| 0.70 - 0.80 | Aceitável |
| 0.80 - 0.90 | Boa |
| 0.90 - 1.00 | Excelente |

---

## ⚙️ Hiperparâmetros

Hiperparâmetros são configurações definidas pelo usuário antes do treinamento do modelo.

Eles controlam como o algoritmo aprende os padrões presentes nos dados.

### Exemplos

- Número de árvores (Random Forest)
- Profundidade máxima da árvore
- Taxa de aprendizado (Learning Rate)
- Número de vizinhos (KNN)
- Valor de C (Regressão Logística)

---

## 🔍 Técnicas de Busca de Hiperparâmetros

### Grid Search

O Grid Search testa todas as combinações possíveis dos hiperparâmetros definidos.

#### Vantagens

- Busca exaustiva.
- Maior chance de encontrar a melhor combinação.

#### Desvantagens

- Alto custo computacional.
- Escala mal com muitos parâmetros.

---

### Random Search

O Random Search testa combinações aleatórias dentro do espaço de busca definido.

#### Vantagens

- Mais rápido.
- Menor custo computacional.
- Pode encontrar resultados semelhantes ao Grid Search.

#### Desvantagens

- Não garante testar todas as combinações.

---

## 📝 Questionário do Módulo

### Pergunta 1

**O que é Acurácia?**

✅ Resposta correta:

> A proporção de previsões corretas entre o total de previsões.

---

### Pergunta 2

**Qual métrica é mais apropriada para avaliar um modelo de classificação quando a classe positiva é rara?**

✅ Resposta correta:

> F1 Score

---

### Pergunta 3

**O que é a Curva ROC?**

✅ Resposta correta:

> Uma curva que mostra a taxa de verdadeiros positivos versus a taxa de falsos positivos.

---

### Pergunta 4

**Como é calculada a Precisão?**

✅ Resposta correta:

```text
Verdadeiros Positivos / (Verdadeiros Positivos + Falsos Positivos)
```

---

### Pergunta 5

**Qual métrica combina Precisão e Recall em um único valor?**

✅ Resposta correta:

> F1 Score

---

### Pergunta 6

**O que são hiperparâmetros em modelos de Machine Learning?**

✅ Resposta correta:

> Parâmetros definidos pelo usuário que controlam o processo de treinamento.

---

### Pergunta 7

**Qual é a principal diferença entre Grid Search e Random Search?**

✅ Resposta correta:

> Grid Search testa todas as combinações possíveis de hiperparâmetros, enquanto Random Search testa uma amostra aleatória dessas combinações.

---

### Pergunta 8

**Qual métrica é frequentemente usada em conjunto com a Curva ROC para avaliar o desempenho de um modelo de classificação binária?**

✅ Resposta correta:

> AUC (Area Under the Curve)
