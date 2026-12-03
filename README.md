# Pit stops na Fórmula 1

Projeto acadêmico de Big Data sobre tempos de volta e pit stops na Fórmula 1.

## Objetivo

Investigar como a quantidade e a duração das paradas se relacionam com o desempenho nas corridas e no Mundial de Pilotos. O projeto compara pilotos, equipes, GPs e temporadas, examina o ritmo antes e depois das paradas e avalia como durações excepcionais influenciam as médias.

## Integrantes

| Nº | Nome completo |
|---:|---|
| 1 | Flávio Nery Malaquias |
| 2 | Gabriel Seixas Vostal de Almeida |
| 3 | Iago de Carvalho Damasceno |
| 4 | Ícaro Christenes Silva Ferrari de Mattos |
| 5 | Nicole Flávia de Jesus Dias Santos |

## O que tem no repositório

- [Notebook da análise](AV3_Analise_Pit_Stops_Formula1.ipynb) com o código e os gráficos da última execução.
- [Dependências](requirements.txt) com as versões do ambiente local.
- [Tabelas de resultados](resultados/) com contagens e médias por piloto e corrida, histórico de pilotos em atividade, comparações por equipe e temporada, correlações e tempos de volta antes e depois das paradas.
- [Arquivo compactado de resultados](resultados.rar) com uma cópia anterior de 11 tabelas. A pasta `resultados/` também inclui a tabela de carreira dos pilotos em atividade.

## Ambiente de execução

A execução local foi verificada no Windows com **Python 3.12.14**. As bibliotecas de análise foram **pandas 3.0.1**, **NumPy 2.5.5** e **Matplotlib 3.11.2**. O ambiente de notebook usa **JupyterLab 4.6.7**, **IPython 9.19.1** e **ipykernel 7.4.0**. As versões estão fixadas no [`requirements.txt`](requirements.txt).

No Google Colab, a sessão fornece o ambiente de notebook. A primeira célula usa as bibliotecas disponíveis e instala as que estiverem ausentes.

## Executar no Google Colab

1. Baixe o arquivo `AV3_Analise_Pit_Stops_Formula1.ipynb` pelo GitHub.
2. Abra o [Google Colab](https://colab.research.google.com/), vá em **Arquivo → Fazer upload de notebook** e selecione o arquivo.
3. Em **Ambiente de execução**, escolha **Executar tudo**. A primeira célula instala as dependências que estiverem ausentes e baixa o ZIP da base.
4. Consulte as tabelas e os gráficos no notebook. Os CSVs são gerados na pasta `resultados/` do ambiente de execução.

## Executar localmente

Use Git, Python 3.12 e uma conexão à internet para instalar as dependências e obter a base na primeira execução.

```powershell
git clone https://github.com/gabriel-seixas/dataset-f1-pitstop.git
cd dataset-f1-pitstop
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab
```

No Linux ou macOS, use `python3` para criar o ambiente virtual e `.venv/bin/python` nos dois últimos comandos.

No JupyterLab, abra `AV3_Analise_Pit_Stops_Formula1.ipynb` e escolha **Run → Run All Cells**. As tabelas exportadas aparecem na pasta `resultados/` e contêm os valores utilizados nos gráficos.

Para usar um ZIP já baixado, defina a variável de ambiente `F1_BASE_ZIP` com o caminho absoluto do arquivo antes de abrir o JupyterLab. O notebook verifica o SHA-256 para garantir que usa a mesma versão da base. [Download do ZIP da versão 4](https://www.kaggle.com/api/v1/datasets/download/samuelpombourcq/formula-1-world-championship-1950-2026?datasetVersionNumber=4)

## Ordem de execução

Execute as células do notebook de cima para baixo, tanto no Colab quanto no JupyterLab.

1. Importe as bibliotecas, baixe a base e confira o inventário dos arquivos.
2. Trate os dados e relacione corridas, pilotos, equipes, resultados, voltas e paradas.
3. Calcule os indicadores e gere os gráficos de duração e desempenho.
4. Execute a síntese e a exportação para gravar as tabelas em `resultados/`.

## Base de dados e recorte

A análise utiliza a **versão 4** de *Formula 1 World Championship (1950–2026)*, de Samuel Pombourcq, publicada no Kaggle sob a licença CC BY-NC-SA 4.0. A base foi acessada em **1º de dezembro de 2026**. O identificador no Kaggle é `samuelpombourcq/formula-1-world-championship-1950-2026`. Os tempos de volta disponíveis começam em 1996, e os registros de pit stops começam em 2011. O recorte de 2026 termina no GP do Brasil de 8 de novembro. [Link do dataset original](https://www.kaggle.com/datasets/samuelpombourcq/formula-1-world-championship-1950-2026) · [Licença dos dados](https://creativecommons.org/licenses/by-nc-sa/4.0/)

A duração registrada pode incluir o trânsito pelo pit lane e o tempo de interrupções. Por isso, o notebook apresenta tanto as médias de todas as durações válidas quanto o recorte de até 60 segundos. [Documentação dos registros de pit stop](https://github.com/jolpica/jolpica-f1/blob/main/docs/endpoints/pitstops.md)

## Volume da base e do processamento

A versão 4 da base contém 15 arquivos CSV, com 756.546 registros e 128 variáveis, somadas as colunas de cada tabela. Os CSVs descompactados ocupam 22,55 MB (22.550.100 bytes). O arquivo ZIP baixado ocupa 7,05 MB (7.052.543 bytes). Neste inventário, 1 MB corresponde a 1.000.000 de bytes.

O notebook leu 680.844 registros em seis CSVs, que somam 20,61 MB (19,66 MiB) descompactados. A leitura inicial conferiu todas as 63 colunas desses arquivos. Para o tratamento e as junções, foram mantidas 27 variáveis. A contagem de registros soma as linhas de tabelas de entidades diferentes e exclui os cabeçalhos.

| Arquivo | Registros | Variáveis no CSV | Variáveis usadas | Tamanho (bytes) |
|---|---:|---:|---:|---:|
| `races.csv` | 1.169 | 18 | 5 | 160.859 |
| `drivers.csv` | 835 | 9 | 3 | 77.361 |
| `constructors.csv` | 205 | 5 | 2 | 15.357 |
| `results.csv` | 26.313 | 18 | 7 | 1.412.370 |
| `pit_stops.csv` | 13.029 | 7 | 5 | 463.153 |
| `lap_times.csv` | 639.293 | 6 | 5 | 18.485.801 |
| **Total** | 680.844 | 63 | 27 | 20.614.901 |

O volume efetivamente processado no notebook abrangeu 639.293 tempos de volta válidos e 13.029 paradas em 329 GPs. Após a seleção das voltas de referência, 10.977 paradas puderam ser comparadas quanto ao ritmo antes e depois. Esses recortes fazem parte do volume lido.

A comparação complementar dos campeões, apresentada na seção 5.7 do relatório, usou também o arquivo `driver_standings.csv`, com 35.072 registros, sete variáveis originais, cinco selecionadas e 820.974 bytes. Somando os sete arquivos distintos consultados no estudo, foram 715.916 registros em 21,44 MB descompactados, com 70 variáveis de origem e 32 selecionadas. A comparação de campeões reuniu 322 combinações de piloto e temporada após os filtros.
