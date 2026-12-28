# Detecção de fraude em cartão de crédito

Projeto do bootcamp da DIO. Notebook: deteccao_fraude_cartao.ipynb

Base de dados: https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv
(o notebook lê direto pelo link, por isso o arquivo não está no repositório)

## O problema

A base tem 284.807 transações e só 492 são fraude (0,17%).
Por isso a acurácia não ajuda muito: um modelo que diz "normal" para tudo acerta 99,83% e não encontra nenhuma fraude.
Então comparei os modelos pelo recall, pela precisão e pelo F1 da fraude.

Recall = quantas fraudes o modelo achou.
Precisão = das transações que ele marcou como fraude, quantas eram mesmo.

## Preparação dos dados

- log no valor (Amount), porque tem muitos valores pequenos e alguns bem altos
- StandardScaler ajustado só no treino
- treino e teste separados com stratify, para os dois terem a mesma proporção de fraude
- mais peso para a fraude nos modelos (class_weight e scale_pos_weight)

## Comparação dos modelos

| Modelo | Limiar | Precisão | Recall | F1 | PR AUC |
|---|---|---|---|---|---|
| Sempre "normal" | 0,5 | 0,00 | 0,00 | 0,00 | 0,00 |
| Regressão logística | 0,5 | 0,06 | 0,92 | 0,11 | 0,71 |
| Regressão logística (Pipeline + GridSearch) | 0,5 | 0,06 | 0,92 | 0,12 | 0,72 |
| Regressão logística (Pipeline + GridSearch) | 0,3 | 0,03 | 0,92 | 0,05 | 0,72 |
| Random forest | 0,5 | 0,94 | 0,77 | 0,84 | 0,85 |
| XGBoost | 0,5 | 0,83 | 0,84 | 0,83 | 0,87 |
| XGBoost | 0,3 | 0,75 | 0,85 | 0,79 | 0,87 |

A regressão logística achou mais fraudes, mas com muito alarme falso.
O random forest errou pouco quando marcou fraude, mas deixou passar mais.
O XGBoost ficou no meio, mais equilibrado.

## Limiar e SHAP

Baixei o limiar de 0,5 para 0,3. No XGBoost o recall subiu um pouco (de 83,7% para 84,7%) e a precisão caiu (de 82,8% para 74,8%).
Escolhi o XGBoost com limiar 0,3, porque em fraude deixar passar costuma custar mais caro do que revisar um alarme falso.

No SHAP, as variáveis que mais pesaram foram V14, V4, V12 e V10. Valores baixos de V14 puxam a previsão para fraude.

## O que fiz diferente

- coloquei um modelo que responde sempre "normal", para mostrar na prática que a acurácia engana
- juntei todos os modelos numa tabela só, com a PR AUC
- testei o limiar 0,3 também no XGBoost
- usei o gráfico waterfall do SHAP para ver uma fraude específica

## Sobre mim

Sou formada em Ciências Contábeis, com pós em Auditoria Contábil e Controladoria, e estou estudando dados e IA.
