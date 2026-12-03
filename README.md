# ECP Records

## Projeto

Projeto de análise de dados musicais utilizando informações sobre as músicas mais populares do Spotify em 2023.

**Fonte dos dados:** [Top Spotify Songs 2023 – Kaggle](https://www.kaggle.com/datasets/nelgiriyewithana/top-spotify-songs-2023)

**Documentação:**
- [Proposição inicial](./docs/proposition.md)
- [Roteiro do projeto](./docs/roadmap.md)
- [Dicionário de dados](./docs/data.md)


## Configuração do ambiente

O projeto utiliza um ambiente virtual Python (`.venv`) para isolar suas dependências.

É necessário ter o Python 3.10 instalado.

### Windows (PowerShell)

Na raiz do projeto, execute:

```powershell
.\scripts\windows\setup_env.ps1
```

Para ativar o ambiente posteriormente:

```powershell
.\.venv\Scripts\Activate.ps1
```

### Linux

Na raiz do projeto, execute:

```bash
chmod +x scripts/linux/setup_env.sh
./scripts/linux/setup_env.sh
```

Para ativar o ambiente posteriormente:

```bash
source .venv/bin/activate
```

## Executando os notebooks

Após configurar e ativar o ambiente, execute:

```bash
jupyter notebook
```

Selecione o kernel `Python (ECP-Records)` ao abrir um notebook.

Os notebooks ficam em `notebooks/` e devem ser executados em ordem, porque cada um lê as saídas do anterior:

| Notebook | Etapa | Conteúdo |
| --- | --- | --- |
| `01_preparacao_dos_dados` | 1 | Auditoria, limpeza e colunas derivadas |
| `02_analise_exploratoria` | 2 | Alvo ajustado pela idade, correlações, artistas e períodos |
| `03_modelagem_e_validacao` | 3 | Comparação de modelos, teste nulo, critério de sinal e modelos escolhidos |
| `04_interpretabilidade_global` | 4 | Importância por permutação, SHAP e consistência por período |
| `05_interpretabilidade_local` | 4 | Contrafactuais, LIME e Anchors, música por música |
| `06_conclusao` | 5 | Resposta à pergunta de pesquisa (`reports/final_report.md`), só a partir das tabelas |

## Dependências

As bibliotecas e suas respectivas versões estão especificadas em [`requirements.txt`](./requirements.txt).

Para instalar as dependências manualmente:

```bash
pip install -r requirements.txt
```

