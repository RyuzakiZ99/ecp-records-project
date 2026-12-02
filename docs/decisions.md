# Registro de decisões

| Data | Decisão | Motivo | Onde entra |
| --- | --- | --- | --- |
| 2026-11-25 | Excluir "Que Vuelvas" (linha 125 do CSV) da modelagem | `streams` = 2.762, incompatível com uma música presente em 763 playlists do Spotify; valor não confirmado na fonte | Notebook 01, `MANUAL_EXCLUSIONS`. O registro continua no arquivo limpo, para a análise de sensibilidade |
| 2026-11-25 | Usar ano, período e idade só para ajustar o alvo, nunca como preditores dos modelos explicados | Q5.5 da proposta | Roadmap, seções 1 e 2; notebooks 02 a 04 |
| 2026-11-25 | Aproximar a fama pelo número de músicas do artista na base lançadas antes da analisada | Única aproximação disponível que não usa `streams` nem lançamentos posteriores | Notebook 01, `artist_prior_songs`. A contagem total (`artist_total_songs`) é só sensibilidade |
| 2026-11-25 | Aplicar na Etapa 4 apenas permutação, SHAP, LIME/Anchors e contrafactuais/recourse | Escolha do grupo; regras da árvore e ALE/PDP ficam fora | Roadmap, seção 6 |
| 2026-11-25 | Unificar grafias de artista corrompidas ou truncadas somente quando a própria base confirma a identidade | As grafias definem os grupos por artista e a contagem de fama | Notebook 01, `ARTIST_FIXES` |
| 2026-12-02 | Na CV por artista, unir o grupo do artista principal ao `song_group` | "Snow On The Beach" tem duas linhas com artista principal diferente (Lana Del Rey e Taylor Swift) e caía sempre em lados opostos, contra a regra do roadmap (seção 5) | Notebook 03, `artist_groups`; grupos em `reports/tables/cv_groups.csv` |
| 2026-12-02 | Medir a CV por artista também só nas músicas de teste sem nenhum artista no treino | O agrupamento por artista principal deixa participações (feat.) dos dois lados; a H4 precisa do número | Notebook 03, seção 4.1 |
| 2026-12-02 | Trocar o `GroupKFold` da busca interna de hiperparâmetros por folds de `make_splits` (notebooks 03 e 04) | O `GroupKFold` desempata grupos de mesmo tamanho com uma ordenação que muda entre processadores; o mesmo código deu hiperparâmetros e resultados diferentes em duas máquinas (previsões da árvore diferindo em até 1,1 em log) | Notebook 03, `inner_cv`; notebook 04, `fit_null` |
| 2026-12-02 | Fazer o teste nulo (03) e a faixa nula da permutação (04) nas 3 repetições, não só na repetição 0 | Com uma repetição, o p dependia da partição: na CV por artista, o ganho da Ridge A foi +0,63% na repetição 0 e −0,22% na 2, e o p nulo passou de 0,005 para 0,94 só por mudar as partições | Notebook 03, `cv_gain`; notebook 04, `null_perm` |
| 2026-12-02 | Classificar quem não passa no critério de sinal em fraco, instável ou indistinguível do acaso | A Etapa 5 pede três resultados, e "não passou" não é "nenhum sinal". Definido depois de ver os resultados; o critério de sinal não muda | Notebook 03, seção 6 (`nivel`) |
| 2026-12-02 | Explicações por música (beeswarm, dependência, direção, casos individuais e o notebook 05) usam o modelo do fold em que a música ficou no teste | A floresta final memoriza: correlação entre previsão e alvo de 0,70 dentro da amostra contra 0,11 fora (floresta A). Em "Jhoome Jo Pathaan", o modelo final prevê −0,37 e o do fold, +0,21 | Notebook 04, seções 3.2 a 3.5; `reports/tables/shap_values_oof.csv` |
| 2026-12-02 | Chamar um atributo de consistente só se ficar acima do nulo da permutação na Ridge e na floresta, com a mesma direção fora da amostra, nas duas validações em separado | O nulo do \|SHAP\| no modelo final é medido dentro da amostra e é instável na Ridge | Notebook 04, seção 3.3 |

## Em aberto

- **Duplicatas não exatas (10 linhas, 5 músicas):** hoje ficam na base, marcadas, e sempre do mesmo lado da validação (`song_group`). Falta decidir se alguma sai.
- **"Jhoome Jo Pathaan" (linha 395 do CSV):** 1.365.184 streams, cerca de 6,5 desvios-padrão abaixo do esperado para a idade. Hoje fica na modelagem; os notebooks medem a sensibilidade sem ela.
- Confirmar na fonte o significado de `streams` e a codificação das colunas de charts.
