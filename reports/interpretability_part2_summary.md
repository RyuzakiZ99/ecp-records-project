# Síntese das explicações locais (Etapa 4, parte 2: LIME, Anchors e contrafactuais)

951 músicas; 60 sorteadas para LIME e Anchors. Alvo secundário: previsão acima de +0.012 (mediana do alvo ajustado).
EXPLORATÓRIO: ridge A, floresta A, ridge A+F, floresta A+F não passaram no critério de sinal da Etapa 3.

## LIME (medianas por música)
- ridge A: R² local 0.42; Spearman entre sementes 0.98; Jaccard dos 3 principais 1.00; LIME × SHAP 0.68; entre folds 0.77; soma de |pesos| 0.122 contra 0.029 no nulo (p = 0.000).
- floresta A: R² local 0.24; Spearman entre sementes 0.96; Jaccard dos 3 principais 0.90; LIME × SHAP 0.26; entre folds 0.74; soma de |pesos| 0.491 contra 0.286 no nulo (p = 0.000).
- ridge A+F: R² local 0.48; Spearman entre sementes 0.99; Jaccard dos 3 principais 1.00; LIME × SHAP 0.66.
- floresta A+F: R² local 0.23; Spearman entre sementes 0.97; Jaccard dos 3 principais 1.00; LIME × SHAP 0.39.
- Ridge × floresta (mesma música, conjunto A): Spearman mediano 0.75.

## Anchors (conjunto A, τ = 0,95)
- ridge: atingiram τ 68% (nulo 91%); tamanho mediano 2; cobertura mediana 11.3% (nulo 51.9%); precisão média 0.95 contra 0.52 da âncora vazia; mesma regra com outra semente (Jaccard) 0.90; precisão da regra no outro tipo de modelo 0.70 e nos folds 0.91.
- floresta: atingiram τ 3% (nulo 17%); tamanho mediano 4; cobertura mediana 2.3% (nulo 1.3%); precisão média 0.79 contra 0.50 da âncora vazia; mesma regra com outra semente (Jaccard) 0.82; precisão da regra no outro tipo de modelo 0.86 e nos folds 0.78.
- Fora da amostra (ridge): a regra acerta a classe real em 52.1% das músicas de teste que cobre, contra proporção base de 51.2% (diferença +0.9%, IC -3.7% a +5.0%); o próprio modelo concorda com a regra em 92.8% dessas músicas.
- Fora da amostra (floresta): a regra acerta a classe real em 51.1% das músicas de teste que cobre, contra proporção base de 50.0% (diferença +1.0%, IC -5.3% a +7.1%); o próprio modelo concorda com a regra em 84.7% dessas músicas.

## Contrafactuais e recourse (só atributos musicais; idade e fama fixas)
- ridge A: contrafactual esparso plausível para 96% das 556 músicas 'abaixo'; custo mediano 1.29; 28% com uma só mudança; ganho previsto mediano +2.2%; continua 'acima' no outro tipo de modelo em 53% e nos folds em 76%.
- floresta A: contrafactual esparso plausível para 99% das 477 músicas 'abaixo'; custo mediano 0.42; 51% com uma só mudança; ganho previsto mediano +19.0%; continua 'acima' no outro tipo de modelo em 29% e nos folds em 57%.
- ridge A+F: contrafactual esparso plausível para 97% das 483 músicas 'abaixo'; custo mediano 1.24; 30% com uma só mudança; ganho previsto mediano +4.8%; continua 'acima' no outro tipo de modelo em 37% e nos folds em 55%.
- floresta A+F: contrafactual esparso plausível para 97% das 481 músicas 'abaixo'; custo mediano 0.52; 45% com uma só mudança; ganho previsto mediano +18.3%; continua 'acima' no outro tipo de modelo em 42% e nos folds em 57%.
- Nulo (ridge): contrafactual esparso para 73% das músicas 'abaixo', custo mediano 1.76.
- Nulo (floresta): contrafactual esparso para 100% das músicas 'abaixo', custo mediano 0.43.
- Atributos mais alterados: ridge A: `danceability_%` 83% (↑100%), `bpm` 32% (↑100%), `acousticness_%` 29% (↑0%); floresta A: `bpm` 41% (↑66%), `valence_%` 26% (↑35%), `danceability_%` 21% (↑82%); ridge A+F: `danceability_%` 83% (↑100%), `bpm` 37% (↑100%), `acousticness_%` 21% (↑0%); floresta A+F: `bpm` 46% (↑77%), `danceability_%` 27% (↑76%), `valence_%` 22% (↑69%); ridge nulo: `liveness_%` 61% (↑99%), `valence_%` 39% (↑31%), `bpm` 29% (↑6%); floresta nulo: `liveness_%` 31% (↑53%), `acousticness_%` 29% (↑34%), `valence_%` 28% (↑34%).
- Concordância entre receitas (Spearman): ridge A × floresta A +0.75; floresta A × floresta nulo +0.67; ridge A × ridge nulo +0.33.

## Limitações
- Tudo descreve os modelos, que não passaram no critério de sinal; explicações locais de um modelo sem sinal podem ser ruído com aparência de regra.
- LIME depende da discretização e da amostragem; Anchors e contrafactuais dependem da escolha do corte (mediana do alvo ajustado) e do suporte definido pelos decis e pela distância à música real mais próxima.
- Contrafactuais não são recomendações: associação no modelo não é causa, e a amostra só tem músicas já populares.
- A implementação de Anchors usa amostras fixas em vez da amostragem adaptativa (KL-LUCB) do artigo; as precisões vêm com limite inferior de Wilson.
