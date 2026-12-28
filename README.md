# 🔎 Detecção de Fraude em Cartões de Crédito

Projeto de Machine Learning voltado à identificação de transações fraudulentas em cartões de crédito, utilizando algoritmos de classificação, técnicas de balanceamento de dados e métricas específicas para problemas altamente desbalanceados.

O objetivo é desenvolver, comparar e otimizar modelos capazes de identificar fraudes, investigando o equilíbrio entre a detecção de transações suspeitas e a redução de falsos positivos.

---

## 🎯 Objetivo

Desenvolver um modelo de classificação capaz de identificar transações fraudulentas em uma base de dados real, explorando diferentes algoritmos e estratégias de preparação dos dados.

O principal desafio está no desbalanceamento da base: aproximadamente 99,83% das transações são normais, enquanto apenas 0,17% correspondem a fraudes.

Nesse cenário, a acurácia isoladamente não representa uma avaliação confiável do desempenho do modelo.

## 📊 Base de dados

**Fonte:** [Credit Card Fraud Dataset](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv)

A base contém transações de cartões de crédito e apresenta as seguintes variáveis:

| Variável | Descrição |
|---|---|
| Time | Tempo decorrido entre as transações |
| Amount | Valor da transação |
| V1 a V28 | Variáveis transformadas por PCA |
| Class | Variável-alvo: 0 = normal e 1 = fraude |

A base é carregada diretamente pela URL, sem necessidade de armazenar o arquivo CSV no repositório.

## 🛠️ Tecnologias utilizadas

- Python
- Pandas e NumPy
- Matplotlib e Seaborn
- Scikit-learn
- Imbalanced-learn
- XGBoost
- SHAP
- Google Colab
- GitHub

## ⚙️ Etapas do desenvolvimento

O projeto foi estruturado em um pipeline de análise e modelagem:

**1. Exploração dos dados**
- Carregamento e análise inicial do dataset.
- Identificação da distribuição das classes.
- Investigação do desbalanceamento.

**2. Preparação dos dados**
- Transformação logarítmica da variável `Amount`.
- Padronização com StandardScaler.
- Separação entre treino e teste utilizando estratificação.

**3. Treinamento dos modelos**

Foram desenvolvidas e comparadas diferentes abordagens:

- Regressão Logística;
- Random Forest;
- XGBoost;
- Regressão Logística com undersampling;
- Regressão Logística com oversampling;
- Regressão Logística com SMOTE.

**4. Avaliação dos modelos**

Foram utilizadas as seguintes métricas:

- Precisão (Precision);
- Revocação (Recall);
- F1-score;
- ROC-AUC;
- Average Precision;
- Matriz de confusão.

**5. Otimização**

Aplicação de GridSearchCV para busca de hiperparâmetros, utilizando o recall como métrica de seleção.

**6. Explicabilidade**

Utilização de SHAP para investigar a influência das variáveis nas decisões do modelo.

---

## 📈 Resultados e comparação dos modelos

A comparação inicial apresentou os seguintes resultados no conjunto de teste:

| Modelo | Precisão | Recall | F1-score |
|---|---:|---:|---:|
| Random Forest | 95,83% | 74,80% | 84,02% |
| XGBoost | 57,22% | 83,74% | 67,99% |
| Regressão Logística | 6,23% | 88,62% | 11,64% |
| Oversampling + Logistic | 6,24% | 88,62% | 11,65% |
| SMOTE + Logistic | 5,90% | 88,62% | 11,07% |
| Undersampling + Logistic | 4,11% | 90,24% | 7,86% |

### Principais observações

- O Random Forest apresentou a maior precisão e o melhor F1-score da comparação inicial.
- O XGBoost apresentou um equilíbrio intermediário entre precisão e recall.
- As estratégias de balanceamento aumentaram a capacidade de identificação de fraudes da Regressão Logística, mas também elevaram significativamente os falsos positivos.

Os resultados demonstram que aumentar o recall não significa necessariamente melhorar todas as métricas do classificador.

