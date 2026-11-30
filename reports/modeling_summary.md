# Síntese da modelagem (Etapa 3)

951 músicas, 455 artistas. Alvo ajustado pela idade; ganho = redução de MAE sobre a constante (prever só pela idade).

## Quanto o tempo explica (MAE, alvo sem ajuste)
- CV por musica: constante 0.881; período 0.620; idade 0.581; B ridge 0.619, árvore 0.618.
- CV por artista: constante 0.881; período 0.622; idade 0.585; B ridge 0.626, árvore 0.626.
- Spearman entre idade e alvo ajustado no teste: artista +0.05; musica +0.05.

## H1 — atributos musicais contra a constante
- CV por musica: ridge A vs constante +0.7% (IC -0.6 a +1.8, p_holm = 0.87); arvore A vs constante -0.6% (IC -2.0 a +0.5, p_holm = 0.87); floresta A vs constante +0.3% (IC -1.7 a +2.3, p_holm = 0.87).
- CV por artista: ridge A vs constante +0.2% (IC -0.9 a +1.2, p_holm = 0.78); arvore A vs constante -1.1% (IC -2.3 a -0.1, p_holm = 0.11); floresta A vs constante -0.7% (IC -2.4 a +0.9, p_holm = 0.74).
- Teste nulo (p): ridge/musica 0.040; arvore/musica 0.204; floresta/musica 0.015; ridge/artista 0.005; arvore/artista 0.119; floresta/artista 0.010.

## H2 — combinações (floresta contra Ridge)
- CV por musica: floresta A vs ridge A -0.4% (IC -1.8 a +0.9, p_holm = 0.57).
- CV por artista: floresta A vs ridge A -0.9% (IC -2.1 a +0.4, p_holm = 0.17).

## H3 — fama
- CV por musica: ridge A+F vs A +0.3% (IC -0.2 a +1.0, p_holm = 0.50); arvore A+F vs A +0.3% (IC -0.3 a +1.0, p_holm = 0.50); floresta A+F vs A +1.6% (IC +0.7 a +2.4, p_holm = 0.00).
- CV por artista: ridge A+F vs A -0.1% (IC -0.8 a +0.5, p_holm = 0.76); arvore A+F vs A -0.7% (IC -2.3 a +0.5, p_holm = 0.76); floresta A+F vs A +0.8% (IC -0.4 a +2.0, p_holm = 0.61).
- Teste nulo da fama dentro de A+F (p): ridge/musica 0.010; arvore/musica 0.677; floresta/musica 0.005; ridge/artista 0.244; arvore/artista 0.995; floresta/artista 0.005.

## H4 — artistas e períodos não vistos
- Artistas: ver a CV por artista acima.
- Períodos: 3 de 15 combinações período/modelo com IC de Spearman acima de zero; valores de -0.27 a +0.24.

## Critério de sinal
- Passam: nenhum conjunto/modelo.

## Sensibilidade
- Com ajuste do tempo, ganhos entre -1.9% e +3.7%; sem ajuste, entre -0.8% e +5.7%.

## Limitações
- Só músicas já populares; associação não é causa; a fama é uma aproximação que já reflete a popularidade em 2023.
- CV por artista agrupa por `main_artist` (maior componente de colaborações = 48% das músicas).
- O bootstrap não refaz os modelos; o teste nulo por linha é otimista na CV por música.
