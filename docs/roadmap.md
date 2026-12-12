# Roteiro do projeto — ECP Records

## 1. Pergunta de pesquisa

> Entre as músicas desta base, quais atributos musicais, e quais combinações deles, estão associados a mais reproduções **do que o esperado para a idade da música**? Quanto a fama do artista acrescenta a esses atributos?

O objetivo é investigar padrões e construir modelos interpretáveis para explicar e prever diferenças de popularidade **dentro da amostra disponível**, usando `streams` como indicador operacional de popularidade.

Este roteiro refina a proposta registrada em [proposition.md](./proposition.md). Ele segue duas respostas da proposta:

- **Q5 (hipótese):** uma combinação de fatores musicais, junto com o "efeito fama", leva ao sucesso.
- **Q5.5 (modelagem):** usar ao máximo os atributos musicais e depender o mínimo possível de atributos não musicais, como ano de lançamento e idade da música.

### Como a Q5.5 entra no desenho

- Os **atributos musicais são os preditores principais** e o foco de todas as explicações.
- Ano, período e idade **deixam de ser preditores**. A idade é usada só para ajustar o alvo: o modelo tenta explicar quanto a música ficou acima ou abaixo do esperado para a idade dela.
- A **fama** é um bloco separado, acrescentado depois, para medir o que soma aos atributos musicais.

Não basta apagar a idade. `streams` é acumulado, e músicas antigas tiveram mais tempo para acumular. Sem o ajuste, um atributo musical que mudou ao longo dos anos recebe o efeito do tempo: no notebook 02, a correlação de `danceability_%` com o alvo passa de −0,08 para +0,07 quando o ano é controlado.

### Por que o desenho anterior foi revisto

Resultados dos notebooks 02 e 03, sem "Que Vuelvas" (951 músicas). Ganho = redução de MAE sobre a constante, que no alvo ajustado equivale a prever só pela idade.

| Evidência | CV por música | CV por artista |
| --- | --- | --- |
| MAE da constante (alvo sem ajuste) | 0,881 | 0,881 |
| MAE do conjunto B (A + período + quantidade de artistas) | 0,618–0,619 | 0,626 |
| MAE só com a média do período | 0,620 | 0,622 |
| MAE só com a idade em dias (curva suave) | 0,581 | 0,585 |
| A no alvo ajustado (Ridge, árvore, floresta) | −0,7% a +0,7% | −1,2% a +0,1% |
| F no alvo ajustado | −0,1% a +0,2% | −2,9% a −0,2% |
| A+F no alvo ajustado | −0,4% a +1,8% | −1,9% a +0,1% |
| A+F sem ajustar a idade (sensibilidade) | +2,9% a +5,7% | +1,4% a +4,5% |

- O ganho de B vem do período: só a média do período já chega ao mesmo MAE.
- Nenhum conjunto passou no critério de sinal da seção 5 (ver `reports/modeling_summary.md`). O melhor caso, a floresta A+F na CV por música, não se repete com artistas novos.
- Sem o ajuste, a fama parece ajudar, mas boa parte disso é efeito da idade.

### Limites da pergunta

- A base contém músicas já populares. Sem exemplos de músicas pouco populares, não podemos determinar o que separa um sucesso de um fracasso.
- Associação não implica causalidade: uma característica associada a mais streams não necessariamente produzirá mais streams se for alterada.
- Previsões e explicações do modelo não constituem uma receita garantida de sucesso.
- O sinal musical esperado é pequeno. O desenho dá aos atributos musicais a melhor chance de aparecer, mas não garante que exista uma fórmula.
- "Acima do esperado para a idade" é uma comparação entre músicas já populares, não uma medida absoluta de sucesso.
- A identidade do artista não mede diretamente sua fama. A base não tem audiência prévia, então a fama só pode ser aproximada (ver seção 2).
- A base reúne músicas populares em 2023, mas inclui lançamentos de 1930 a 2023. Apenas 175 dos 953 registros têm lançamento em 2023.
- É necessário confirmar na fonte a data de coleta e se `streams` representa reproduções acumuladas ou de um período específico. Não assumir que são apenas reproduções de 2023.

## 2. Hipóteses e desenho dos experimentos

