# Relatório final — ECP Records

## Pergunta e desenho

> Entre as músicas desta base, quais atributos musicais, e quais combinações deles, estão associados a mais reproduções do que o esperado para a idade da música? Quanto a fama do artista acrescenta a esses atributos?

- **Dados:** 951 músicas populares no Spotify em 2023 (455 artistas principais), com `streams` acumulados até 26/08/2023 e lançamentos de 1930 a 2023. A "fórmula" procurada é a que aparece nos dados coletados em 2023, não uma fórmula só para lançamentos de 2023.
- **Alvo:** log dos streams menos o esperado para a idade da música (curva ajustada só no treino de cada fold). Ano, período e idade não são preditores (Q5.5).
- **Modelos:** constante (prever só pela idade), Ridge, árvore rasa e floresta, com atributos musicais (A), fama (F) e os dois (A+F).
- **Validação:** CV por música e por artista (5 folds × 3 repetições), bootstrap por artista com correção de Holm e teste nulo com a música embaralhada. Um conjunto tem sinal se o IC do ganho fica acima de zero e o teste nulo dá p < 0.05 nas duas validações; quem não passa é classificado em fraco, instável ou indistinguível do acaso.
- **Modelo interpretado:** **Ridge A+F**, escolhido no fim da Etapa 3 entre os modelos com atributos musicais (A ou A+F): melhor nível de sinal (fraco) e, nele, o maior ganho na pior das duas validações (+1.0% na CV por música (p nulo 0.005) e +0.3% na CV por artista (p nulo 0.005)). As comparações entre modelos (combinações e fama) vêm da Etapa 3.
- **Interpretabilidade:** permutação, SHAP, LIME, Anchors e contrafactuais do modelo escolhido, nos modelos de fold (fora da amostra) e comparados a modelos com a música embaralhada e a fama intacta.

## Resposta curta (Q4: existe uma fórmula global para fazer música?)

Entre os sucessos desta base, **há um sinal musical fraco** (melhor nível entre os modelos só com atributos musicais: fraco). Nenhum conjunto passou no critério de sinal.

- Só com atributos musicais, a Ridge A reduz o erro de prever só pela idade em +0.7% na CV por música (p nulo 0.005) e +0.1% na CV por artista (p nulo 0.030); o teste nulo distingue isso do acaso nas duas validações, mas o IC do ganho inclui zero. R² fora da amostra -0.001 e AUC 0.55 para "acima do esperado" (0.5 = acaso).
- Com a fama, a Ridge A+F reduz o erro em +1.0% na CV por música (p nulo 0.005) e +0.3% na CV por artista (p nulo 0.005); nível fraco. É o modelo interpretado na Etapa 4.
- O padrão que se repete nas duas validações e em todos os modelos de fold da Ridge A+F: `bpm` (+), `danceability_%` (+), `instrumentalness_%` (−), `speechiness_%` (−). Entre os quantis 2.5% e 97.5% das músicas, a contribuição de cada um varia `bpm` ×1.15, `danceability_%` ×1.18, `instrumentalness_%` ×1.12, `speechiness_%` ×1.23 nos streams esperados; o erro típico de prever só pela idade é ×1.79.
- Entre períodos e sem os maiores artistas, 0 de 4 atributos mantêm a direção em todos os subconjuntos (`bpm` mantém a direção em 3 de 6 subconjuntos (não mantém em período pre-2000, período 2000-2017, período 2022); `danceability_%` mantém a direção em 5 de 6 subconjuntos (não mantém em período pre-2000); `instrumentalness_%` mantém a direção em 5 de 6 subconjuntos (não mantém em período 2022); `speechiness_%` mantém a direção em 3 de 6 subconjuntos (não mantém em período pre-2000, período 2000-2017, período 2023)).
- Mudar até dois atributos musicais, dentro do que existe na base e com a fama fixa, sobe a previsão da Ridge A+F em mediana ×1.16; em modelos que não aprenderam nada da música (música embaralhada), ×1.02.

Em resumo: os dados de 2023 mostram uma **tendência** pequena, não uma fórmula. Músicas mais rápidas, mais dançantes, menos instrumentais e com menos fala ficam, em média, um pouco acima do esperado para a idade, mas o efeito é pequeno diante da variação entre músicas, não prevê com segurança músicas de artistas novos e não deve ser lido como receita nem como causa.

## As seis perguntas da Etapa 5

