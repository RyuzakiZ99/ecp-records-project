# Relatório final — ECP Records

## Pergunta e desenho

> Entre as músicas desta base, quais atributos musicais, e quais combinações deles, estão associados a mais reproduções do que o esperado para a idade da música? Quanto a fama do artista acrescenta a esses atributos?

- **Dados:** 951 músicas populares no Spotify em 2023 (455 artistas principais), com `streams` acumulados até 26/08/2023 e lançamentos de 1930 a 2023. A "fórmula" procurada é a que aparece nos dados coletados em 2023, não uma fórmula só para lançamentos de 2023.
- **Alvo:** log dos streams menos o esperado para a idade da música (curva ajustada só no treino de cada fold). Ano, período e idade não são preditores (Q5.5).
- **Modelos:** constante (prever só pela idade), Ridge, árvore rasa e floresta, com atributos musicais (A), fama (F) e os dois (A+F).
- **Validação:** CV por música e por artista (5 folds × 3 repetições), bootstrap por artista com correção de Holm e teste nulo com a música embaralhada. Um conjunto tem sinal se o IC do ganho fica acima de zero e o teste nulo dá p < 0.05 nas duas validações; quem não passa é classificado em fraco, instável ou indistinguível do acaso.
- **Interpretabilidade:** permutação, SHAP, LIME, Anchors e contrafactuais, nos modelos de fold (fora da amostra) e comparados a modelos com a música embaralhada.

## Resposta curta (Q4: existe uma fórmula global para fazer música?)

Entre os sucessos desta base, **há um sinal musical fraco** (melhor nível entre os modelos só com atributos musicais: fraco). Nenhum conjunto passou no critério de sinal.

- A Ridge A reduz o erro de prever só pela idade em +0.7% na CV por música (p nulo 0.005) e +0.1% na CV por artista (p nulo 0.030); o teste nulo distingue isso do acaso nas duas validações, mas o IC do ganho inclui zero. R² fora da amostra -0.001 e AUC 0.55 para "acima do esperado" (0.5 = acaso).
- O padrão que se repete entre Ridge e floresta e entre as duas validações: `danceability_%` (+), `instrumentalness_%` (−), `speechiness_%` (−). Entre os quantis 2.5% e 97.5% das músicas, a contribuição de cada um na Ridge varia `danceability_%` ×1.18, `instrumentalness_%` ×1.09, `speechiness_%` ×1.23 nos streams esperados; o erro típico de prever só pela idade é ×1.79.
- Entre períodos e sem os maiores artistas, 0 de 3 atributos mantêm a direção em todos os subconjuntos (`danceability_%` mantém a direção em 3 de 6 subconjuntos (não mantém em período pre-2000, período 2000-2017, sem os 10 maiores artistas); `instrumentalness_%` mantém a direção em 3 de 6 subconjuntos (não mantém em período pre-2000, período 2022, período 2023); `speechiness_%` mantém a direção em 3 de 6 subconjuntos (não mantém em período pre-2000, período 2000-2017, período 2023)).
- Mudar até dois atributos musicais, dentro do que existe na base, sobe a previsão em mediana ×1.15 (Ridge) e ×1.34 (floresta); em modelos que não aprenderam nada (música embaralhada), ×1.02 e ×1.28. Na floresta, quase todo esse ganho aparece também sem sinal nenhum.

Em resumo: os dados de 2023 mostram uma **tendência** pequena, não uma fórmula. Músicas mais dançantes, menos instrumentais e com menos fala ficam, em média, um pouco acima do esperado para a idade, mas o efeito é pequeno diante da variação entre músicas, não prevê com segurança músicas de artistas novos e não deve ser lido como receita nem como causa.

## As seis perguntas da Etapa 5

### 1. Quanto os atributos musicais explicam além do esperado para a idade?
- Ridge A: +0.7% na CV por música (p nulo 0.005) e +0.1% na CV por artista (p nulo 0.030); nível **fraco**. Floresta A: +0.3% na CV por música (p nulo 0.010) e -0.9% na CV por artista (p nulo 0.129); nível **instável**. Árvore A: nível **indistinguível do acaso**.
- Bootstrap pareado contra a constante (CV por música): Ridge A +0.7% (IC -0.4 a +1.9); floresta A +0.3% (IC -1.7 a +2.2).
- R² fora da amostra entre -0.043 e -0.001; Spearman entre previsão e alvo entre 0.06 e 0.11.
- **Resposta:** Quase nada. Os atributos musicais carregam um sinal pequeno, que o teste nulo distingue do acaso, mas que melhora a previsão em no máximo 0.7%, com IC incluindo zero.

### 2. Combinações de atributos explicam mais que os efeitos isolados?
- Floresta A contra Ridge A: -0.4% (IC -1.9 a +1.0) na CV por música e -1.1% (IC -2.5 a +0.2) na CV por artista.
- Interações: na floresta A, 50% da atribuição SHAP fica nas interações, contra 52%, 59%, 57% em florestas com a música embaralhada.
- **Resposta:** Não. O modelo que pode combinar atributos não supera o de efeitos somados, e as interações que ele mostra aparecem também sem sinal nenhum (H2 não confirmada).

