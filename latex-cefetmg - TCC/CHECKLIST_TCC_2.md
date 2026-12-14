# CHECKLIST TCC II

## Pedidos na reunião da banca

- [ ] **Balanceamento das classes:** verificar a proporção de 0 e 1 em cada alvo, principalmente no de 1% (Paulo: risco de uma classe ficar com ~90%). Usar o resultado para justificar os alvos de 1%, 2% e 3%.
- [ ] **Com e sem normalização:** rodar as duas versões e deixar os dados decidirem (Felipe: a priori normaliza).
- [ ] **Janelas de treino:** definir o tamanho final por simulação, na exploração dos dados (Felipe).
- [ ] **Avançar além do trabalho da Marcela:** escolher pelo menos uma frente, por exemplo permanência de até 4 dias (hoje fica em 1 dia, por orientação do Felipe), várias técnicas ou ensemble.
- [ ] **PyCaret:** rodar a mesma base e estrutura no PyCaret e comparar com o AdaBoost (Paulo).
- [ ] **Tempo de processamento:** estimar o custo de grid search × feature selection × janelas × 3 alvos × com/sem normalização, e avaliar paralelizar (roda em CPU).
- [ ] **Texto da parte prática:** manter o nível e a coerência do TCC I; IA só para corrigir texto escrito por você.

## Pontos em aberto da implementação (não pedidos pela banca)

- [ ] **Feature selection:** definir o método (ref.: Silva usou VarianceThreshold 0,01 e DropCorrelatedFeatures 0,8, p. 46).
- [ ] **Métricas de risco:** incluir Sharpe, volatilidade e drawdown na avaliação das carteiras.
- [ ] **Parabolic SAR:** conferir os parâmetros no código e no quadro de atributos (aceleração = 0 e máximo = 0 é degenerado; o padrão é 0,02 e 0,2).
