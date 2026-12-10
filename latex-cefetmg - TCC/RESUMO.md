# Resumo do TCC para a banca

## O trabalho em uma frase
Usar o AdaBoost para selecionar os criptoativos com chance de valorizar e o modelo de Markowitz para definir quanto investir em cada um. Depois, comparar essa carteira com estratégias de referência.

## Problema e objetivos
- **Pergunta:** como integrar aprendizado de máquina ao processo de otimização de portfólio baseado em Markowitz?
- **Objetivo geral:** analisar os resultados de Markowitz combinado com aprendizado de máquina no mercado de criptomoedas, comparando com estratégias de referência.
- **Objetivos específicos:**
  - examinar as contribuições do aprendizado de máquina para a gestão de carteiras de cripto;
  - comparar estratégias tradicionais com as baseadas em aprendizado de máquina;
  - avaliar o AdaBoost na identificação de ativos que atingem retornos-alvo de 1%, 2% e 3%.

## Por que o trabalho importa
- **Apoio à decisão:** pode servir de base para ferramentas que ajudam gestores a decidir onde investir.
- **HME:** dialoga com a Hipótese do Mercado Eficiente (Fama, 1970). Se os preços refletem toda a informação, não deveria ser possível ganhar acima do normal, e o trabalho testa isso na prática.
- **Lacuna:** a maior parte dos estudos que combinam aprendizado de máquina e Markowitz trata de ações e índices. Ainda há pouco estudo sobre criptoativos.

## Base teórica (o que você precisa saber explicar)
- **Markowitz (média-variância):**
  - escolhe os pesos dos ativos equilibrando retorno esperado e risco (variância);
  - a fronteira eficiente reúne as carteiras com o melhor retorno para cada nível de risco;
  - a diversificação funciona porque os ativos não se movem juntos.
- **Limites de Markowitz em cripto:** volatilidade alta, retornos que não seguem a distribuição normal e correlações instáveis. A estimativa de retorno e covariância fica frágil.
- **AdaBoost:**
  - é um método de *ensemble* da família *boosting*;
  - treina em sequência vários aprendizes fracos, em geral árvores rasas (*decision stumps*);
  - a cada rodada, as observações erradas ganham peso, e a decisão final é uma soma ponderada em que modelos mais precisos pesam mais.
  - **Vantagens:** poucos hiperparâmetros e boa resistência a *overfitting*.
  - **Limitação:** é sensível a ruído e *outliers*, por causa da função de perda exponencial.
- **Velas (Nison, 2001):** cada vela resume um intervalo de tempo com abertura, máxima, mínima e fechamento. O corpo real vai da abertura ao fechamento, e as sombras marcam a máxima e a mínima.

## Metodologia
- **Caracterização:**

| Eixo | Classificação | Autor | Por quê |
|---|---|---|---|
| Natureza | aplicada | Prodanov e Freitas (2013, p. 52) | resolve um problema prático: a montagem da carteira |
| Abordagem | quantitativa | Prodanov e Freitas (2013, p. 70) | preços, volumes, atributos numéricos e métricas |
| Objetivos | descritiva | Gil (2002, p. 42) | descreve o desempenho do classificador para cada alvo |
| Objetivos | explicativa | Gil (2002, p. 43) | as baselines isolam o efeito da seleção e o da otimização |
| Procedimentos técnicos | bibliográfica | Gil (2002, p. 44) | livros e artigos da fundamentação |
| Procedimentos técnicos | documental | Gil (2002, p. 45) | arquivos brutos da Binance, sem tratamento analítico |
| Procedimentos técnicos | experimental | Gil (2002, p. 47) e Prodanov e Freitas (2013, p. 58) | você manipula seleção, pesos e alvo |

- **Dados:**
  - velas diárias (*klines*) do mercado *spot* da Binance, baixadas do repositório público (data.binance.vision);
  - na Binance, *kline* é o nome da vela, identificada pelo horário de abertura (documentação da API);
  - como o mercado cripto não fecha, o "dia" da vela é uma convenção: vai de 00:00 a 23:59 UTC. Por isso, a abertura de um dia fica praticamente igual ao fechamento do anterior;
  - os arquivos CSV são convertidos para Parquet e consultados com DuckDB;
  - os *timestamps* mudaram de milissegundos para microssegundos a partir de 2025, e isso foi harmonizado.
- **Variáveis de decisão (base: Silva, 2026):**
  - **compra:** abertura da vela seguinte à análise;
  - **máximo atingido:** maior preço atingido na janela de 1 dia (a máxima da vela seguinte);
  - **venda:** preço do alvo, se atingido, ou fechamento no fim da janela;
  - **resultado real:** retorno da operação simulada.
- **Target:** binário (equação na seção 4.4). Vale 1 se o máximo na janela alcança a compra × (1 + alvo), com alvo de 1%, 2% ou 3%, e 0 se não alcança.
- **Atributos:** 22 variáveis (base: Paiva et al., 2019), entre retornos logarítmicos de dias anteriores e indicadores técnicos como OBV e Parabolic SAR. Depois vem a seleção das *features* mais relevantes, feita com os atributos na escala original.
- **Treinamento:**
  - janelas deslizantes no tempo;
  - **com e sem padronização (pedido da banca):** as duas versões são rodadas e comparadas separadamente. Na padronizada, média e desvio vêm só da janela de treino e são aplicados ao dia classificado. Com *decision stumps*, o AdaBoost só usa a ordem dos valores, então a teoria diz que o resultado não muda; o teste confirma isso nos dados.