### 3. Quanto a fama acrescenta, e com que limitações de medida?
- Floresta A+F contra A: +1.6% (IC +0.7 a +2.4) na CV por música e +0.9% (IC -0.4 a +2.1) na CV por artista; Ridge A+F contra A: +0.3% (IC -0.3 a +0.9) na CV por música.
- Teste nulo da fama dentro de A+F (p): ridge/musica 0.040, floresta/musica 0.005, ridge/artista 0.065, floresta/artista 0.005. Fama sozinha (F): Ridge instável, floresta instável.
- Na floresta A+F (CV por música), embaralhar a fama custa 2.0% do MAE da constante e embaralhar os atributos musicais, 3.6%; a fama responde por 23% (ridge) e 20% (floresta) da atribuição SHAP no modelo final.
- **Limitações de medida:** a fama é aproximada pelo número de músicas anteriores do artista **na própria base**, que já reflete a popularidade em 2023; não há audiência prévia.
- **Resposta:** Pouco, e só junto com os atributos musicais: é o maior ganho do estudo (floresta A+F sobre A na CV por música, IC acima de zero), mas não se repete na CV por artista, em que o artista da música não aparece no treino.

### 4. Quais padrões musicais são consistentes entre modelos, divisões dos dados e períodos?
- Entre modelos e validações (acima do nulo da permutação na Ridge e na floresta, mesma direção fora da amostra): `danceability_%` (+), `instrumentalness_%` (−), `speechiness_%` (−).
- Entre períodos e sem os 10 maiores artistas (CV por música): `danceability_%` mantém a direção em 3 de 6 subconjuntos (não mantém em período pre-2000, período 2000-2017, sem os 10 maiores artistas); `instrumentalness_%` mantém a direção em 3 de 6 subconjuntos (não mantém em período pre-2000, período 2022, período 2023); `speechiness_%` mantém a direção em 3 de 6 subconjuntos (não mantém em período pre-2000, período 2000-2017, período 2023).
- Concentração nos 10 maiores artistas (Spearman nos dados, na direção global): `danceability_%` só eles +0.24 (IC +0.06 a +0.35), sem eles +0.02 (IC -0.07 a +0.10); `instrumentalness_%` só eles +0.05 (IC -0.06 a +0.14), sem eles +0.09 (IC +0.01 a +0.16); `speechiness_%` só eles +0.06 (IC -0.19 a +0.29), sem eles +0.03 (IC -0.04 a +0.11).
- Ganho da Ridge A por subconjunto: todas +0.3% (IC -0.8 a +1.6), período pre-2000 -3.5% (IC -8.3 a +0.7), período 2000-2017 -0.4% (IC -2.9 a +2.4), período 2018-2021 +0.1% (IC -2.5 a +3.3), período 2022 +1.0% (IC -0.9 a +2.5), período 2023 +0.8% (IC -1.5 a +3.4), sem os 10 maiores artistas +0.1% (IC -1.2 a +1.5), só os 10 maiores artistas +1.2% (IC -1.3 a +3.1).
- **Resposta:** A direção de `danceability_%` (+), `instrumentalness_%` (−), `speechiness_%` (−) se repete entre modelos e validações; entre períodos e sem os maiores artistas, 0 de 3 se mantêm em todos os subconjuntos. É um padrão médio e frágil, não uma regra para cada época.

### 5. O desempenho se mantém para artistas não vistos?
- CV por artista: ridge A +0.1% (IC desde -0.8), floresta A -0.9% (IC desde -2.6), ridge A+F +0.3% (IC desde -0.5), floresta A+F -0.1% (IC desde -1.8).
- Só músicas sem nenhum artista no treino (517 músicas): ridge A +1.0% (IC -0.4 a +2.2), floresta A +0.1% (IC -2.4 a +2.5), ridge A+F +1.4% (IC +0.2 a +2.4), floresta A+F +1.2% (IC -1.0 a +3.3).
- Entre períodos (treinar sem um período e ordenar as músicas dele): 1 de 15 combinações com IC de Spearman acima de zero.
- **Resposta:** Em parte: na CV por artista, nenhum IC do ganho fica acima de zero; nas músicas de artistas realmente novos, só ridge A+F tem IC acima de zero. O que o modelo aprende quase não se transfere de um período para outro (1 de 15 combinações).