1. Os atributos musicais predizem a popularidade ajustada pela idade melhor que uma previsão constante.
2. As **combinações** de atributos musicais (interações e relações não lineares) predizem melhor que a soma de efeitos lineares.
3. A fama do artista acrescenta informação aos atributos musicais.
4. Os padrões musicais se mantêm para artistas não vistos no treinamento e entre períodos de lançamento.

### Alvo

- **Principal:** `log1p(streams)` menos o valor esperado para a idade. O valor esperado vem de uma curva suave de `log1p(idade em dias)`, ajustada **somente no treino** de cada fold.
- **Secundário, para Anchors e contrafactuais:** acima ou abaixo da mediana do alvo ajustado, com a mediana calculada no treino.
- **Sensibilidade:** `log1p(streams)` sem ajuste e ajuste por período em vez de idade.

Como a mesma curva é subtraída do valor real e da previsão, o MAE no alvo ajustado é igual ao MAE da previsão completa (curva da idade + modelo musical). As comparações continuam na escala log.

### Conjuntos de variáveis

| Experimento | Variáveis explicativas | Alvo | Objetivo |
| --- | --- | --- | --- |
| **A — Musical (principal)** | BPM, tonalidade, modo, dançabilidade, valência, energia, acústica, instrumentalidade, vivacidade e proporção de fala | Ajustado | Medir o sinal dos atributos musicais (H1, H2 e H4) |
| **F — Fama** | Presença anterior do artista e quantidade de artistas | Ajustado | Medir a fama isolada |
| **A+F — Musical + fama** | Variáveis de A e de F | Ajustado | Testar a hipótese da Q5 (H3) |
| T — Tempo (referência) | Idade da música | Sem ajuste | Mostrar quanto o tempo explica sozinho |
| B e C (auxiliares) | Conjuntos já avaliados: A + período + quantidade de artistas; B + identidade do artista | Sem ajuste | Manter a comparação com os resultados anteriores |

As explicações da Etapa 4 usam A e A+F. T, B e C aparecem só como referência.

### Como aproximar a fama

- **Presença anterior:** número de músicas do artista na base lançadas **antes** da música analisada, em `log1p`. Excluir versões da mesma música e, em colaborações, usar o artista com maior contagem.
- A contagem usa apenas nomes e datas. Não usar a média de streams do artista, que vazaria o alvo.
- A contagem é zero em 39% das músicas e tem correlação de −0,45 com a idade (notebook 02). Por isso só deve ser avaliada com o alvo ajustado.
- A presença na base já reflete popularidade em 2023. Tratar como aproximação, nunca como efeito causal da fama.

### Outras regras

Não usar nome da música como preditor. Tratar tonalidade como categoria, sem atribuir uma ordem numérica arbitrária às notas.

Playlists e charts ficam fora dos modelos principais: podem refletir o próprio sucesso e não estar disponíveis antes dele. Caso sejam analisados, criar um experimento separado sobre exposição e popularidade, sem apresentá-lo como uma fórmula de composição musical.

## 3. Etapa 1 — Auditar e preparar os dados

Fonte local: [spotify-2023.csv](../dataset/spotify-2023.csv).

### Achados da inspeção inicial

| Achado | Ação |
| --- | --- |
| 953 registros e 24 colunas | Criar um dicionário de dados e conferir os significados na fonte |
| Arquivo não é UTF-8; leitura realizada com `cp1252` | Definir explicitamente a codificação e verificar os nomes importados |
| Um valor inválido em `streams` | Inspecionar e corrigir somente com fonte verificável; caso contrário, excluir esse registro da modelagem supervisionada e registrar a decisão |
| 95 valores vazios em `key` | Investigar a origem da ausência; não substituir automaticamente por `C`, embora essa tonalidade não apareça nos valores preenchidos |
| 50 valores vazios em `in_shazam_charts` | Tratar como ausentes, sem assumir que significam zero |
| Contagens com separador de milhares, como `"2,445"` | Normalizar os separadores antes da conversão numérica |
| Quatro pares repetidos de nome da música + artistas | Conferir versões e diferenças entre registros antes de deduplicar |
| "Que Vuelvas" com 2.762 streams; a segunda menor música tem 1,37 milhão. O valor já está assim no CSV original, e a música consta em 763 playlists do Spotify | **Decidido:** excluída da modelagem (`docs/decisions.md`); a sensibilidade com ela fica no notebook 03 |
| "Jhoome Jo Pathaan" com 1,37 milhão de streams, cerca de 6,5 desvios-padrão abaixo do esperado para a idade | **Pendente:** mantida na modelagem; o notebook 03 mede a sensibilidade sem ela |
| 105 registros com `ï¿½` (ou `ï¿`) nos nomes, alguns truncados | **Feito:** checagem ampliada; grafias de um mesmo artista unificadas quando a própria base confirma |

