# Previsão de Risco de Obesidade (Kaggle)

## Descrição do Projeto
Análise e modelagem para prever níveis de obesidade usando algoritmos de Classificação (Regressão Logística, Random Forest, MLP e Voting Classifier Ensemble).

## Clonando o Repositório
```bash
git clone https://github.com/MarceloCopelli/ObesityRiskML.git
cd ObesityRiskML
```

## Obtenção de Dados
Os dados não estão incluídos neste repositório. Para executá-lo, você deve:
1. Acessar a competição do Kaggle: [Multi-Class Prediction of Obesity Risk](https://www.kaggle.com/competitions/playground-series-s4e2)
2. Baixar os arquivos `train.csv` e `test.csv` na aba "Data".
3. Salvá-los na raiz do projeto antes da execução.

## Ambiente e Dependências
Este projeto foi desenvolvido e testado com **Python 3.12**. Ao abrir o notebook (`ObesityRiskML.ipynb`), selecione o kernel do Python 3.12.

Recomenda-se criar um ambiente virtual com essa versão:

```bash
python3.12 -m venv .venv
source .venv/bin/activate      # Linux/macOS
.venv\Scripts\activate         # Windows
```

Em seguida, instale as bibliotecas necessárias:

```bash
pip install -r requirements.txt
```

## Ordem de Execução
Execute o script ou notebook principal na seguinte sequência:

1. Carregamento dos dados (`train.csv`, `test.csv`) e da EDA inicial.
2. Visualização gráfica e distribuições (`plt.show()`).
3. Engenharia de atributos (cálculo de BMI/IMC e mapeamentos).
4. Pré-processamento com `ColumnTransformer` (escala e encoding).
5. Treinamento do Baseline (`DummyClassifier`).
6. Otimização e treinamento de modelos (Logistic Regression, Random Forest, MLP).
7. Ensemble (`VotingClassifier`) para as predições finais.
8. Geração das submissões e análise comparativa dos resultados.
