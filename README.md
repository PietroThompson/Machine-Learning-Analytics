MVP — Previsão de Resultados de Partidas de Futebol

Modelo de classificação que usa odds pré-jogo de várias casas de apostas para prever o resultado de partidas das 5 principais ligas europeias (vitória do mandante, empate ou vitória do visitante). Split temporal (treino 2014–2019, teste 2020) e F1 ponderado como métrica principal. A Regressão Logística (F1 = 0.569) superou a Random Forest (0.551), o benchmark de mercado de uma única casa (0.453) e o baseline de classe majoritária (0.227), mostrando que juntar odds de várias casas agrega valor real. Para executar, basta abrir o notebook e rodar as células em ordem — os dados (games.csv, leagues.csv, teams.csv) são carregados automaticamente via URL do GitHub, usando apenas pandas, numpy, scikit-learn, matplotlib e scipy.

Autor: Pietro Thompson
