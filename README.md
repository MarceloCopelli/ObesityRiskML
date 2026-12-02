# Previsão de Risco de Obesidade (Kaggle)

## Descrição do Projeto
Análise e modelagem para prever níveis de obesidade usando algoritmos de Classificação (Regressão Logística, Random Forest, MLP e Voting Classifier Ensemble).

## Obtenção de Dados
Os dados não estão incluídos neste repositório. Para executá-lo, você deve:
1. Acessar a competição do Kaggle: '[Multi-Class Prediction of Obesity Risk](https://www.kaggle.com/competitions/playground-series-s4e2)'
2. Baixar os arquivos 'train.csv' e 'test.csv' na aba "data".
3. Salvá-los na raiz do projeto antes da execução.

## Instalação e Dependências
Certifique-se de ter o Python instalado e execute o comando abaixo no terminal para instalar as bibliotecas necessárias:

```bash
pip install -r requirements.txt
```

## Ordem de execução
Execute o script ou notebook principal na seguinte sequência:

1. Carregamento dos dados('train.csv', 'test.csv') e da EDA inicial.
2. Visualização gráfica e distribuições ('plt.show()').
3. Engenharia de atributos (Cálculo de BMI/IMC e mapeamentos).
4. Pré-processamento com ColumnTransformer (Escalar e Encoding).
5. Treinamento do Baseline (DummyClassifier).
6. Otimização e Treinamento de Modelos (Logistic Regression, Random Forest, MLP).
7. Ensemble (VotingClassifier) para as predições finais.
8. Geração das submissões e análise comparativa dos resultados.