### 1. Quanto os atributos musicais explicam além do esperado para a idade?
- Ridge A: +0.7% na CV por música (p nulo 0.005) e +0.1% na CV por artista (p nulo 0.030); nível **fraco**. Floresta A: +0.3% na CV por música (p nulo 0.010) e -0.9% na CV por artista (p nulo 0.129); nível **instável**. Árvore A: nível **indistinguível do acaso**.
- Bootstrap pareado contra a constante (CV por música): Ridge A +0.7% (IC -0.4 a +1.9); floresta A +0.3% (IC -1.7 a +2.2).
- R² fora da amostra entre -0.043 e -0.001; Spearman entre previsão e alvo entre 0.06 e 0.11.
- Na Ridge A+F (CV por música), embaralhar os atributos musicais custa 1.6% do MAE da constante.
- **Resposta:** Quase nada. Os atributos musicais carregam um sinal pequeno, que o teste nulo distingue do acaso, mas que melhora a previsão em no máximo 0.7%, com IC incluindo zero.

### 2. Combinações de atributos explicam mais que os efeitos isolados?
- Floresta A contra Ridge A (notebook 03): -0.4% (IC -1.9 a +1.0) na CV por música e -1.1% (IC -2.5 a +0.2) na CV por artista.
- Por isso o modelo interpretado é aditivo (Ridge A+F): não há interações a explicar.
- **Resposta:** Não. O modelo que pode combinar atributos (floresta) não supera o de efeitos somados (Ridge) (H2 não confirmada).

### 3. Quanto a fama acrescenta, e com que limitações de medida?
- A+F contra A (notebook 03): ridge +0.3% (IC -0.3 a +0.9) na CV por música e +0.2% (IC -0.4 a +0.8) na CV por artista; floresta +1.6% (IC +0.7 a +2.4) na CV por música e +0.9% (IC -0.4 a +2.1) na CV por artista.
- Teste nulo da fama dentro de A+F (p): ridge/musica 0.040, floresta/musica 0.005, ridge/artista 0.065, floresta/artista 0.005. Fama sozinha (F): Ridge instável, floresta instável.
- Na Ridge A+F (CV por música), embaralhar a fama custa 0.4% do MAE da constante e embaralhar os atributos musicais, 1.6%; a fama responde por 23% da atribuição SHAP no modelo final, e as âncoras do notebook 05 usam a fama em 62% das regras.
- **Limitações de medida:** a fama é aproximada pelo número de músicas anteriores do artista **na própria base**, que já reflete a popularidade em 2023; não há audiência prévia.
- **Resposta:** Pouco, e só junto com os atributos musicais: na floresta, a fama melhora o modelo quando o artista também aparece no treino (CV por música, IC acima de zero), mas não na CV por artista, em que o artista da música não aparece no treino. Na Ridge A+F, o modelo interpretado, o ganho da fama é menor e o IC inclui zero.

### 4. Quais padrões musicais são consistentes entre modelos, divisões dos dados e períodos?
- Na Ridge A+F, nas duas validações (acima do nulo da permutação, mesma direção em todos os modelos de fold e entre as validações): `bpm` (+), `danceability_%` (+), `instrumentalness_%` (−), `speechiness_%` (−).
- Entre períodos e sem os 10 maiores artistas (CV por música): `bpm` mantém a direção em 3 de 6 subconjuntos (não mantém em período pre-2000, período 2000-2017, período 2022); `danceability_%` mantém a direção em 5 de 6 subconjuntos (não mantém em período pre-2000); `instrumentalness_%` mantém a direção em 5 de 6 subconjuntos (não mantém em período 2022); `speechiness_%` mantém a direção em 3 de 6 subconjuntos (não mantém em período pre-2000, período 2000-2017, período 2023).
- Concentração nos 10 maiores artistas (Spearman nos dados, na direção global): `bpm` só eles +0.01 (IC -0.14 a +0.16), sem eles +0.04 (IC -0.03 a +0.12); `danceability_%` só eles +0.24 (IC +0.06 a +0.35), sem eles +0.02 (IC -0.07 a +0.10); `instrumentalness_%` só eles +0.05 (IC -0.06 a +0.14), sem eles +0.09 (IC +0.01 a +0.16); `speechiness_%` só eles +0.06 (IC -0.19 a +0.29), sem eles +0.03 (IC -0.04 a +0.11).
- Ganho da Ridge A+F por subconjunto: todas +0.7% (IC -0.6 a +1.9), período pre-2000 -4.1% (IC -9.0 a +0.1), período 2000-2017 -0.0% (IC -2.8 a +2.7), período 2018-2021 +0.6% (IC -2.4 a +3.9), período 2022 +1.6% (IC -0.5 a +3.2), período 2023 +0.4% (IC -2.4 a +3.5), sem os 10 maiores artistas +0.7% (IC -0.8 a +2.1), só os 10 maiores artistas +0.7% (IC -1.7 a +2.9).
- **Resposta:** A direção de `bpm` (+), `danceability_%` (+), `instrumentalness_%` (−), `speechiness_%` (−) se repete nas duas validações e em todos os modelos de fold; entre períodos e sem os maiores artistas, 0 de 4 se mantêm em todos os subconjuntos. É um padrão médio e frágil, não uma regra para cada época.

