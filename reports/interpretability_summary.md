# Síntese da interpretabilidade (Etapa 4: permutação e SHAP)

951 músicas, alvo ajustado pela idade, modelos A (musical) e A+F (musical + fama). Modelos de fold reproduzidos (maior diferença = 5.0e-11).
EXPLORATÓRIO: ridge A, floresta A, ridge A+F, floresta A+F não passaram no critério de sinal da Etapa 3.

## Desempenho de quem está sendo explicado (ganho de MAE sobre prever só pela idade)
- ridge A: +0.7% (CV por música, p nulo 0.040); +0.1% (por artista, p nulo 0.005).
- floresta A: +0.3% (CV por música, p nulo 0.015); -0.8% (por artista, p nulo 0.010).
- ridge A+F: +1.0% (CV por música, p nulo 0.005); +0.0% (por artista, p nulo 0.005).
- floresta A+F: +1.8% (CV por música, p nulo 0.005); +0.1% (por artista, p nulo 0.005).

## Permutação (conjunto A)
- ridge/musica: `speechiness_%` +0.80%, `instrumentalness_%` +0.52%, `bpm` +0.39%.
- floresta/musica: `speechiness_%` +1.21%, `danceability_%` +0.82%, `bpm` +0.71%.
- ridge/artista: `speechiness_%` +0.72%, `instrumentalness_%` +0.41%, `danceability_%` +0.33%.
- floresta/artista: `speechiness_%` +0.86%, `bpm` +0.81%, `valence_%` +0.57%.
- Acima da faixa nula na CV por música: `speechiness_%` (floresta), `danceability_%` (floresta), `valence_%` (floresta), `instrumentalness_%` (floresta), `speechiness_%` (ridge), `instrumentalness_%` (ridge), `bpm` (ridge), `danceability_%` (ridge), `acousticness_%` (ridge).
- Em A+F, embaralhar musicais / fama custa (% do MAE da constante): ridge/musica 1.7 / 0.4; floresta/musica 3.5 / 2.0; ridge/artista 0.7 / 0.0; floresta/artista 2.5 / 1.2.

## SHAP
- Maiores médias de |SHAP| em A: ridge: `speechiness_%` 0.013, `danceability_%` 0.011, `acousticness_%` 0.008; floresta: `bpm` 0.052, `speechiness_%` 0.051, `danceability_%` 0.045.
- Acima da faixa nula: `bpm` (floresta), `speechiness_%` (floresta), `danceability_%` (floresta), `instrumentalness_%` (floresta); total de |SHAP| contra o nulo: ridge p=0.29; floresta p=0.05.
- Acima do nulo nos dois modelos e com a mesma direção: nenhum.
- Fração da atribuição vinda da fama em A+F: ridge 24%; floresta 20%.
- floresta A/artista: ranking entre folds 0.74; SHAP × permutação 0.75; Ridge × floresta 0.72.
- floresta A+F/artista: ranking entre folds 0.77; SHAP × permutação 0.83; Ridge × floresta 0.71.
- ridge A/artista: ranking entre folds 0.67; SHAP × permutação 0.78; Ridge × floresta 0.72.
- ridge A+F/artista: ranking entre folds 0.60; SHAP × permutação 0.76; Ridge × floresta 0.71.
- floresta A/musica: ranking entre folds 0.85; SHAP × permutação 0.73; Ridge × floresta 0.59.
- floresta A+F/musica: ranking entre folds 0.83; SHAP × permutação 0.79; Ridge × floresta 0.62.
- ridge A/musica: ranking entre folds 0.75; SHAP × permutação 0.81; Ridge × floresta 0.59.
- ridge A+F/musica: ranking entre folds 0.76; SHAP × permutação 0.85; Ridge × floresta 0.62.
- Interações da floresta A: 50% da atribuição fora da diagonal, contra 52%, 59%, 57% com música embaralhada.
- Conferência: maior diferença entre Shapley exato e TreeSHAP com dummies somadas = 0.000 em log; maior erro de aditividade nos modelos finais = 3.4e-04.

## Limitações
- Explicações descrevem os modelos, não causas. Com ganho preditivo próximo de zero, rankings de atributos podem ser ruído.
- A faixa nula usa 20 embaralhamentos; é uma referência aproximada. Não há correção para os 10 atributos: com faixa de 95%, é esperado algo acima dela por acaso.
- Atributos correlacionados dividem a importância; o SHAP intervencional pode criar combinações irreais.
- A fama é uma aproximação que já reflete a popularidade em 2023.
