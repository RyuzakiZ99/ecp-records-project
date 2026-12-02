# Síntese da interpretabilidade, parte 2 (Etapa 4: contrafactuais, LIME e Anchors)

951 músicas, alvo ajustado pela idade. Cada música é explicada pelo modelo do fold em que ficou no teste (repetição 0); modelos reproduzidos (maior diferença = 5.0e-11). Referência nula: 10 embaralhamentos da música (CV por música).
EXPLORATÓRIO: ridge A (sinal fraco), floresta A (sinal instável), ridge A+F (sinal fraco), floresta A+F (sinal fraco) não passaram no critério de sinal da Etapa 3.

## Quanto as previsões variam
- ridge A: desvio-padrão das previsões fora da amostra 0.089 (CV por música); nulo: 0.030.
- floresta A: desvio-padrão das previsões fora da amostra 0.160 (CV por música); nulo: 0.157.
- Para comparar: o erro típico de prever só pela idade (MAE da constante) é 0.58 em log (×1.79).

## Contrafactuais e recourse (até 2 mudanças plausíveis, idade e fama fixas)
- CV por musica, ridge A: 51% previstas abaixo; destas, 80% mudam de lado com 1 mudança, 19% com 2 e 1% com nenhuma; ganho máximo mediano ×1.15 (p90 ×1.28); 23% alcançam +0.20; valem no outro modelo 52% e na outra validação 68%.
- CV por musica, floresta A: 52% previstas abaixo; destas, 88% mudam de lado com 1 mudança, 11% com 2 e 1% com nenhuma; ganho máximo mediano ×1.34 (p90 ×1.59); 78% alcançam +0.20; valem no outro modelo 44% e na outra validação 63%.
- CV por musica, ridge A+F: 49% previstas abaixo; destas, 77% mudam de lado com 1 mudança, 20% com 2 e 3% com nenhuma; ganho máximo mediano ×1.16 (p90 ×1.29); 24% alcançam +0.20; valem no outro modelo 43% e na outra validação 48%.
- CV por musica, floresta A+F: 52% previstas abaixo; destas, 84% mudam de lado com 1 mudança, 15% com 2 e 1% com nenhuma; ganho máximo mediano ×1.31 (p90 ×1.55); 74% alcançam +0.20; valem no outro modelo 47% e na outra validação 60%.
- CV por artista, ridge A: 44% previstas abaixo; destas, 83% mudam de lado com 1 mudança, 16% com 2 e 1% com nenhuma; ganho máximo mediano ×1.12 (p90 ×1.27); 19% alcançam +0.20; valem no outro modelo 49% e na outra validação 55%.
- CV por artista, floresta A: 51% previstas abaixo; destas, 89% mudam de lado com 1 mudança, 11% com 2 e 0% com nenhuma; ganho máximo mediano ×1.31 (p90 ×1.56); 72% alcançam +0.20; valem no outro modelo 53% e na outra validação 60%.
- CV por artista, ridge A+F: 53% previstas abaixo; destas, 71% mudam de lado com 1 mudança, 24% com 2 e 5% com nenhuma; ganho máximo mediano ×1.08 (p90 ×1.16); 3% alcançam +0.20; valem no outro modelo 51% e na outra validação 73%.
- CV por artista, floresta A+F: 49% previstas abaixo; destas, 80% mudam de lado com 1 mudança, 18% com 2 e 2% com nenhuma; ganho máximo mediano ×1.28 (p90 ×1.48); 68% alcançam +0.20; valem no outro modelo 40% e na outra validação 58%.
- CV por música, ridge A (nulo): 84% previstas abaixo; destas, 28% mudam de lado com 1 mudança, 17% com 2 e 55% com nenhuma; ganho máximo mediano ×1.02 (p90 ×1.11); 1% alcançam +0.20 (faixa entre embaralhamentos: 0% a 4%).
- CV por música, floresta A (nulo): 53% previstas abaixo; destas, 81% mudam de lado com 1 mudança, 18% com 2 e 1% com nenhuma; ganho máximo mediano ×1.28 (p90 ×1.51); 66% alcançam +0.20 (faixa entre embaralhamentos: 56% a 74%).
- Quase toda música prevista abaixo cruza o corte com uma mudança, porque as previsões ficam perto do corte; o que distingue os modelos é o tamanho do ganho possível e se a mudança vale em outro modelo.
- Atributos mais mudados nos contrafactuais mínimos, CV por musica: ridge: `danceability_%` 45% (100% para cima), `speechiness_%` 38% (0% para cima), `bpm` 17% (100% para cima); floresta: `bpm` 31% (83% para cima), `danceability_%` 16% (88% para cima), `valence_%` 15% (42% para cima).
- Atributos mais mudados nos contrafactuais mínimos, CV por artista: ridge: `speechiness_%` 41% (0% para cima), `danceability_%` 40% (100% para cima), `bpm` 19% (100% para cima); floresta: `bpm` 35% (81% para cima), `speechiness_%` 16% (21% para cima), `danceability_%` 14% (85% para cima).