### 5. O desempenho se mantém para artistas não vistos?
- CV por artista: ridge A +0.1% (IC desde -0.8), floresta A -0.9% (IC desde -2.6), ridge A+F +0.3% (IC desde -0.5), floresta A+F -0.1% (IC desde -1.8).
- Só músicas sem nenhum artista no treino (517 músicas): ridge A +1.0% (IC -0.4 a +2.2), floresta A +0.1% (IC -2.4 a +2.5), ridge A+F +1.4% (IC +0.2 a +2.4), floresta A+F +1.2% (IC -1.0 a +3.3).
- Entre períodos (treinar sem um período e ordenar as músicas dele): 1 de 15 combinações com IC de Spearman acima de zero.
- **Resposta:** Em parte: na CV por artista, nenhum IC do ganho fica acima de zero; nas músicas de artistas realmente novos, só ridge A+F tem IC acima de zero. O que o modelo aprende quase não se transfere de um período para outro (1 de 15 combinações).

### 6. O que os métodos de interpretabilidade permitem explicar, e o que permanece incerto?
- **Memorização:** a Ridge A+F ajustada em todas as músicas tem correlação 0.21 entre previsão e alvo dentro da amostra e 0.10 fora. As explicações por música usam os modelos de fold, que não viram a música.
- **Permutação e SHAP:** concordam nos atributos consistentes (`bpm` (+), `danceability_%` (+), `instrumentalness_%` (−), `speechiness_%` (−)); o ranking dos demais muda entre validações e modelos de fold.
- **LIME:** Spearman por música com o SHAP 0.64 (CV por música) e 0.72 (CV por artista); estabilidade entre 10 execuções 0.97 e entre os 5 modelos de fold 0.83; atributos musicais acima da faixa nula: instrumentalness_%, speechiness_%, danceability_%, bpm, acousticness_%, mode, key (na Ridge, os modelos nulos escolhem regularização forte e quase não variam, então isso diz pouco).
- **Anchors** (CV por música): regras com precisão ≥ 0.95 para 42% das músicas, contra 78% nos modelos nulos. Nas músicas de teste, as regras superam a proporção base real em +0.019, contra +0.004 nos nulos; com outra semente, os predicados da regra coincidem com Jaccard médio de 0.82 (1 = mesma regra).
- **Contrafactuais** (só a música muda; fama e idade fixas): 97% das músicas previstas abaixo do corte passam para acima com até 2 mudanças plausíveis (nos modelos nulos, 48%), porque as previsões ficam perto do corte. Subir +0.20 (×1.22) é possível para 24% das músicas (nulos: 1%). 46% dessas mudanças também funcionam no modelo da outra validação, que também não viu a música. Copiar o perfil musical inteiro de uma música real que o modelo põe acima também funciona (99% das músicas), mas muda 7 atributos em mediana.
- **Explicável:** a direção média de poucos atributos e o tamanho máximo do que o modelo atribui a eles. **Incerto:** explicações de uma música específica, regras e receitas, e qualquer leitura causal. Os métodos descrevem um modelo que quase não prevê; uma explicação detalhada de um modelo fraco continua sendo a explicação de um modelo fraco.

## Respostas às perguntas da proposta

- **Q3 (rank de popularidade e fórmula):** os atributos musicais quase não ordenam as músicas além da idade (Spearman fora da amostra até 0.11). A aproximação de fama acrescenta um pouco aos atributos musicais quando o artista também aparece no treino (CV por música), mas não na CV por artista. Mudanças plausíveis nas características movem a previsão pouco (mediana ×1.16 na Ridge A+F) e de forma que se repete pouco entre as validações.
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
- **Interpretabilidade exploratória:** nenhum modelo passou no critério de sinal; só a Ridge A+F é interpretada; Anchors e contrafactuais são implementações próprias, conferidas com modelos sintéticos; as faixas nulas usam 10 a 20 embaralhamentos.

## Onde estão os números

- Etapa 3: `reports/modeling_summary.md`, `reports/tables/signal_gate.csv`, `paired_comparison.csv`, `tab_new_artists.csv`, `tab_period_transfer.csv`, `chosen_models.csv`.
- Etapa 4: `reports/interpretability_summary_global.md` (permutação, SHAP e períodos) e `reports/interpretability_summary_local.md` (contrafactuais, LIME e Anchors).
- Decisões: `docs/decisions.md`; protocolo: `docs/validation_protocol.md`.