### Tarefas

- [ ] Documentar a fonte, a coleta e o significado das variáveis.
- [ ] Conferir tipos, valores ausentes, datas, faixas e possíveis duplicatas.
- [ ] Registrar quantos registros são corrigidos, excluídos ou mantidos e por quê.
- [ ] Preservar o CSV original e tornar a limpeza reproduzível.
- [ ] Definir o tratamento das categorias e valores ausentes.
- [ ] Calcular a idade em dias e a presença anterior do artista, depois de resolver duplicatas e grafias.
- [ ] Registrar as decisões em `docs/decisions.md`, que ainda precisa ser criado.

**Entregável:** diagnóstico de qualidade, dicionário de dados e processo reproduzível de limpeza.

## 4. Etapa 2 — Análise exploratória

- [ ] Comparar a distribuição de `streams` na escala original e em `log1p(streams)`.
- [ ] Visualizar as distribuições dos atributos musicais e possíveis valores extremos.
- [ ] Examinar a relação entre idade e streams e escolher a forma da curva de ajuste.
- [ ] Calcular correlações de Spearman entre atributos musicais e o alvo, antes e depois do ajuste pela idade, e destacar as que mudam de sinal.
- [ ] Explorar combinações de atributos musicais (por exemplo, dançabilidade × valência), limitando a lista de pares antes de olhar o resultado.
- [ ] Examinar correlações entre os próprios atributos, para identificar redundância.
- [ ] Usar gráficos de dispersão para investigar relações não lineares.
- [ ] Comparar o alvo ajustado por tonalidade e modo.
- [ ] Comparar a presença anterior do artista com a idade e com o alvo ajustado.
- [ ] Investigar a concentração de registros por artista.
- [ ] Verificar se padrões aparentes mudam entre períodos de lançamento ou são dominados por poucos artistas.

Quando houver comparações inferenciais, reportar tamanho de efeito e incerteza, não apenas valores-p. Considerar testes de permutação e intervalos por bootstrap. Se forem testadas várias hipóteses simultaneamente, aplicar uma correção para comparações múltiplas, como Holm.

Considerar a dependência entre músicas do mesmo artista nas reamostragens. Resultados exploratórios descrevem a amostra selecionada, não todas as músicas do Spotify.

**Entregável:** gráficos e síntese das evidências, limitações e hipóteses que merecem modelagem.

## 5. Etapa 3 — Modelagem e validação

### Alvo e modelos iniciais

Usar regressão do alvo ajustado pela idade, definido na seção 2. A escala log reduz a assimetria de `streams`, sem exigir um corte arbitrário entre músicas “populares” e “não populares”.

Comparar:

1. **Baseline constante:** mediana do alvo ajustado no treinamento. Equivale a prever só pela idade.
2. **Regressão Ridge:** efeitos lineares e somados (H1).
3. **Árvore de decisão rasa:** regras legíveis usando só atributos musicais.
4. **Floresta aleatória:** interações e relações não lineares, para testar H2 contra a Ridge. SHAP, LIME e Anchors são mais úteis nela do que em uma árvore já legível.

Começar por A. Adicionar F e A+F depois de estabelecer essa comparação. Deixar redes neurais para uma extensão posterior, somente se houver justificativa experimental.

Cuidados com a árvore: profundidade até 3, pelo menos 40 músicas por folha e nenhuma variável de tempo entre os candidatos a nó. Não interpretar limiares ao pé da letra nem ajustar a árvore em busca de um desenho mais bonito.

### Protocolo de avaliação