## LIME
- ridge/musica: fidelidade local (R² mediano) 0.39; Spearman por música com o SHAP 0.64; sinal igual nos 3 maiores |φ| 99%; mesmo atributo no topo 4% (o mais frequente no topo do LIME: instrumentalness_% (100%)); estabilidade entre execuções 0.98 (top 3: 0.92); ranking global × SHAP 0.83, × permutação 0.83; direção igual à do SHAP em 7 de 8; acima da faixa nula: instrumentalness_%, speechiness_%, danceability_%, bpm, acousticness_%, mode, key.
- floresta/musica: fidelidade local (R² mediano) 0.22; Spearman por música com o SHAP 0.33; sinal igual nos 3 maiores |φ| 86%; mesmo atributo no topo 12% (o mais frequente no topo do LIME: instrumentalness_% (83%)); estabilidade entre execuções 0.95 (top 3: 0.84); ranking global × SHAP 0.54, × permutação 0.56; direção igual à do SHAP em 8 de 8; acima da faixa nula: instrumentalness_%, danceability_%, speechiness_%.
- ridge/artista: fidelidade local (R² mediano) 0.40; Spearman por música com o SHAP 0.71; sinal igual nos 3 maiores |φ| 100%; mesmo atributo no topo 8% (o mais frequente no topo do LIME: instrumentalness_% (94%)); estabilidade entre execuções 0.96 (top 3: 0.93); ranking global × SHAP 0.79, × permutação 0.77; direção igual à do SHAP em 8 de 8.
- floresta/artista: fidelidade local (R² mediano) 0.22; Spearman por música com o SHAP 0.39; sinal igual nos 3 maiores |φ| 89%; mesmo atributo no topo 10% (o mais frequente no topo do LIME: instrumentalness_% (84%)); estabilidade entre execuções 0.95 (top 3: 0.80); ranking global × SHAP 0.65, × permutação 0.58; direção igual à do SHAP em 8 de 8.

- O peso do LIME compara a faixa da música com todas as outras: 91% das músicas têm `instrumentalness_%` = 0, e para elas o peso mede a distância até as poucas músicas instrumentais. Na Ridge, os modelos nulos quase não variam (regularização forte), então a faixa nula do LIME só é informativa na floresta.