## 🌳 Random Forest otimizado

Após a comparação inicial, foi realizada uma busca de hiperparâmetros com GridSearchCV, priorizando o recall.

O modelo otimizado apresentou:

| Métrica | Resultado |
|---|---:|
| Precisão | 73,72% |
| Recall | 82,11% |
| F1-score | 77,69% |
| Acurácia | 99,92% |

### Matriz de confusão

| Classificação | Quantidade |
|---|---:|
| Verdadeiros negativos | 71.043 |
| Falsos positivos | 36 |
| Falsos negativos | 22 |
| Verdadeiros positivos | 101 |

O modelo identificou corretamente 101 das 123 transações fraudulentas presentes no conjunto de teste.

Isso representa aproximadamente 82,11% de recall para a classe fraude.

Em comparação com o Random Forest inicial, houve aumento no recall, de 74,80% para 82,11%, acompanhado de uma redução na precisão.

Esse comportamento evidencia o trade-off entre identificar mais fraudes e evitar alertas incorretos.

## 🎚️ Limiar de decisão

A avaliação registrada na etapa de análise de limiares utilizou o valor de 0,50.

O limiar determina a partir de qual probabilidade uma transação será classificada como fraude.

A alteração desse parâmetro pode modificar o equilíbrio entre precisão e recall:

- Limiares menores podem aumentar a identificação de fraudes, mas também gerar mais falsos positivos.
- Limiares maiores podem reduzir os falsos positivos, mas deixar passar mais transações fraudulentas.

A escolha deve considerar o impacto operacional de cada tipo de erro.

## 🧠 Explicabilidade com SHAP

O projeto também contempla a utilização da biblioteca SHAP para interpretar o comportamento do modelo.

A análise permite investigar:

- Quais variáveis possuem maior influência nas previsões;
- Como cada variável contribui para uma classificação;
- Quais características influenciam a identificação de uma transação como fraudulenta.

As variáveis V1 a V28 foram transformadas por PCA. Por isso, suas contribuições devem ser interpretadas como componentes transformados, e não como características originais diretamente identificáveis.

## 📝 Conclusão

O desenvolvimento do projeto permitiu explorar diferentes estratégias de classificação e compreender os desafios de trabalhar com bases altamente desbalanceadas.

Os resultados mostraram que a escolha de um modelo deve considerar mais do que sua acurácia.

O Random Forest inicial apresentou o melhor F1-score, enquanto o modelo otimizado, orientado pelo recall, conseguiu identificar uma quantidade maior de fraudes.

A otimização alcançou 82,11% de recall, identificando 101 fraudes e deixando de detectar 22 transações fraudulentas no conjunto de teste.

Entretanto, a redução da precisão demonstra que o aumento da sensibilidade também trouxe um custo em falsos positivos.

Conclui-se que a escolha do classificador depende do objetivo da operação e do equilíbrio desejado entre prevenção de fraudes, segurança das transações e volume de alertas para análise.

## 🚀 Como executar o projeto

1. Acesse o arquivo `deteccao_fraude_cartao.ipynb`.
2. Abra o notebook no Google Colab.
3. Execute as células sequencialmente.
4. Caso necessário, instale as dependências:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn xgboost shap
```

A base de dados será carregada automaticamente por meio do link disponibilizado neste projeto.

## 📁 Estrutura do repositório

```text
deteccao-fraude-cartao/
│
├── deteccao_fraude_cartao.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## 🔮 Possibilidades de evolução

- Explorar novos algoritmos de classificação;
- Testar diferentes limiares de decisão;
- Investigar estratégias para redução de falsos positivos;
- Desenvolver variáveis comportamentais baseadas em sequências temporais;
- Ampliar a busca de hiperparâmetros;
- Avaliar o desempenho em novos conjuntos de dados.

---

**Projeto desenvolvido para fins educacionais e de portfólio, com foco em Ciência de Dados, Machine Learning e detecção de fraudes em transações financeiras.**