- [ ] Fixar a semente aleatória e usar as mesmas divisões para comparar modelos e conjuntos de variáveis.
- [ ] Ajustar a curva da idade, a imputação, a codificação e a normalização somente nos dados de treinamento de cada fold.
- [ ] Conferir que o alvo ajustado não guarda relação relevante com a idade no teste.
- [ ] Impedir que registros duplicados da mesma música apareçam simultaneamente no treino e no teste.
- [ ] Usar validação cruzada para medir o desempenho em músicas não usadas no ajuste, distinguindo esse cenário da generalização para novos artistas.
- [ ] Fazer também avaliação por artista, tratando colaborações para evitar artistas compartilhados entre treino e teste; documentar a viabilidade e as limitações desse agrupamento. Medir também o desempenho só nas músicas de teste sem nenhum artista no treino.
- [ ] Definir explicitamente como o modelo trata artistas e categorias desconhecidos.
- [ ] Se houver ajuste de hiperparâmetros, fazê-lo sem consultar os dados usados na avaliação final.
- [ ] Comparar o ganho sobre o baseline e a variação de desempenho entre folds.
- [ ] Comparar cada modelo com um teste nulo: embaralhar as linhas dos atributos musicais e refazer o ajuste.
- [ ] Estimar a incerteza por bootstrap de artista e corrigir por Holm quando várias hipóteses forem testadas.
- [ ] Avaliar H4 também por período: treinar sem um período e medir nele a ordenação (Spearman), quando houver músicas suficientes. Ajustar a idade dentro do período testado, pois a curva não pode ser extrapolada.
- [ ] Repetir os resultados principais com e sem "Que Vuelvas" e com as duas formas de ajuste do tempo.

Métricas:

- **MAE na escala log:** erro absoluto médio no alvo ajustado.
- **R² no alvo ajustado:** parcela explicada da variação que sobra depois da idade; pode ser negativo.
- **Spearman entre previsão e alvo ajustado:** qualidade da ordenação.
- **AUC no alvo secundário:** 0,5 equivale ao acaso.

### Critério para passar à Etapa 4

Um conjunto tem sinal se superar o baseline nas duas formas de validação **e** o teste nulo. Se não tiver, os métodos da Etapa 4 ainda podem ser aplicados, mas como **análise exploratória do modelo**, com esse aviso em cada resultado. Não trocar de alvo, conjunto ou modelo até encontrar um que pareça significativo.

Quem não passa é classificado para a Etapa 5, sem mudar o critério: **fraco** (teste nulo com p < 0,05 nas duas validações, mas o IC do ganho inclui zero), **instável** (p < 0,05 em só uma) ou **indistinguível do acaso** (em nenhuma). Ver notebook 03, seção 6.

Nenhum ganho de F, A+F ou C deve ser chamado de “efeito causal da fama”. Também não se deve confundir generalização para novos artistas com generalização para outros anos.

**Entregável:** tabela comparativa de desempenho, protocolo de validação e análise dos ganhos de cada grupo de variáveis.

## 6. Etapa 4 — Interpretabilidade

Aplicar os métodos a **um único modelo**, o escolhido no fim da Etapa 3 (notebook 03, seção 10): entre os modelos com atributos musicais (A ou A+F), o de melhor nível de sinal e, nele, o de maior ganho na pior das duas validações. Com os resultados atuais, é a **Ridge A+F**. O desempenho da Etapa 3 é informado ao lado de cada explicação. Combinações (H2) e fama (H3) são respondidas pelas comparações entre modelos da Etapa 3, não pela interpretação.

1. **Importância por permutação:** medir, em dados de avaliação, quais atributos contribuem para a previsão. Permutar cada atributo musical e também os grupos inteiros (musicais × fama).
2. **SHAP:** estudar explicações globais e exemplos individuais. Mostrar o ranking dos atributos, a dependência e a parte da atribuição que vem da fama. Um valor φ multiplica por cerca de e^φ os streams esperados para a idade.
3. **LIME e Anchors:** como extensão, comparar explicações locais, estabilidade e cobertura. Anchors usa o alvo secundário, e a precisão de cada regra deve ser comparada com a proporção base da classe.
4. **Contrafactuais e recourse:** explorar alterações plausíveis que mudem a previsão de “abaixo” para “acima do esperado”, respeitando limites dos atributos e dependências entre características. Somente atributos musicais podem mudar; idade e fama ficam fixas. LIME e Anchors explicam o modelo inteiro, com a fama.

Em todos, verificar se o resultado se repete entre folds e entre as duas validações (por música e por artista), e compará-lo ao de um modelo treinado com os atributos musicais embaralhados (fama intacta).

Explicações por música (beeswarm, dependência, casos individuais, LIME, Anchors e contrafactuais) usam o **modelo do fold em que a música ficou no teste**. O modelo ajustado com todas as músicas memoriza parte delas, e explicá-lo seria explicar essa memorização. Um atributo só é chamado de consistente se, nas duas validações, ficar acima do nulo da permutação e tiver a mesma direção em todos os modelos de fold, e essa direção for a mesma nas duas validações.

