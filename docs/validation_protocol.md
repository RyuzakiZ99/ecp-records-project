# Protocolo de validação (Etapa 3)

- **Dados:** 951 músicas elegíveis (`usable_for_supervised`).
- **Alvo:** `log1p(streams)` menos a curva da idade (curva suave de `log1p(idade em dias)`, 6 nós, ajustada só no treino do fold).
- **Conjuntos:** A (10 atributos musicais), F (`artist_prior_songs` em log1p e `artist_count`), A+F. Referência sem ajuste: T (idade), P (período), B e C.
- **Fora dos modelos explicados:** ano, período, idade, nome da música, playlists e charts.
- **Divisões:** semente 42, 5 folds x 3 repetições, iguais para todos os modelos (`reports/tables/cv_folds.json`). Por música (`song_group`) e por artista (`main_artist`; a maior componente de colaborações cobre 48.3% das músicas).
- **Modelos:** constante, Ridge (11 alphas), árvore (profundidade 2-3, folha 40-60) e floresta (300 árvores, folha 10, metade das colunas, sem busca). Busca por CV interna agrupada, dentro do treino. A curva da idade é a do treino externo também na CV interna.
- **Métricas:** MAE, R² e Spearman no alvo ajustado; AUC para "acima da mediana do alvo ajustado no treino".
- **Incerteza:** bootstrap de artista (2000) sobre a perda por música; Holm por hipótese e cenário.
- **Teste nulo:** bloco de atributos embaralhado 200 vezes, CV da repetição 0 refeita com a busca de hiperparâmetros.
- **Critério de sinal:** IC do ganho acima de zero e p do teste nulo < 0,05, nas duas validações.
- **Categorias desconhecidas:** one-hot com `handle_unknown="ignore"`; no conjunto C, artistas com menos de 3 músicas no treino viram "outros".
