# Síntese da análise exploratória

Base: 951 músicas elegíveis, 455 artistas principais. Alvo ajustado = log1p(streams) − esperado para a idade. Incerteza por bootstrap de cluster (artista principal); p ajustados por Holm.

## Quanto o tempo explica
- MAE (CV por música): constante 0.881, média do período 0.620, curva da idade 0.580. Na amostra, a idade explica 51% da variância.

## Atributos musicais no alvo ajustado
- Nenhum atributo musical tem correlação com IC excluindo zero após Holm.
- Maiores correlações: `instrumentalness_%` -0.08 (IC -0.14 a -0.02, p_holm = 0.15); `danceability_%` +0.08 (IC -0.00 a +0.15, p_holm = 0.6); `valence_%` +0.04 (IC -0.03 a +0.12, p_holm = 1).
- Trocam de sinal com o ajuste pela idade: `danceability_%`, `valence_%`, `energy_%`, `artist_prior_songs`.

## Combinações (interações entre pares definidos antes)
- Com p_holm < 0,05: nenhuma entre 8 pares. Menor p sem correção: acousticness_% x valence_% (p = 0.066, p_holm = 0.53).

## Robustez (períodos e retirada de grandes artistas)
- `danceability_%` (todas: +0.08): troca de sinal em periodo=pre-2000. Cai a menos da metade em sem_top10_artistas, sem_top20_artistas.
- `instrumentalness_%` (todas: -0.08): Cai a menos da metade em periodo=2022.

## Categorias (alvo ajustado)
- `key`: epsilon² = 0.000, p_holm = 1
- `mode`: epsilon² = 0.000, p_holm = 1
- `release_period`: epsilon² = 0.009, p_holm = 0.0615

## Fama (presença do artista na base)
- `artist_prior_songs`: rho com a idade -0.45; com streams sem ajuste -0.25; com o alvo ajustado +0.07 (IC -0.04 a +0.20).
- `artist_total_songs`: rho com a idade -0.24; com streams sem ajuste -0.06; com o alvo ajustado +0.12 (IC -0.00 a +0.26).
- `artist_count`: rho com a idade -0.20; com streams sem ajuste -0.15; com o alvo ajustado -0.02 (IC -0.09 a +0.05).
- Top 10 artistas = 22.9% das linhas; top 50 = 44.6%.

## O que isto sugere para as hipóteses do roadmap (testadas no notebook 03)
- H1 (atributos musicais): 0 de 8 atributos numéricos com sinal após Holm; `key` e `mode` acima.
- H2 (combinações): 0 de 8 interações com sinal após Holm.
- H3 (fama): rho de +0.07 entre presença anterior e alvo ajustado.
- H4 (artistas e períodos): ver a robustez por período acima.

## Limitações
- A amostra são músicas já populares (seleção pelo alvo), então correlações tendem a ser atenuadas.
- O ajuste pela idade é descritivo e usa toda a amostra; outra forma de curva muda um pouco o alvo.
- p de testes por grupo (seção 6) permutam linhas e são otimistas; os ICs por cluster são a referência.
- A presença do artista na base já reflete popularidade em 2023.
- Correlação não é causa.
