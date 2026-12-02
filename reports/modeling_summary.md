# Síntese da modelagem (Etapa 3)

951 músicas, 455 artistas. Alvo ajustado pela idade; ganho = redução de MAE sobre a constante (prever só pela idade).

## Quanto o tempo explica (MAE, alvo sem ajuste)
- CV por musica: constante 0.881; período 0.620; idade 0.581; B ridge 0.618, árvore 0.621.
- CV por artista: constante 0.880; período 0.624; idade 0.586; B ridge 0.623, árvore 0.624.
- Spearman entre idade e alvo ajustado no teste: artista +0.05; musica +0.05.

## H1 — atributos musicais contra a constante
- CV por musica: ridge A vs constante +0.7% (IC -0.4 a +1.9, p_holm = 0.75); arvore A vs constante -0.7% (IC -2.1 a +0.6, p_holm = 0.75); floresta A vs constante +0.3% (IC -1.7 a +2.2, p_holm = 0.81).
- CV por artista: ridge A vs constante +0.1% (IC -0.8 a +1.0, p_holm = 0.84); arvore A vs constante -0.8% (IC -2.0 a +0.2, p_holm = 0.37); floresta A vs constante -0.9% (IC -2.6 a +0.7, p_holm = 0.50).
- Teste nulo (p): ridge/musica 0.005; arvore/musica 0.095; floresta/musica 0.010; ridge/artista 0.030; arvore/artista 0.134; floresta/artista 0.129.

## H2 — combinações (floresta contra Ridge)
- CV por musica: floresta A vs ridge A -0.4% (IC -1.9 a +1.0, p_holm = 0.53).
- CV por artista: floresta A vs ridge A -1.1% (IC -2.5 a +0.2, p_holm = 0.09).

## H3 — fama
- CV por musica: ridge A+F vs A +0.3% (IC -0.3 a +0.9, p_holm = 0.38); arvore A+F vs A +0.6% (IC -0.1 a +1.3, p_holm = 0.21); floresta A+F vs A +1.6% (IC +0.7 a +2.4, p_holm = 0.00).
- CV por artista: ridge A+F vs A +0.2% (IC -0.4 a +0.8, p_holm = 0.81); arvore A+F vs A -0.5% (IC -1.9 a +0.8, p_holm = 0.81); floresta A+F vs A +0.9% (IC -0.4 a +2.1, p_holm = 0.55).
- Teste nulo da fama dentro de A+F (p): ridge/musica 0.040; arvore/musica 0.005; floresta/musica 0.005; ridge/artista 0.065; arvore/artista 0.985; floresta/artista 0.005.

## H4 — artistas e períodos não vistos
- Artistas: ver a CV por artista acima.
- Só artistas realmente novos (nenhum artista da música no treino; 51% do teste por divisão): ridge A +1.0% (IC -0.4 a +2.2); arvore A -0.7% (IC -2.5 a +0.9); floresta A +0.1% (IC -2.4 a +2.5); ridge A+F +1.4% (IC +0.2 a +2.4); arvore A+F -0.8% (IC -2.6 a +0.9); floresta A+F +1.2% (IC -1.0 a +3.3).
- Períodos: 1 de 15 combinações período/modelo com IC de Spearman acima de zero; valores de -0.31 a +0.24.

## Critério de sinal
- Passam: nenhum conjunto/modelo.
- Nível (Etapa 5): ridge A = fraco; arvore A = indistinguível do acaso; floresta A = instável; ridge F = instável; arvore F = instável; floresta F = instável; ridge A+F = fraco; arvore A+F = instável; floresta A+F = fraco.

## Sensibilidade
- Com ajuste do tempo, ganhos entre -1.3% e +3.7%; sem ajuste, entre -0.9% e +5.7%.

## Limitações
- Só músicas já populares; associação não é causa; a fama é uma aproximação que já reflete a popularidade em 2023.
- CV por artista agrupa por `main_artist` unido ao `song_group` (maior componente de colaborações = 48% das músicas); 49% das músicas de teste ainda têm algum artista no treino.
- O bootstrap não refaz os modelos; o teste nulo por linha é otimista na CV por música.
