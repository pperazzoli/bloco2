# Bússola ESG Educação

Aplicação que ranqueia as UFs brasileiras por prioridade de investimento social privado em
educação básica, a partir dos indicadores oficiais da ODS 4, e gera o reporte ESG com a fonte
de cada número. Inclui um assistente com memória que responde perguntas sobre os dados, com
modelo de linguagem rodando na própria máquina.

Projeto organizado segundo o **TDSP** (Team Data Science Process).

---

## Telas

A aplicação rodando, com a API e o assistente no ar.

**Visão geral** — o ciclo do dado ao insight, com os números calculados na hora.

![Visão geral](prints/01_visao_geral.png)

**Indicadores da ODS 4** — o indicador escolhido no mapa, com os filtros na barra lateral.

![Indicadores da ODS 4](prints/02_indicadores_mapa.png)

**Índice de prioridade** — pesos ajustáveis e o ranking das UFs.

![Índice de prioridade](prints/03_indice_prioridade.png)

**Notícias** — nuvem de palavras e termos mais frequentes do corpus raspado.

![Notícias](prints/04_noticias_nuvem.png)

**Coleta ética** — o `robots.txt` de cada site, conferido antes de qualquer download.

![Verificação do robots.txt](prints/05_noticias_robots.png)

**Análise de linguagem** — sentimento das matérias e o tom da cobertura por UF ao lado do índice.

![Análise de linguagem](prints/06_linguagem_corpus.png)

**Assistente ESG** — conversa real com memória: "a primeira delas" e "ela" vêm das perguntas
anteriores, e cada resposta traz a conferência dos números contra os dados.

![Assistente ESG](prints/07_assistente_conversa.png)

**Assistente ESG** — os dados por trás de uma resposta.

![Dados de uma resposta do assistente](prints/08_assistente_dados.png)

**API** — documentação interativa gerada pelo FastAPI.

![Documentação da API](prints/09_api_docs.png)

**Upload e download** — envio de CSV com validação.

![Upload e download](prints/10_upload.png)

---

## Como rodar

No Windows, na pasta do projeto:

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Aplicação:

```powershell
streamlit run app.py
```

Serviço de API, num segundo terminal — usado pelas páginas *Serviço de API*, *Análise de
linguagem* e *Assistente ESG*:

```powershell
uvicorn api:app
```

Assistente: instale o [Ollama](https://ollama.com) e baixe o modelo uma vez (4,9 GB):

```powershell
ollama pull llama3.1:8b
```

Os dados já estão em `data/`, então a aplicação sobe sem coleta. Para atualizar a base, com
internet, rode `python coleta.py` e `python scraping.py`. Para reproduzir a avaliação do
assistente, cerca de 15 minutos: `python avaliar_assistente.py --detalhe`.

---

## Problemas conhecidos e deploy

- **Versão do Python.** Testado no Windows com Python 3.14. O `.python-version` indica 3.12,
  a versão usada no Streamlit Community Cloud.
- **`torch`.** O projeto usa a build de CPU. Se o `pip` não encontrar o pacote, instale-o à
  parte: `pip install torch --index-url https://download.pytorch.org/whl/cpu`.
- **Primeira execução.** Os modelos de sentimento e resumo são baixados do HuggingFace na
  primeira carga, cerca de 2 GB, e depois rodam offline. A primeira pergunta ao assistente
  pode levar até um minuto, porque o Ollama carrega o modelo; as seguintes, de 2 a 25 s.
- **Portas.** Streamlit em 8501, API em 8000 e Ollama em 11434. As páginas que usam a API
  têm um campo para trocar o endereço.
- **Sem API ou sem Ollama.** Só as páginas que dependem deles param, com aviso na tela; as
  outras leem `data/` direto.
- **Streamlit Community Cloud.** Aponte para `app.py`. Lá não há API nem Ollama, então só as
  páginas de dados funcionam, e o `requirements.txt` instala `torch` e `transformers`, que
  essas páginas não usam.
- **Sites dinâmicos.** A raspagem lê os três sites montados em JavaScript pelo feed RSS, em
  vez de automatizar um navegador. A decisão está na seção 1.4 do
  [Data Summary Report](2_data_acquisition/data_summary_report.md).

---

## Estrutura

```
tp1/
├── 1_business_understanding/   Project Charter
├── 2_data_acquisition/         Data Summary Report
├── 3_modeling/                 plano de LLM, escolha dos modelos, assistente com memória
├── 4_deployment/               referência da API
├── 5_customer_acceptance/      relatório final
├── data/                       dados coletados: raw/ e processed/
├── paginas/                    as nove páginas do Streamlit
├── prints/                     telas da aplicação rodando
├── app.py                      ponto de entrada do Streamlit
├── api.py                      serviço FastAPI, 15 rotas
├── nucleo.py                   leitura dos dados e cálculo do índice
├── modelo_llm.py               modelos de linguagem locais
├── assistente.py               memória, contexto de dados e prompt do assistente
├── texto.py                    tratamento de texto e conferência do texto gerado
├── utils.py                    cache e estado de sessão do Streamlit
├── coleta.py                   coleta pelas APIs do IBGE
├── scraping.py                 raspagem das notícias
└── avaliar_assistente.py       avaliação do assistente
```

---

## Páginas

| Página | O que faz |
| --- | --- |
| **Visão geral** | Apresentação, métricas e o ciclo do dado ao insight |
| **Indicadores da ODS 4** | Filtros, ranking, mapa, tabela e comparação entre indicadores |
| **Índice de prioridade** | Pesos ajustáveis, ranking, cesta de UFs e download do reporte ESG |
| **Notícias e nuvem de palavras** | Nuvem, estatísticas e cruzamento entre imprensa e carência |
| **Análise de linguagem** | Sentimento e resumo das matérias com modelos locais |
| **Assistente ESG** | Conversa com memória sobre os dados, com fontes e conferência |
| **Upload e download** | Envio de CSV e download dos arquivos |
| **Serviço de API** | Situação, rotas e explorador da API |
| **Documentação** | Os documentos TDSP do repositório |

---

## Documentação

| Estágio TDSP | Documento |
| --- | --- |
| 1. Business Understanding | [Project Charter](1_business_understanding/project_charter.md) |
| 2. Data Acquisition & Understanding | [Data Summary Report](2_data_acquisition/data_summary_report.md) |
| 3. Modeling | [Plano de uso de LLM](3_modeling/plano_llm.md) · [Escolha do modelo de linguagem](3_modeling/modelo_llm.md) · [Assistente com memória](3_modeling/assistente_llm.md) |
| 4. Deployment | [Referência da API](4_deployment/api_reference.md) |
| 5. Customer Acceptance | [Relatório final](5_customer_acceptance/relatorio_final.md) |

Os mesmos documentos podem ser lidos na página *Documentação* da aplicação. A documentação
interativa da API fica em `http://127.0.0.1:8000/docs`, com o serviço no ar.
