# 📘 Projeto: Reconhecimento de Atividades Humanas (UCI HAR)

Este projeto utiliza o dataset **Human Activity Recognition Using Smartphones** da UCI Machine Learning Repository para treinar e avaliar modelos de **Árvore de Decisão** com e sem redução de dimensionalidade via **PCA (Principal Component Analysis)**.

---

## 🚀 Objetivos
- Treinar uma árvore de decisão com **todas as 561 variáveis originais**.
- Aplicar **PCA** para reduzir dimensionalidade e comparar desempenho.
- Avaliar **acurácia** em treino e teste.
- Medir **tempo de processamento** em diferentes cenários.

---

## 📂 Estrutura dos Experimentos

### 1. Árvore de decisão com todas as variáveis
- Modelo: `DecisionTreeClassifier(ccp_alpha=0.001)`
- Avaliação: acurácia em treino e teste + tempo de processamento.

### 2. Árvore de decisão com PCA
- Redução de dimensionalidade usando PCA.
- Testes com diferentes números de componentes principais: `[1, 2, 5, 10, 50]`.
- Comparação de acurácia e tempo de processamento.

---

## 📊 Resultados Obtidos

### Teste com 1 componente PCA
- **Acurácia Treino:** 0.500  
- **Acurácia Teste:** 0.457  
- **Tempo:** ~0.31s  

### Testando diferentes números de componentes
| Componentes | Acurácia Treino | Acurácia Teste | Tempo (s) |
|-------------|-----------------|----------------|-----------|
| 1           | 0.500           | 0.457          | 0.30      |
| 2           | 0.613           | 0.585          | 0.29      |
| 5           | 0.846           | 0.789          | 0.31      |
| 10          | 0.893           | 0.824          | 0.42      |
| 50          | 0.919           | 0.823          | 1.11      |

---

## ✅ Conclusões
- **Acurácia**: aumenta conforme usamos mais componentes, estabilizando em torno de 10–50 componentes.  
- **Tempo de processamento**: cresce com o número de componentes, mas continua menor do que usar todas as 561 variáveis originais.  
- **Trade-off**: usar entre **10 e 50 componentes** oferece bom equilíbrio entre desempenho e custo computacional.  

---

## ⚙️ Tecnologias
- Python 3  
- Pandas  
- Scikit-learn  
- NumPy  

---

## 📌 Fonte dos dados
Dataset disponível em:  
[Human Activity Recognition Using Smartphones - UCI Repository](https://archive.ics.uci.edu/dataset/240/human+activity+recognition+using+smartphones)
