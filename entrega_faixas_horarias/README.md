# Previsão de acidentes rodoviários e deteção de picos

O estudo prevê as contagens do dia seguinte em Portugal continental, por região NUTS II, faixa de seis horas e tipo de acidente. Compara os erros de contagem, a capacidade de detetar picos com quatro alertas diários e o contributo da meteorologia ERA5.

## Executar

Abrir o terminal dentro desta pasta. Usar [Python 3.15.2](https://www.python.org/downloads/release/python-3152/) e instalar as dependências fixadas para Windows no ambiente do projeto.

```powershell
python --version
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m notebook
```

No Jupyter, usar **Run All** em cada notebook, por ordem. Depois da instalação, todos os dados e ficheiros necessários estão nesta pasta. Para reproduzir do início, bastam os notebooks, os dois ficheiros de observações e a tabela municipal. Os dados tratados e o relatório já vêm incluídos.

| Notebook | O que faz |
|---|---|
| [01 · Preparação](01_preparacao.ipynb) | Inspeciona datas, tipos e nomes. Junta a NUTS II, constrói o calendário e o histórico, calcula o ERA5 regional e exporta os painéis de treino, validação e teste. |
| [02 · Análise exploratória](02_eda.ipynb) | Explora as contagens, os dias com zero acidentes, os padrões horários, os fins de semana e a relação descritiva com a chuva. |
| [03 · Treino e validação](03_modelos.ipynb) | Ajusta as variantes com dados de 2010–2019, usa 2023 para validação e guarda os modelos e os limiares. |
| [04 · Teste e alertas](04_teste_e_alertas.ipynb) | Aplica os modelos a 2024. Calcula as métricas de contagem, a classificação, as matrizes de confusão e o contributo da meteorologia. |
| [05 · Relatório](05_relatorio.ipynb) | Usa as tabelas e as figuras produzidas para gerar o [PDF final](relatorio/Relatorio_completo_previsao_e_alertas.pdf). |

## Ficheiros

| Pasta | Conteúdo |
|---|---|
| `dados_originais/` | `acidentes.csv.gz`, com o CSV de origem da ANSR comprimido sem perdas, e `meteorologia_diaria_portugal_continental.csv`, com a reanálise diária ERA5. O primeiro notebook lê ambos diretamente. |
| `fontes/` | `municipio_nuts2_2024.csv`, com a região e as coordenadas de cada município continental e as variantes de nomes encontradas. Inclui documentação da ANSR e do ERA5. |
| `dados/` | [Desenvolvimento e validação](dados/desenvolvimento_validacao.csv.gz) e [teste de 2024](dados/teste_2024.csv.gz). Cada painel reúne contagens, calendário, histórico e meteorologia. |
| `modelos/` | Modelos e estatísticas ajustados com o treino, usados no teste de 2024. |
| `relatorio/tabelas/` | Cobertura e perfil horário, estatísticas da EDA, limiares, validação e métricas do teste, incluindo [classificação de picos](relatorio/tabelas/metricas_classificacao_2024.csv). O detalhe da MLP sustenta o exemplo e a cobertura regional no PDF. |
| `relatorio/figuras/` | Gráficos usados no PDF, incluindo as matrizes de confusão. |

## Como ler as contagens e os alertas

- **Unidade.** Uma linha por data civil, NUTS II, tipo de acidente e faixa de seis horas. São 84 situações por dia.
- **Dias sem registos.** Nos anos cobertos, zero significa que não foi registado nenhum acidente nessa combinação. A lacuna de 2020–2022 fica no calendário durante o cálculo do histórico para impedir saltos entre 2019 e 2023.
- **Pico.** A contagem ultrapassa o percentil 90 do treino para a sua região, tipo, faixa e dia da semana. O primeiro inteiro acima desse percentil é o limiar do pico.
- **Alertas.** Cada modelo ordena as 84 situações pelo score. A análise principal avalia as primeiras quatro, com comparações para duas e oito.
- **Meteorologia.** A preparação calcula a média regional a partir das células ERA5 mais próximas dos municípios e dos pesos dados pela fração de acidentes de 2010–2014. Os valores do próprio dia são usados para avaliar o contributo retrospetivo da meteorologia.

## Fontes

- ANSR. [Dicionário dos registos de acidentes](fontes/dicionario_acidentes_origem.md).
- DGT e Eurostat. A correspondência municipal usa a CAOP 2024.1 e as NUTS II de 2024. [CAOP](https://www.dgterritorio.gov.pt/atividades/cartografia/cartografia-tematica/caop) · [Eurostat LAU](https://ec.europa.eu/eurostat/web/nuts/local-administrative-units).
- ERA5, distribuído por Open-Meteo. [Consultas de aquisição da meteorologia](fontes/origem_era5.json).
