# Pit stops na Fórmula 1

Projeto acadêmico de Big Data que usa Python, pandas e Matplotlib para relacionar registros de pit stops, tempos de volta e resultados de corrida. O notebook inclui a preparação dos dados, as comparações e os gráficos.

## O que tem no repositório

- [Notebook da análise](AV3_Analise_Pit_Stops_Formula1.ipynb) com o código e os gráficos da última execução.
- [Tabelas de resultados](resultados/) com contagens e médias por piloto e corrida, histórico de pilotos em atividade, comparações por equipe e temporada, correlações e tempos de volta antes e depois das paradas.
- [Arquivo compactado de resultados](resultados.rar) com uma cópia anterior de 11 tabelas. A pasta `resultados/` também inclui a tabela de carreira dos pilotos em atividade.

## Executar no Google Colab

1. Baixe o arquivo `AV3_Analise_Pit_Stops_Formula1.ipynb` pelo GitHub.
2. Abra o [Google Colab](https://colab.research.google.com/), vá em **Arquivo → Fazer upload de notebook** e selecione o arquivo.
3. Em **Ambiente de execução**, escolha **Executar tudo**. A primeira célula instala as dependências que estiverem ausentes e baixa o ZIP da base.
4. Consulte as tabelas e os gráficos no notebook. Os CSVs são gerados na pasta `resultados/` do ambiente de execução.

## Executar localmente

Use Git, Python 3.11 ou superior e uma conexão à internet para a primeira execução.

```powershell
git clone https://github.com/gabriel-seixas/dataset-f1-pitstop.git
cd dataset-f1-pitstop
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install jupyterlab "pandas>=2,<4" "matplotlib>=3.7,<4"
.\.venv\Scripts\python.exe -m jupyterlab
```

No Linux ou macOS, use `python3` para criar o ambiente virtual e `.venv/bin/python` nos dois últimos comandos.

No JupyterLab, abra `AV3_Analise_Pit_Stops_Formula1.ipynb` e escolha **Run → Run All Cells**. As tabelas exportadas aparecem na pasta `resultados/` e contêm os valores utilizados nos gráficos.

Para usar um ZIP já baixado, defina a variável de ambiente `F1_BASE_ZIP` com o caminho absoluto do arquivo antes de abrir o JupyterLab. O notebook verifica o SHA-256 para garantir que usa a mesma versão da base. [Download do ZIP da versão 4](https://www.kaggle.com/api/v1/datasets/download/samuelpombourcq/formula-1-world-championship-1950-2026?datasetVersionNumber=4)

## Base de dados e recorte

A análise utiliza a versão 4 de *Formula 1 World Championship (1950–2026)*, de Samuel Pombourcq, publicada no Kaggle sob a licença CC BY-NC-SA 4.0. Os tempos de volta disponíveis começam em 1996, e os registros de pit stops começam em 2011. O recorte de 2026 termina no GP do Brasil de 8 de novembro. [Base no Kaggle](https://www.kaggle.com/datasets/samuelpombourcq/formula-1-world-championship-1950-2026) · [Licença dos dados](https://creativecommons.org/licenses/by-nc-sa/4.0/)

A duração registrada pode incluir o trânsito pelo pit lane e o tempo de interrupções. Por isso, o notebook apresenta tanto as médias de todas as durações válidas quanto o recorte de até 60 segundos. [Documentação dos registros de pit stop](https://github.com/jolpica/jolpica-f1/blob/main/docs/endpoints/pitstops.md)
