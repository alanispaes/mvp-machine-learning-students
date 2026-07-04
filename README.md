# MVP de Machine Learning & Analytics

## Tema
Classificação de aprovação de estudantes em Matemática.

## Problema
Prever se um estudante será **Aprovado** ou **Reprovado** com base em dados demográficos, sociais, escolares e notas anteriores.

## Dataset
Dataset: Student Performance  
Fonte: UCI Machine Learning Repository  
Arquivo usado: `student-mat.csv`

URL tradicional da UCI:
`https://archive.ics.uci.edu/ml/machine-learning-databases/00320/student.zip`

## Como rodar no Google Colab
1. Abra o notebook `mvp_classificacao_aprovacao_estudantes.ipynb` no Google Colab.
2. Execute **Ambiente de execução > Executar tudo**.

## Estrutura do notebook
- Definição do problema
- Carga dos dados
- Tradução das colunas e categorias
- Criação da variável-alvo
- Análise exploratória
- Preparação dos dados
- Divisão treino/teste
- Baseline
- Modelos candidatos
- Otimização de hiperparâmetros
- Avaliação final
- Conclusão
- Checklist do MVP

## Modelos usados
- DummyClassifier, como baseline
- Regressão Logística
- Árvore de Decisão
- Random Forest
- Árvore de Decisão com Grid Search

## Métricas usadas
- Acurácia
- Acurácia balanceada
- Precisão macro
- Recall macro
- F1-macro
- Matriz de confusão
