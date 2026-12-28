# Detecção de fraude em transações de cartão de crédito

Projeto de classificação para identificar transações fraudulentas em uma base altamente desbalanceada. O objetivo é estudar o pipeline completo, desde a exploração dos dados até a avaliação e explicação dos modelos.

## Base de dados

- **Fonte:** https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv
- O notebook lê a base diretamente da URL; o CSV não precisa ser incluído no repositório.
- `Class`: variável-alvo (1 = fraude; 0 = transação normal).
- `Time`: tempo decorrido desde a primeira transação da base.
- `Amount`: valor da transação.
- `V1` a `V28`: variáveis transformadas por PCA para proteção da privacidade.

## Problema e avaliação

A classe fraude é muito rara. Por isso, acurácia isolada não é suficiente: um modelo pode acertar quase todas as transações simplesmente prevendo a classe majoritária. O projeto prioriza **recall, precisão e F1 da classe fraude**, além de Average Precision e ROC-AUC.

- **Recall:** proporção das fraudes reais identificadas.
- **Precisão:** proporção dos alertas de fraude que são fraudes reais.
- **F1:** média harmônica entre precisão e recall.
- **Average Precision:** resume a curva precisão-recall e ajuda a avaliar classificadores em bases desbalanceadas.

## Como executar

1. Abra `deteccao_fraude_cartao.ipynb` no Google Colab ou Jupyter.
2. Execute as células em ordem.
3. Se necessário, instale as dependências com:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn xgboost shap
   ```

4. A base será carregada diretamente pela URL definida no notebook.

## Etapas do projeto

1. Exploração da base e análise do desbalanceamento.
2. Transformação `log1p` para `Amount` e padronização de `Time` e `Amount`.
3. Separação estratificada entre treino e teste.
4. Treinamento de regressão logística e Random Forest; XGBoost como alternativa opcional.
5. Comparação de undersampling, oversampling aleatório e SMOTE.
6. Avaliação por matriz de confusão, relatório de classificação, ROC e precisão-recall.
7. Ajuste do limiar de decisão e busca compacta de hiperparâmetros orientada por recall.
8. Análise de importância por permutação e explicabilidade com SHAP.

## Resultados

Os resultados e gráficos são gerados durante a execução do notebook. Preencha a seção de conclusões do próprio notebook com os valores efetivamente observados. Não há métricas pré-preenchidas porque elas devem corresponder à execução realizada.

## Decisões e cuidados metodológicos

- A divisão treino/teste é estratificada para preservar a proporção de fraudes.
- As técnicas de reamostragem são aplicadas dentro do pipeline, somente nos dados de treino, evitando vazamento para o teste.
- O limiar 0,30 é apresentado como experimento, não como valor universalmente correto.
- A escolha final deve considerar o equilíbrio entre fraudes não detectadas e falsos alertas.
- `V1` a `V28` são componentes PCA e não devem ser interpretadas como variáveis de negócio originais.

## Estrutura

```text
deteccao-fraude-cartao/
├── deteccao_fraude_cartao.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Próximos passos

- Testar outras grades de hiperparâmetros e validação cruzada.
- Avaliar diferentes limiares de acordo com custos de falso positivo e falso negativo.
- Criar variáveis comportamentais temporais, se houver dados adequados.
- Comparar outros classificadores e documentar as decisões.

