# DIO-Colaboratory-DataScience
Projeto do Bootcamp: Accenture - Python para Análise e Automação de Dados

Este projeto mostra meu progresso ao configurar um detector de fraudes de transações com cartão de crédito usando Análise de Dados.

Após a importação dos dados, a primeira coisa visualizada foi a necessidade de aplicar uma transformação nas quantias transferidas, afim de normalizar os dados para melhor análise.

<img width="420" height="447" alt="01 - Base DataFrame" src="https://github.com/user-attachments/assets/d27c5991-d6ee-48ac-8940-7db09eabac7b" />

Também foi visto que a proporção de dados definidos como fraudes e não fraudes estava bastante desbalanceado. Mas em vez de limitar a quantidade de dados ou criar muito ruído com under/oversampling, decidi tentar extrair o melhor possível com os dados recebidos.

<img width="191" height="201" alt="02 - Data Balance" src="https://github.com/user-attachments/assets/78ed7fbb-3de4-4333-a183-f126a952eeb7" />

Duas transformações foram aplicadas para ajudar os modelos a trabalharem melhor.

<img width="489" height="443" alt="03 - Amount Transformed" src="https://github.com/user-attachments/assets/247ac114-bf82-485e-b2eb-493ee40ee9ec" />

Após essas transformações, testei três modelos: Logistic Regression (lr), Random Forest (rf) e XGBoost (xgb).
Obs.: os três modelos tiveral alto accuracy, portanto a referência maior seria o recall e o precision.

O aprimoramento de análise para o _lr_ já havia sido aplicado (as trasnformações anteriores);
Para aprimorar o resultado do _rf_ fiz um GridSearch que me resulsou nos seguintes parâmetros, visando maior recall;

<img width="476" height="41" alt="04 1 - RF Params" src="https://github.com/user-attachments/assets/b1feb7d6-c18d-4446-a979-6960292062d4" />

Já para o XGB, apliquei uma busca mais ampla e recebi um intervalo considerável de Threshold a partir da variação do recall, a fim de escolher qual seria o mais adequado para o modelo.

<img width="503" height="389" alt="04 2 - Rounded Threshold" src="https://github.com/user-attachments/assets/8567d15a-320e-4db7-a08e-985b48eb8d80" />

Os Resultados comparados dos três modelos foram:
_**lr:  precision:64%   recall:84%
rf:  preccision:66%   recall:80%
Xgb: precision:94%   recall:78%**_

O passo seguinte foi visualizar como os dados influenciavam no balanço entre precision e recall. Para isso temos a curva ROC, o percentual AUC:95.14% e a comparação direta na Precision-Recall-Curve.

<img width="567" height="455" alt="05 - ROC Curve" src="https://github.com/user-attachments/assets/92036c12-9e82-441d-9864-2aee9531ecd2" />

<img width="567" height="455" alt="06 - Precision-Recall" src="https://github.com/user-attachments/assets/171a1a3a-4ee5-496b-b1a9-57c6333035ee" />

O que me fez visualizar que a medida que o precision diminui, o recall aumenta e vice-versa, mas esse aumento não era linear. O que me fez pedir para que o programa me desse uma lista de parâmetros visualizada no arquivo "04.2 - Rounded Threshold"

Com o Threshold em 0.16 encontrei a forma mais balanceada do modelo, com precision de 89% e recall de 80%. Que foi o modelo escolhido como melhor performance entre os três testados.

<img width="530" height="209" alt="04 3 - Most Balanced XGB" src="https://github.com/user-attachments/assets/fcd3f4db-0c88-45a0-8022-48111f27a0d5" />

Só faltando visualizar como os dados influenciavam individualmente nas decisões dos modelos. Para isso usei o SHAP e analisei que:
Pro _lr_ os dados mais influentes foram o "Amount" e o "Amount_Scaled", seguidos dos V4 e V10;
Pro _rf_ os dados mais influentes foram V4, V14 e o V17, seguindo do "Amount_Scaled";
Pro _xgb_ os dados mais influentes foram V4, V14 e o V26, seguindo do "Time", que mostrava a hora da transação.

<img width="1536" height="800" alt="07 1 - SHAP LR" src="https://github.com/user-attachments/assets/71bb0d9c-dcb1-40cb-900f-e2a77c9bacfa" />

<img width="1536" height="800" alt="07 2 - SHAP RF" src="https://github.com/user-attachments/assets/50ea926b-7932-4fd4-842e-4e43f587777c" />

<img width="1536" height="800" alt="07 3 - SHAP XGB" src="https://github.com/user-attachments/assets/3376c6c8-0249-45ee-bc27-b368f25b6e13" />

Como diferencial, em vez de definir parâmetros, decidi deixar a máquina calcular eles e mostrar pra mim seus possíveis resultados, ou decidir para mim quais seguir. Ainda poderia fazer mais alterações e testes para treinar melhor ainda o modelo, mas encontrei o equilíbrio que pretendia: precision e recall com mais de 80%, sendo um deles praticamente em 90%, se não mais que 90%.
