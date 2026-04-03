# CS:GO Professional Matches (2015-2020) - Exploratory Data Analysis

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2C2D72?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/Numpy-777BB4?style=for-the-badge&logo=numpy&logoColor=white)
![Jupyter Notebook](https://img.shields.io/badge/Jupyter-F37626.svg?&style=for-the-badge&logo=Jupyter&logoColor=white)

## Sobre o Projeto
Este projeto é uma Análise Exploratória de Dados (EDA) focada no cenário competitivo profissional de Counter-Strike: Global Offensive (CS:GO). A análise cobre um vasto histórico de confrontos, ajudando a extrair inteligência e padrões comportamentais de equipes, durações de partidas e equilíbrios de mapas.

O dataset utilizado contém registros de **45.773 partidas profissionais** realizadas entre novembro de 2015 e março de 2020.

**Fonte dos Dados:** [CS:GO Professional Matches no Kaggle](https://www.kaggle.com/datasets/mateusdmachado/csgo-professional-matches?select=results.csv)

## Objetivos da Análise
O objetivo principal deste notebook é responder a perguntas estratégicas usando Ciência de Dados, tais como:
1. Quais são os mapas mais populares no cenário competitivo?
2. Quais são as maiores rivalidades da história (times que mais se enfrentaram)?
3. Qual é o volume de jogo (duração em rounds) médio por mapa e onde ocorrem os maiores *Outliers* (Prorrogações)?
4. Quais as organizações (times) com o maior número de vitórias em partidas (MD1/MD3/MD5)?
5. Vantagem de Lado: Existe um desequilíbrio real entre CT (Contra-Terroristas) e TR (Terroristas) dependendo do mapa escolhido?

## Principais Insights e Conclusões
* **Economia e Lados:** Mapas como *Train* e *Nuke* demonstraram uma forte vantagem estatística para o lado CT. Já a *Inferno* mostrou-se o mapa mais equilibrado do *map pool*.
* **Estratégia de Banimento:** Os dados revelam que conhecer a performance de um oponente em mapas com viés forte de um dos lados pode ser crucial para a fase de *veto* (banimento de mapas) de um campeonato.
* **Resiliência:** A análise da duração das partidas via Boxplot indicou que mapas clássicos costumam ir além de 30 rodadas (entrando em múltiplos overtimes), exigindo preparo psicológico extremo dos jogadores.

### Visualizações em Destaque

![Heatmap CT vs TR](https://github.com/user-attachments/assets/7adc4ef1-90bd-457d-a45b-17973a982d54)

![Boxplot de Rounds](https://github.com/user-attachments/assets/475db1ac-ea8d-469a-9280-a3a0865799bf)