## Anchors (alvo secundário, CV por música)
- ridge: 49% das músicas com regra de precisão ≥ 0.95; precisão mediana 0.95 contra proporção base 0.50; cobertura mediana 0.02; nos dados de teste, ganho médio sobre a base real +0.032 (62% das regras acima da base).
- floresta: 15% das músicas com regra de precisão ≥ 0.95; precisão mediana 0.80 contra proporção base 0.50; cobertura mediana 0.01; nos dados de teste, ganho médio sobre a base real -0.024 (46% das regras acima da base).
- ridge (nulo): 83% das músicas com regra de precisão ≥ 0.95; precisão mediana 0.99 contra proporção base 0.93; cobertura mediana 0.25; nos dados de teste, ganho médio sobre a base real +0.001 (45% das regras acima da base).
- floresta (nulo): 14% das músicas com regra de precisão ≥ 0.95; precisão mediana 0.85 contra proporção base 0.50; cobertura mediana 0.01; nos dados de teste, ganho médio sobre a base real +0.012 (53% das regras acima da base).
- Regras mais frequentes para "acima do esperado": ridge: acousticness_% ≤ Q1 + danceability_% Q2–Q3 + speechiness_% ≤ Q1 (15 músicas, precisão 0.89, ganho real +0.12); ridge: acousticness_% Q1–Q2 + danceability_% > Q3 + speechiness_% Q2–Q3 (14 músicas, precisão 0.94, ganho real +0.05); floresta: danceability_% > Q3 + liveness_% ≤ Q1 + speechiness_% Q1–Q2 (7 músicas, precisão 0.92, ganho real -0.34); floresta: bpm Q1–Q2 + danceability_% Q2–Q3 + energy_% Q1–Q2 (6 músicas, precisão 0.76, ganho real +0.07).

## Consistência por período e sem os maiores artistas (atributos consistentes do notebook 04)
- danceability_% (+), CV por musica: mantém a direção em 3 de 6 subconjuntos; não mantém em: período pre-2000, período 2000-2017, sem os 10 maiores artistas; inverte com IC abaixo de zero em: nenhum.
- instrumentalness_% (−), CV por musica: mantém a direção em 3 de 6 subconjuntos; não mantém em: período pre-2000, período 2022, período 2023; inverte com IC abaixo de zero em: nenhum.
- speechiness_% (−), CV por musica: mantém a direção em 3 de 6 subconjuntos; não mantém em: período pre-2000, período 2000-2017, período 2023; inverte com IC abaixo de zero em: nenhum.
- danceability_% (+), CV por artista: mantém a direção em 4 de 6 subconjuntos; não mantém em: período pre-2000, período 2000-2017; inverte com IC abaixo de zero em: nenhum.
- instrumentalness_% (−), CV por artista: mantém a direção em 4 de 6 subconjuntos; não mantém em: período 2022, período 2023; inverte com IC abaixo de zero em: nenhum.
- speechiness_% (−), CV por artista: mantém a direção em 1 de 6 subconjuntos; não mantém em: período pre-2000, período 2000-2017, período 2022, período 2023, sem os 10 maiores artistas; inverte com IC abaixo de zero em: nenhum.
- Ganho de MAE por subconjunto (CV por música): ridge: todas +0.3%, período pre-2000 -3.5%, período 2000-2017 -0.4%, período 2018-2021 +0.1%, período 2022 +1.0%, período 2023 +0.8%, sem os 10 maiores artistas +0.1%, só os 10 maiores artistas +1.2%; floresta: todas -0.0%, período pre-2000 -7.9%, período 2000-2017 -0.2%, período 2018-2021 +3.4%, período 2022 +0.4%, período 2023 -2.7%, sem os 10 maiores artistas -0.5%, só os 10 maiores artistas +1.3%.

## Limitações
- Explicações descrevem os modelos, não causas. Um contrafactual é uma previsão do modelo, não uma promessa de streams.
- O suporte dos dados é medido pela distância à música real mais próxima; não garante que a combinação seja musicalmente realizável.
- O Anchors é uma implementação simplificada, sem os limites estatísticos do original; o LIME depende da amostragem (medida pela estabilidade). A referência nula usa 10 embaralhamentos.
- Subconjuntos por período são pequenos e o período se confunde com a idade; a fama é uma aproximação que já reflete a popularidade em 2023.