- **Markowitz:** define os pesos entre os ativos que o AdaBoost classificou como 1.
- **As 5 estratégias e o que cada uma mostra:**
  - **Buy-hold:** referência passiva.
  - **AdaBoost + 1/N:** efeito só da seleção.
  - **Naive + 1/N:** carteira sem modelo e sem otimização.
  - **Naive + Markowitz:** efeito só da otimização.
  - **AdaBoost + Markowitz:** estratégia principal, com os dois juntos.
- **Métricas:**
  - de classificação: acurácia, precisão, recall, F1-score e ROC-AUC;
  - financeiras: retorno acumulado e retorno médio.

## Perguntas prováveis e respostas curtas
- **Por que AdaBoost e não um modelo mais complexo?** Ele é simples, tem poucos hiperparâmetros, resiste bem a *overfitting* e é mais interpretável que redes neurais. A literatura mostra que mais complexidade não garante resultado melhor. Brauneis e Mestel (2019), por exemplo, viram o 1/N superar carteiras otimizadas em cripto.
- **Por que usar Markowitz se ele tem limitações em cripto?** Justamente para testar se a pré-seleção pelo AdaBoost compensa essas limitações. A baseline Naive + Markowitz mostra o desempenho dele sem o modelo.
- **Se você não controla o mercado, por que a pesquisa é experimental?** O objeto de estudo são as estratégias, não o mercado. Você manipula a seleção, os pesos e o alvo, e mantém fixos os dados, o período e as janelas. Os preços você só usa.
- **Por que não ex-post-facto?** No ex-post-facto o pesquisador não controla a variável independente, porque o fato já ocorreu (Gil, 2002, p. 49). Aqui a variável independente é a estratégia, e essa você controla.
- **Gil (2002, p. 48) exige distribuição aleatória para ser experimento. Como fica?** Ela serve para equilibrar grupos de pessoas. Aqui todas as estratégias rodam sobre exatamente os mesmos dados e o mesmo período, então a única diferença entre elas é a variável manipulada.
- **Como a pesquisa pode ser descritiva e explicativa ao mesmo tempo?** São partes diferentes do trabalho. É descritiva no desempenho do classificador e explicativa na comparação entre as estratégias, que atribui o resultado à seleção ou à otimização.
- **Por que alvos de 1%, 2% e 3%?** A Silva (2026) usou 1%, 1,5% e 2% com ações, então a faixa é próxima. Alvos menores tendem a deixar as classes 0 e 1 mais equilibradas. Em compensação, a taxa da Binance (cerca de 0,1% por ordem) pesa mais.
- **Por que a janela de 1 dia?** A Silva (2026) usou 4 dias; aqui a janela foi reduzida para 1 dia. Saiba justificar essa escolha e dizer se você testa outras janelas. Não confundir com as janelas de treino, que definem quanto histórico o modelo usa.
- **Por que testar com e sem padronização, se o AdaBoost é insensível à escala?** A banca pediu para verificar na prática. A teoria diz que não muda; a comparação confirma ou mostra o contrário nos dados. A Silva padronizou porque usou rede neural e SVC. Na versão padronizada, os parâmetros vêm só da janela de treino, para não vazar informação do futuro.
- **Por que velas diárias em UTC?** É a convenção da Binance. Declarar o fuso garante que o experimento possa ser reproduzido, porque outro fuso geraria velas diferentes.
- **Como evitou vazamento de dados?** Pelas janelas deslizantes e por atributos que usam só dados até a vela da análise.
- **E se o AdaBoost + Markowitz não ganhar das outras?** Também é resultado: reforça a Hipótese do Mercado Eficiente e o que a literatura diz sobre os limites da sofisticação. O desenho com as baselines mostra qual parte falhou.

## Pontos ainda em aberto no texto (a banca pode perguntar)
Ao lado de cada um, o que a Silva (2026) fez, como referência:
- **Período dos dados e número de ativos.**
- **Método de seleção das *features*.** A Silva usou `VarianceThreshold` (limiar 0,01) e `DropCorrelatedFeatures` (correlação acima de 0,8), na p. 46.
- **Hiperparâmetros do AdaBoost e tamanho das janelas de treino e teste.** A Silva usou janelas de 60, 75 e 90 observações e `GridSearchCV` com 3 dobras, nas p. 47 e 48.
- **Função objetivo e restrições do Markowitz, além da frequência de rebalanceamento.** A Silva usou máximo Sharpe e mínima variância, pesos entre 0 e 1 e 60 fechamentos para estimar, nas p. 50 a 52.
- **Custos de transação, e métricas de risco como Sharpe, volatilidade e drawdown.**
- **Definição exata da carteira naive.** A Silva usou seleção aleatória de ativos, na p. 54.
- **Parâmetros do Parabolic SAR no quadro dos atributos.** Aceleração = 0 e máximo = 0 é o que está no quadro da Silva (p. 45). Confira se é isso mesmo que o seu código usa.

## Pendências no texto
- **Arrumar a ordem na abertura do capítulo 4:** o trecho do experimental está depois dos objetivos, mas é um procedimento técnico.
- **Reescrever com suas palavras:** pela regra do CEFET, principalmente as frases que ligam cada definição ao trabalho.
- **Conferir as páginas de Gil (2002) no livro:** a p. 44 da bibliográfica eu deduzi pelo sumário.
- **Revisar as Referências:** Vergara (2016) e Gil (1989) não são mais citados na metodologia e somem das Referências se não forem citados em outro lugar.
- **Seção 4.4:** o parágrafo do quadro de atributos começa com "Desse modo" logo depois da equação do target. Vale trocar por "O Quadro X apresenta...".
- **Decidir sobre a "Síntese dos estudos relacionados":** ela continua dentro de um bloco `\begin{comment}` no `trabalhos-relacionados.tex` e não aparece no PDF. Se a banca perguntar pela lacuna, o argumento está lá.
