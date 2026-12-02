# Síntese da interpretabilidade (Etapa 4: permutação e SHAP)

951 músicas, alvo ajustado pela idade, modelos A (musical) e A+F (musical + fama). Modelos de fold reproduzidos (maior diferença = 5.0e-11).
EXPLORATÓRIO: ridge A (sinal fraco), floresta A (sinal instável), ridge A+F (sinal fraco), floresta A+F (sinal fraco) não passaram no critério de sinal da Etapa 3.

## Desempenho de quem está sendo explicado (ganho de MAE sobre prever só pela idade)
- ridge A: +0.7% (CV por música, p nulo 0.005); +0.1% (por artista, p nulo 0.030); sinal fraco.
- floresta A: +0.3% (CV por música, p nulo 0.010); -1.0% (por artista, p nulo 0.129); sinal instável.
- ridge A+F: +1.0% (CV por música, p nulo 0.005); +0.3% (por artista, p nulo 0.005); sinal fraco.
- floresta A+F: +1.9% (CV por música, p nulo 0.005); -0.1% (por artista, p nulo 0.005); sinal fraco.

## Permutação (conjunto A)
- ridge/musica: `speechiness_%` +0.78%, `instrumentalness_%` +0.52%, `danceability_%` +0.45%.
- floresta/musica: `speechiness_%` +1.21%, `danceability_%` +0.81%, `bpm` +0.70%.
- ridge/artista: `speechiness_%` +0.54%, `instrumentalness_%` +0.33%, `danceability_%` +0.31%.
- floresta/artista: `speechiness_%` +0.92%, `valence_%` +0.49%, `danceability_%` +0.49%.
- Acima da faixa nula: CV por musica: `speechiness_%` (floresta), `danceability_%` (floresta), `valence_%` (floresta), `instrumentalness_%` (floresta), `speechiness_%` (ridge), `instrumentalness_%` (ridge), `danceability_%` (ridge), `bpm` (ridge), `acousticness_%` (ridge); CV por artista: `speechiness_%` (floresta), `valence_%` (floresta), `danceability_%` (floresta), `instrumentalness_%` (floresta), `speechiness_%` (ridge), `instrumentalness_%` (ridge), `danceability_%` (ridge), `bpm` (ridge), `acousticness_%` (ridge).
- **Consistentes** (acima do nulo da permutação na Ridge e na floresta, mesma direção fora da amostra): CV por musica: `danceability_%` (+), `instrumentalness_%` (−), `speechiness_%` (−); CV por artista: `danceability_%` (+), `instrumentalness_%` (−), `speechiness_%` (−).
- Em A+F, embaralhar musicais / fama custa (% do MAE da constante): ridge/musica 1.6 / 0.4; floresta/musica 3.6 / 2.0; ridge/artista 0.8 / 0.1; floresta/artista 2.1 / 1.2.

## SHAP
- Maiores médias de |SHAP| em A: ridge: `speechiness_%` 0.049, `danceability_%` 0.038, `bpm` 0.030; floresta: `bpm` 0.052, `speechiness_%` 0.051, `danceability_%` 0.045.
- Acima da faixa nula do |SHAP| no modelo final (dentro da amostra): `speechiness_%` (floresta), `speechiness_%` (ridge), `danceability_%` (floresta), `danceability_%` (ridge), `bpm` (ridge), `acousticness_%` (ridge), `instrumentalness_%` (floresta), `instrumentalness_%` (ridge), `key` (ridge), `liveness_%` (ridge), `mode` (ridge); total de |SHAP| contra o nulo: ridge p=0.05; floresta p=0.05.
- Memorização (correlação entre previsão e alvo, dentro / fora da amostra): ridge A 0.19 / 0.08; floresta A 0.70 / 0.11; ridge A+F 0.21 / 0.10; floresta A+F 0.74 / 0.20. Beeswarm, dependência, direção e casos individuais usam os modelos de fold.
- Fração da atribuição vinda da fama em A+F: ridge 23%; floresta 20%.
- floresta A/artista: ranking entre folds 0.77; SHAP × permutação 0.52; Ridge × floresta 0.73.
- floresta A+F/artista: ranking entre folds 0.79; SHAP × permutação 0.80; Ridge × floresta 0.77.
- ridge A/artista: ranking entre folds 0.80; SHAP × permutação 0.76; Ridge × floresta 0.73.
- ridge A+F/artista: ranking entre folds 0.69; SHAP × permutação 0.74; Ridge × floresta 0.77.
- floresta A/musica: ranking entre folds 0.85; SHAP × permutação 0.73; Ridge × floresta 0.59.
- floresta A+F/musica: ranking entre folds 0.83; SHAP × permutação 0.79; Ridge × floresta 0.68.
- ridge A/musica: ranking entre folds 0.75; SHAP × permutação 0.83; Ridge × floresta 0.59.
- ridge A+F/musica: ranking entre folds 0.75; SHAP × permutação 0.84; Ridge × floresta 0.68.
- Interações da floresta A: 50% da atribuição fora da diagonal, contra 52%, 59%, 57% com música embaralhada.
- Conferência: maior diferença entre Shapley exato e TreeSHAP com dummies somadas = 0.000 em log; maior erro de aditividade nos modelos finais = 3.6e-04.

## Limitações
- Explicações descrevem os modelos, não causas. Com ganho preditivo próximo de zero, rankings de atributos podem ser ruído.
- A faixa nula usa 20 embaralhamentos; é uma referência aproximada. Não há correção para os 10 atributos: com faixa de 95%, é esperado algo acima dela por acaso.
- Atributos correlacionados dividem a importância; o SHAP intervencional pode criar combinações irreais.
- A fama é uma aproximação que já reflete a popularidade em 2023.
