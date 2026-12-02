# Registro de decisões

| Data | Decisão | Motivo | Onde entra |
| --- | --- | --- | --- |
| 2026-11-25 | Excluir "Que Vuelvas" (linha 125 do CSV) da modelagem | `streams` = 2.762, incompatível com uma música presente em 763 playlists do Spotify; valor não confirmado na fonte | Notebook 01, `MANUAL_EXCLUSIONS`. O registro continua no arquivo limpo, para a análise de sensibilidade |
| 2026-11-25 | Usar ano, período e idade só para ajustar o alvo, nunca como preditores dos modelos explicados | Q5.5 da proposta | Roadmap, seções 1 e 2; notebooks 02 a 04 |
| 2026-11-25 | Aproximar a fama pelo número de músicas do artista na base lançadas antes da analisada | Única aproximação disponível que não usa `streams` nem lançamentos posteriores | Notebook 01, `artist_prior_songs`. A contagem total (`artist_total_songs`) é só sensibilidade |
| 2026-11-25 | Aplicar na Etapa 4 apenas permutação, SHAP, LIME/Anchors e contrafactuais/recourse | Escolha do grupo; regras da árvore e ALE/PDP ficam fora | Roadmap, seção 6 |
| 2026-11-25 | Unificar grafias de artista corrompidas ou truncadas somente quando a própria base confirma a identidade | As grafias definem os grupos por artista e a contagem de fama | Notebook 01, `ARTIST_FIXES` |
| 2026-12-02 | LIME pela biblioteca `lime`; Anchors e contrafactuais implementados no notebook 05 | As bibliotecas de referência trazem dependências pesadas (`alibi`: `spacy` e `transformers`; `dice-ml`: `xgboost` e `lightgbm`) ou conflitam com o numpy fixado (`anchor-exp` exige `spacy`). As implementações seguem os artigos e são conferidas com modelos sintéticos | Notebook 05; `requirements.txt` |
| 2026-12-02 | Alvo secundário de Anchors e contrafactuais: previsão acima da mediana do alvo ajustado no treino | Definição do roadmap (seção 2); a mediana divide as previsões dos modelos em 42% a 50% "acima" | Notebook 05, `CUT` |

## Em aberto

- **Duplicatas não exatas (10 linhas, 5 músicas):** hoje ficam na base, marcadas, e sempre do mesmo lado da validação (`song_group`). Falta decidir se alguma sai.
- **"Jhoome Jo Pathaan" (linha 395 do CSV):** 1.365.184 streams, cerca de 6,5 desvios-padrão abaixo do esperado para a idade. Hoje fica na modelagem; os notebooks medem a sensibilidade sem ela.
- Confirmar na fonte o significado de `streams` e a codificação das colunas de charts.
