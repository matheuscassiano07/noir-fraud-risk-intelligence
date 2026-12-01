<p align="center">
  <img src=".github/capa.svg" width="100%" alt="NOIR: risco de fraude com ML e análise de redes" />
</p>

<p align="center">
  <a href="https://www.kaggle.com/code/matheus7cassiano/noir-fraud-risk-intelligence?scriptVersionId=290220246"><img src="https://img.shields.io/badge/ver%20no%20Kaggle-000000?style=for-the-badge&logo=kaggle&logoColor=white&labelColor=000000" alt="Ver no Kaggle" /></a>
  <img src="https://img.shields.io/badge/Python-000000?style=for-the-badge&logo=python&logoColor=white&labelColor=000000" alt="Python" />
  <img src="https://img.shields.io/badge/scikit--learn-000000?style=for-the-badge&logo=scikitlearn&logoColor=white&labelColor=000000" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/NetworkX-000000?style=for-the-badge&labelColor=000000" alt="NetworkX" />
  <img src="https://img.shields.io/badge/Pandas-000000?style=for-the-badge&logo=pandas&logoColor=white&labelColor=000000" alt="Pandas" />
</p>

## Sobre
NOIR (Network-Oriented Intelligence for Risk) é um notebook de ciência de dados que testa uma ideia: fraude financeira raramente é um evento isolado, então além de olhar cada transação vale olhar as conexões entre contas. O projeto transforma o dataset público PaySim em perfis por conta, treina um classificador Random Forest, gera um score de risco de 0 a 100 e usa um grafo para simular o bloqueio de uma rede inteira de contas ligadas.

> Projeto de estudo e prova de conceito. O sinal de dispositivo compartilhado é sintético (veja "Limitações"), então os números abaixo não representam desempenho em dados reais.

## O que ele faz
- Carrega o PaySim (6.362.620 transações), filtra `TRANSFER` e `CASH_OUT` (2.770.409 linhas) e monta uma amostra com todas as contas fraudulentas (8.213) e 50.000 contas legítimas
- Agrega as transações por conta e cria 5 sinais comportamentais: velocidade do dinheiro (`burn_rate` e tempo de permanência), entropia de beneficiários, compartilhamento de dispositivo, conta dormente e exposição a saques
- Treina um `RandomForestClassifier` (100 árvores, profundidade 12, `class_weight='balanced'`) com split estratificado 70/30
- Mostra importância das features, matriz de confusão e curva ROC
- Classifica cada conta em semáforo: verde (score abaixo de 30), amarelo (30 a 69) e vermelho (70 ou mais)
- Constrói um grafo com NetworkX ligando contas que compartilham dispositivo, detecta comunidades (Louvain) e simula o "efeito dominó": ao marcar uma conta, localiza o componente conectado e soma o volume movimentado

## Resultados do notebook
Medidos no conjunto de teste (17.464 contas, 14,1% de fraude):

| Métrica (classe fraude) | Valor |
| --- | --- |
| Precisão | 87,44% |
| Recall | 89,57% |
| F1 | 88,49% |
| AUC-ROC | 0,9794 |
| Acurácia geral | 96,71% |

Como a amostra foi balanceada de propósito (a taxa original de fraude no PaySim é de 0,129%), precisão, recall e F1 da classe fraude dizem mais do que a acurácia.

Taxa de fraude real por faixa de score no teste: verde 1,1% (14.126 contas), amarelo 13,3% (975) e vermelho 91,9% (2.363).

## Limitações
- O PaySim não tem informação de dispositivo. No notebook, o `device_id` é gerado artificialmente: 85% das contas fraudulentas recebem um dispositivo "sujo" compartilhado e 99% das legítimas recebem um dispositivo único. Por isso `device_sharing_score` domina a importância das features (0,65) e infla as métricas. Os resultados mostram que o pipeline funciona sobre um sinal injetado, não que o modelo detecta fraude real.
- Os grafos são construídos sobre esse mesmo dispositivo sintético, e a visualização usa só 80 contas.
- O "ROI estimado" da simulação do efeito dominó assume 25% do volume da rede como prevenção. É uma premissa do autor, não um resultado medido.
- Algumas colunas (`geo_impossible_flag`, `fraud_network_distance`) são placeholders sem uso no modelo.

## Tecnologias
| Camada | Ferramentas |
| --- | --- |
| Linguagem | Python, Jupyter |
| Dados | Pandas, NumPy |
| Machine learning | scikit-learn (Random Forest) |
| Grafos | NetworkX, python-louvain |
| Visualização | Matplotlib, Seaborn, Plotly |
| Dados de origem | PaySim (Kaggle) |

## Como rodar
O notebook foi executado no Kaggle e lê o dataset em `/kaggle/input/paysim1/`. A forma mais simples é abrir a [versão no Kaggle](https://www.kaggle.com/code/matheus7cassiano/noir-fraud-risk-intelligence?scriptVersionId=290220246).

Para rodar localmente:

```bash
git clone https://github.com/matheuscassiano07/noir-fraud-risk-intelligence.git
cd noir-fraud-risk-intelligence
pip install pandas numpy scikit-learn networkx python-louvain matplotlib seaborn plotly jupyter
jupyter notebook noir_fraud_risk_intelligence.ipynb
```

Baixe o dataset [PaySim](https://www.kaggle.com/datasets/ealaxi/paysim1) e ajuste a variável `csv` na célula de importação para o caminho do arquivo local.

## Estrutura
```
noir-fraud-risk-intelligence/
└── noir_fraud_risk_intelligence.ipynb   # pipeline completo, da amostragem ao score
```

---
<sub>Feito por <a href="https://github.com/matheuscassiano07">Matheus Cassiano</a> · <a href="https://linkedin.com/in/matheus-cassiano-">LinkedIn</a></sub>
