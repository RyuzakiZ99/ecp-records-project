# Síntese da interpretabilidade global (Etapa 4: permutação, SHAP e consistência por período)

951 músicas, alvo ajustado pela idade. Modelo explicado: **Ridge A+F**, escolhido no notebook 03 (seção 10). Modelos de fold reproduzidos (maior diferença = 5.0e-11).
EXPLORATÓRIO: Ridge A+F (sinal fraco) não passou no critério de sinal da Etapa 3.

## Desempenho do modelo explicado (ganho de MAE sobre prever só pela idade)
- Ridge A+F: +1.0% na CV por música (p nulo 0.005) e +0.3% na CV por artista (p nulo 0.005); sinal fraco.

## Permutação
- CV por musica, maiores: `speechiness_%` +0.73%, `instrumentalness_%` +0.54%, `danceability_%` +0.44%.
- CV por artista, maiores: `speechiness_%` +0.40%, `instrumentalness_%` +0.28%, `danceability_%` +0.18%.
- Atributos musicais acima da faixa nula: CV por musica: `speechiness_%`, `instrumentalness_%`, `danceability_%`, `bpm`; CV por artista: `speechiness_%`, `instrumentalness_%`, `danceability_%`, `bpm`.
- Embaralhar o grupo custa (% do MAE da constante): CV por musica: musicais 1.6, fama 0.4; CV por artista: musicais 0.8, fama 0.1.

## SHAP
- Maiores médias de |SHAP| no modelo final: `speechiness_%` 0.047, `danceability_%` 0.040, `bpm` 0.031, `log_prior_songs` 0.030.
- Atributos musicais acima da faixa nula do |SHAP| (modelo final, dentro da amostra): `speechiness_%`, `danceability_%`, `bpm`, `acousticness_%`, `instrumentalness_%`, `key`; total dos atributos musicais contra o nulo: p=0.05.
- Fração da atribuição vinda da fama: 23%.
- Memorização (correlação entre previsão e alvo, dentro / fora da amostra): 0.21 / 0.10. Beeswarm, dependência, direção e casos individuais usam os modelos de fold.
- CV por artista: ranking entre folds 0.69; SHAP × permutação 0.74.
- CV por musica: ranking entre folds 0.75; SHAP × permutação 0.84.
- **Consistentes** (acima do nulo da permutação e mesma direção em todos os modelos de fold, nas duas validações): `bpm` (+), `danceability_%` (+), `instrumentalness_%` (−), `speechiness_%` (−).
- Direção da fama (Spearman entre valor e φ, CV por música / por artista): `log_prior_songs` +0.96 / +0.92; `artist_count` -0.87 / -0.87.
- Conferência: maior diferença entre Shapley exato e SHAP com dummies somadas = 0.000 em log; erro de aditividade no modelo final = 1.1e-16.

## Consistência por período e sem os maiores artistas (atributos consistentes da seção 3.3)
- bpm (+), CV por musica: mantém a direção em 3 de 6 subconjuntos; não mantém em: período pre-2000, período 2000-2017, período 2022; inverte com IC abaixo de zero em: nenhum.
- danceability_% (+), CV por musica: mantém a direção em 5 de 6 subconjuntos; não mantém em: período pre-2000; inverte com IC abaixo de zero em: nenhum.
- instrumentalness_% (−), CV por musica: mantém a direção em 5 de 6 subconjuntos; não mantém em: período 2022; inverte com IC abaixo de zero em: nenhum.
- speechiness_% (−), CV por musica: mantém a direção em 3 de 6 subconjuntos; não mantém em: período pre-2000, período 2000-2017, período 2023; inverte com IC abaixo de zero em: nenhum.
- bpm (+), CV por artista: mantém a direção em 2 de 6 subconjuntos; não mantém em: período pre-2000, período 2000-2017, período 2022, sem os 10 maiores artistas; inverte com IC abaixo de zero em: nenhum.
- danceability_% (+), CV por artista: mantém a direção em 5 de 6 subconjuntos; não mantém em: período pre-2000; inverte com IC abaixo de zero em: nenhum.
- instrumentalness_% (−), CV por artista: mantém a direção em 3 de 6 subconjuntos; não mantém em: período 2022, período 2023, sem os 10 maiores artistas; inverte com IC abaixo de zero em: nenhum.
- speechiness_% (−), CV por artista: mantém a direção em 2 de 6 subconjuntos; não mantém em: período pre-2000, período 2000-2017, período 2023, sem os 10 maiores artistas; inverte com IC abaixo de zero em: nenhum.
- Ganho de MAE por subconjunto (CV por música): todas +0.7%, período pre-2000 -4.1%, período 2000-2017 -0.0%, período 2018-2021 +0.6%, período 2022 +1.6%, período 2023 +0.4%, sem os 10 maiores artistas +0.7%, só os 10 maiores artistas +0.7%.

## Limitações
- Explicações descrevem o modelo, não causas. Com ganho preditivo próximo de zero, rankings de atributos podem ser ruído.
- A faixa nula usa 20 embaralhamentos; é uma referência aproximada. Não há correção para os 10 atributos: com faixa de 95%, é esperado algo acima dela por acaso.
- Atributos correlacionados dividem a importância; o SHAP intervencional pode criar combinações irreais.
- A fama é uma aproximação que já reflete a popularidade em 2023.
- Subconjuntos por período são pequenos e o período se confunde com a idade.
