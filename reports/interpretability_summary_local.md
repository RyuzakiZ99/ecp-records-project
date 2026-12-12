# Síntese da interpretabilidade local (Etapa 4: contrafactuais, LIME e Anchors)

951 músicas, alvo ajustado pela idade. Modelo explicado: **Ridge A+F**, escolhido no notebook 03 (seção 10). Cada música é explicada pelo modelo do fold em que ficou no teste (repetição 0); modelos reproduzidos (maior diferença = 5.0e-11). Referência nula: 10 embaralhamentos da música, com a fama intacta (CV por música).
EXPLORATÓRIO: Ridge A+F (sinal fraco) não passou no critério de sinal da Etapa 3.

## Quanto as previsões variam
- Desvio-padrão das previsões fora da amostra: 0.100 (CV por música), 0.063 (CV por artista); modelos nulos: 0.037.
- Para comparar: o erro típico de prever só pela idade (MAE da constante) é 0.58 em log (×1.79).

## Contrafactuais e recourse (até 2 mudanças plausíveis na música, idade e fama fixas)
- CV por musica: 49% previstas abaixo; destas, 77% mudam de lado com 1 mudança, 20% com 2 e 3% com nenhuma; ganho máximo mediano ×1.16 (p90 ×1.29); 24% alcançam +0.20; valem no modelo da outra validação 46%.
- CV por artista: 53% previstas abaixo; destas, 71% mudam de lado com 1 mudança, 24% com 2 e 5% com nenhuma; ganho máximo mediano ×1.08 (p90 ×1.16); 3% alcançam +0.20; valem no modelo da outra validação 72%.
- CV por musica (nulo): 81% previstas abaixo; destas, 29% mudam de lado com 1 mudança, 19% com 2 e 52% com nenhuma; ganho máximo mediano ×1.02 (p90 ×1.12); 1% alcançam +0.20 (meta alcançada entre 0% e 4% das músicas, conforme o embaralhamento).
- Perfil real, CV por musica: 99% das músicas previstas abaixo têm uma música do treino cujo perfil musical, com a fama da música, fica acima do corte; custo mediano 3.6 (contra 1.2 no contrafactual mínimo), com 7 atributos mudados em mediana.
- Perfil real, CV por artista: 99% das músicas previstas abaixo têm uma música do treino cujo perfil musical, com a fama da música, fica acima do corte; custo mediano 3.7 (contra 1.4 no contrafactual mínimo), com 7 atributos mudados em mediana.
- Quase toda música prevista abaixo cruza o corte com uma mudança, porque as previsões ficam perto do corte; o que distingue o modelo dos nulos é o tamanho do ganho possível.
- Atributos mais mudados nos contrafactuais mínimos, CV por musica: `danceability_%` 55% (100% para cima), `bpm` 26% (100% para cima), `speechiness_%` 16% (0% para cima).
- Atributos mais mudados nos contrafactuais mínimos, CV por artista: `danceability_%` 51% (100% para cima), `bpm` 35% (100% para cima), `speechiness_%` 20% (0% para cima).

## LIME
- CV por musica: fidelidade local (R² mediano) 0.45; Spearman por música com o SHAP 0.64; sinal igual nos 3 maiores |φ| 100%; mesmo atributo no topo 7% (o mais frequente no topo do LIME: instrumentalness_% (92%)); estabilidade entre 10 execuções 0.97 (top 3: 0.96), entre os 5 modelos de fold 0.83 (top 3: 0.72); ranking global × SHAP 0.71, × permutação 0.80; direção igual à do SHAP em 10 de 10; atributos musicais acima da faixa nula: instrumentalness_%, speechiness_%, danceability_%, bpm, acousticness_%, mode, key.
- CV por artista: fidelidade local (R² mediano) 0.46; Spearman por música com o SHAP 0.72; sinal igual nos 3 maiores |φ| 100%; mesmo atributo no topo 8% (o mais frequente no topo do LIME: instrumentalness_% (82%)); estabilidade entre 10 execuções 0.97 (top 3: 0.91); ranking global × SHAP 0.72, × permutação 0.74; direção igual à do SHAP em 10 de 10.
- O peso do LIME compara a faixa da música com todas as outras: 91% das músicas têm `instrumentalness_%` = 0 e 39% têm `log_prior_songs` = 0; para elas, o peso mede a distância até as poucas músicas diferentes. Na Ridge, os modelos nulos escolhem regularização forte e quase não variam, então ficar acima da faixa nula diz pouco.

## Anchors (alvo secundário, CV por música)
- Ridge A+F: 42% das músicas com regra de precisão ≥ 0.95 (limite inferior de Wilson); precisão mediana 0.94 contra proporção base 0.50; cobertura mediana 0.05; regras com fama 62%; nos dados de teste, ganho médio sobre a base real +0.019 (55% das regras acima da base).
- Ridge A+F (nulo): 78% das músicas com regra de precisão ≥ 0.95 (limite inferior de Wilson); precisão mediana 0.98 contra proporção base 0.85; cobertura mediana 0.29; regras com fama 52%; nos dados de teste, ganho médio sobre a base real +0.004 (49% das regras acima da base).
- Mesma regra com outra semente (Jaccard médio entre os predicados): 0.82.
- Regras mais frequentes para "acima do esperado": artist_count ≤ Q1 + danceability_% > Q3 + speechiness_% ≤ Q3 (15 músicas, precisão 0.90, ganho real +0.11); artist_count ≤ Q1 + bpm > Q3 + speechiness_% ≤ Q1 (12 músicas, precisão 0.88, ganho real -0.03); danceability_% > Q3 + log_prior_songs > Q3 + speechiness_% ≤ Q2 (11 músicas, precisão 0.94, ganho real +0.24).

## Limitações
- Explicações descrevem o modelo, não causas. Um contrafactual é uma previsão do modelo, não uma promessa de streams.
- O suporte dos dados é medido pela distância à música real mais próxima; não garante que a combinação seja musicalmente realizável.
- O Anchors usa amostras fixas, sem a amostragem adaptativa (KL-LUCB) do original; Anchors e contrafactuais passaram nas conferências com modelos sintéticos. O LIME depende da amostragem (medida pela estabilidade). A referência nula usa 10 embaralhamentos.
- A fama é uma aproximação que já reflete a popularidade em 2023.