### 6. O que os métodos de interpretabilidade permitem explicar, e o que permanece incerto?
- **Memorização:** a floresta A ajustada em todas as músicas tem correlação 0.70 entre previsão e alvo dentro da amostra e 0.11 fora. Por isso as explicações por música usam os modelos de fold.
- **Permutação e SHAP:** concordam nos atributos consistentes (`danceability_%` (+), `instrumentalness_%` (−), `speechiness_%` (−)); o ranking dos demais muda entre modelos.
- **LIME** (CV por música): Spearman por música com o SHAP 0.64 (Ridge) e 0.33 (floresta); estabilidade entre execuções 0.98 e 0.95; acima da faixa nula: Ridge instrumentalness_%, speechiness_%, danceability_%, bpm, acousticness_%, mode, key; floresta instrumentalness_%, danceability_%, speechiness_%.
- **Anchors:** regras com precisão ≥ 0.95 para 49% (Ridge) e 15% (floresta) das músicas, contra 83% e 14% nos modelos nulos. Nas músicas de teste, as regras superam a proporção base real em +0.032 (Ridge) e -0.024 (floresta), contra +0.001 e +0.012 nos nulos.
- **Contrafactuais:** 99% (Ridge) e 99% (floresta) das músicas previstas abaixo do corte passam para acima com até 2 mudanças plausíveis (nos modelos nulos, 45% e 99%), porque as previsões ficam perto do corte. Subir +0.20 (×1.22) é possível para 23% e 78% das músicas (nulos: 1% e 66%). 52% e 44% dessas mudanças também funcionam no outro modelo, e 68% e 63% no modelo da outra validação.
- **Explicável:** a direção média de poucos atributos e o tamanho máximo do que o modelo atribui a eles. **Incerto:** explicações de uma música específica, regras e receitas, e qualquer leitura causal. Os métodos descrevem modelos que quase não preveem; uma explicação detalhada de um modelo fraco continua sendo a explicação de um modelo fraco.

## Respostas às perguntas da proposta

- **Q3 (rank de popularidade e fórmula):** os atributos musicais quase não ordenam as músicas além da idade (Spearman fora da amostra até 0.11). A aproximação de fama acrescenta um pouco aos atributos musicais quando o artista também aparece no treino (CV por música), mas não na CV por artista. Mudanças plausíveis nas características movem a previsão pouco (mediana ×1.15 na Ridge, ×1.34 na floresta) e de forma que se repete pouco entre modelos.
- **Q4 (fórmula global):** há um sinal musical fraco; ver a resposta curta.
- **Q5 (combinação de fatores musicais com efeito fama):** não confirmada como "combinação": a floresta não supera a soma de efeitos; a fama ajuda pouco, e só quando o artista também aparece no treino (CV por música).
- **Q6/Q8 (generalização):** os dados são de músicas ouvidas em 2023; o que se aprende quase não se transfere entre períodos de lançamento (1 de 15 combinações), o que confirma o risco previsto na proposta.

## Comparação com a literatura

- **Artigo citado na proposta** — *Predicting Music Popularity Using Spotify and YouTube Features* (Indian Journal of Science and Technology, 2022): lançamentos de maio a agosto de 2021, popularidade medida pelo desempenho no Top 200 diário do Spotify, com atributos de áudio do Spotify e de redes sociais (vídeos oficiais no YouTube). Conclui que os atributos do YouTube ajudam a identificar sucessos, combinados aos de áudio. Aqui não há dados de redes sociais nem de audiência; o pouco sinal dos atributos de áudio é coerente com a ideia de que a informação de audiência pesa mais que a composição.
- **Interiano et al. (2018), *Royal Society Open Science* 5:171274** — mais de 500 mil músicas lançadas no Reino Unido entre 1985 e 2015: os sucessos são mais "alegres" e "festivos" e menos "relaxados" que a média, e acrescentar uma variável de "superstar" melhora a previsão. A direção de `danceability_%` aqui é compatível com o "festivo", e o ganho da fama, com o efeito "superstar". A valência ("alegria") não aparece entre os atributos consistentes. A diferença principal é o contraste: lá, sucessos contra não sucessos; aqui, só sucessos entre si, onde as diferenças são muito menores.
- **Pachet e Roy (2008), ISMIR, *Hit Song Science Is Not Yet a Science*** — não conseguiram classificar a popularidade (baixa, média ou alta) a partir de atributos de áudio. O resultado deste trabalho vai na mesma direção: atributos de áudio sozinhos dão ganho preditivo perto de zero.

## Limitações

- **Só sucessos:** a base contém músicas já populares. O estudo responde o que diferencia sucessos entre si, não o que separa um sucesso de um fracasso (não há dados de músicas pouco ouvidas).
- **Associação, não causa:** contrafactuais e explicações descrevem o modelo; mudar uma música não garante mais streams.
- **Tempo:** `streams` é acumulado até 26/08/2023; a idade foi ajustada por uma curva, e lançamentos antigos são poucos (antes de 2000: 48 músicas).
- **Fama:** aproximação pela presença do artista na própria base.
- **Interpretabilidade exploratória:** nenhum modelo passou no critério de sinal; o Anchors é uma implementação simplificada; as faixas nulas usam 10 a 20 embaralhamentos.

## Onde estão os números

- Etapa 3: `reports/modeling_summary.md`, `reports/tables/signal_gate.csv`, `paired_comparison.csv`, `tab_new_artists.csv`, `tab_period_transfer.csv`.
- Etapa 4: `reports/interpretability_summary.md` (permutação e SHAP) e `reports/interpretability_summary_part2.md` (contrafactuais, LIME, Anchors e períodos).
- Decisões: `docs/decisions.md`; protocolo: `docs/validation_protocol.md`.