Nos contrafactuais, evitar combinações fora do suporte dos dados. Uma mudança na previsão não garante uma mudança real nos streams.

Importâncias e explicações podem ser afetadas por atributos correlacionados; interpretá-las como comportamento do modelo, não como prova de causalidade.

**Entregável:** explicações globais, alguns casos individuais e avaliação crítica da estabilidade e plausibilidade dos resultados.

## 7. Etapa 5 — Responder à pergunta de pesquisa

Organizar a conclusão em torno de:

- Quanto os atributos musicais explicam além do esperado para a idade da música?
- Combinações de atributos musicais explicam mais que os efeitos isolados?
- Quanto a fama acrescenta aos atributos musicais, e com que limitações de medida?
- Quais padrões musicais são consistentes entre modelos, divisões dos dados e períodos?
- O desempenho se mantém para artistas não vistos?
- O que os métodos de interpretabilidade permitem explicar — e o que permanece incerto?

A resposta à Q4 (“existe uma fórmula global para fazer música?”) deve separar três resultados possíveis: sinal musical consistente, sinal fraco ou instável, e nenhum sinal distinguível do acaso. A classificação de cada conjunto e modelo está em `reports/tables/signal_gate.csv` (coluna `nivel`). "Não passou no critério" não é o mesmo que "nenhum sinal".

A conclusão deve ser proporcional à evidência. Encontrar pouco sinal preditivo também é um resultado válido. Não apresentar uma regra universal de sucesso nem uma relação causal que o desenho observacional não permite estabelecer.

## 8. Próximo marco de execução

Os notebooks 01 a 06 seguem este desenho:

1. **Notebook 01 (`01_preparacao_dos_dados`):** "Que Vuelvas" excluída, grafias de artista unificadas, idade em dias e presença anterior calculadas; decisões em `docs/decisions.md`.
2. **Notebook 02 (`02_analise_exploratoria`):** curva da idade escolhida, correlações e combinações no alvo ajustado.
3. **Notebook 03 (`03_modelagem_e_validacao`):** comparação de modelos em A, F e A+F, teste nulo, critério de sinal, transferência entre períodos, sensibilidade e o modelo escolhido para a Etapa 4 (seção 10, `reports/tables/chosen_models.csv`; hoje, Ridge A+F).
4. **Notebook 04 (`04_interpretabilidade_global`):** permutação e SHAP no modelo escolhido, como análise exploratória, porque nenhum modelo passou no critério de sinal, e a consistência dos atributos por período e sem os maiores artistas.
5. **Notebook 05 (`05_interpretabilidade_local`):** contrafactuais e recourse, LIME e Anchors do modelo escolhido, sobre os **modelos de fold** (cada música explicada pelo modelo em que ficou no teste). O modelo final de `reports/models/final_models_adjusted.joblib` memoriza parte do treino (notebook 04, seção 3.5) e fica só para as barras globais de SHAP.
6. **Notebook 06 (`06_conclusao`):** resposta à pergunta de pesquisa (Etapa 5) em `reports/final_report.md`, montada só a partir das tabelas dos notebooks 03 a 05.

Próximo passo: revisar com o grupo o texto de `reports/final_report.md`, decidir as pendências de `docs/decisions.md` ("Em aberto") e atualizar os checkboxes das seções 3 a 5 deste roteiro.

As hipóteses foram renumeradas em relação ao desenho anterior:

| Hipótese antiga | Situação |
| --- | --- |
| H1 — atributos musicais × constante | Continua como H1, agora no alvo ajustado |
| H2 — o período acrescenta informação | Já respondida; virou o controle de tempo |
| H3 — a identidade do artista acrescenta | Substituída pela fama (nova H3); a identidade fica no conjunto C, auxiliar |
| H4 — artistas não vistos | Continua como H4, ampliada para períodos |
| — | Nova H2: combinações de atributos musicais |

**Extensão opcional:** incluir uma base externa com músicas pouco populares e os mesmos atributos. Permitiria estudar o que separa um sucesso de um fracasso, mas exige conferir a compatibilidade das variáveis.

Não é necessário implementar todos os métodos de interpretabilidade de uma vez.
