# Aplicativo de Graficos CDI

Este projeto coleta dados da taxa CDI a partir da API publica do Banco Central do Brasil, gera uma pequena serie simulada com variacoes da taxa e salva um grafico em imagem.

## O que o aplicativo faz

- Consulta a serie `4392` do Banco Central.
- Pega o valor mais recente da taxa CDI.
- Gera 10 registros simulados com pequenas variacoes.
- Salva os dados no arquivo `taxa-cdi.csv`.
- Gera um grafico de linha com a variacao da taxa.
- Salva o grafico como arquivo `.png`.

## Arquivos do projeto

- `analise.py`: script principal do aplicativo.
- `taxa-cdi.csv`: arquivo com os dados de data, hora e taxa.
- `grafico_cdi.png`: grafico gerado pelo script.
- `grafico2.png`: outro grafico salvo no projeto.

## Requisitos

Para executar o projeto, e necessario ter o Python instalado e as bibliotecas abaixo:

```bash
pip install requests pandas seaborn
```

## Como executar

No terminal, dentro da pasta do projeto, execute:

```bash
python analise.py
```

O script ira gerar novos registros no arquivo `taxa-cdi.csv` e salvar o grafico com o nome padrao:

```text
grafico_cdi.png
```

Tambem e possivel escolher o nome do grafico:

```bash
python analise.py meu_grafico
```

Nesse caso, a imagem sera salva como:

```text
meu_grafico.png
```

## Formato dos dados

O arquivo `taxa-cdi.csv` segue este formato:

```csv
data,hora,taxa
2026/05/25,12:05:01,14.299003031834276
```

As colunas sao:

- `data`: data da coleta.
- `hora`: horario da coleta.
- `taxa`: valor simulado da taxa CDI.

## Observacoes

Cada execucao adiciona novos dados ao arquivo `taxa-cdi.csv`. Se quiser gerar uma analise do zero, apague o CSV antes de executar novamente.

O valor usado como base vem da API do Banco Central, mas as variacoes geradas no grafico sao simuladas para facilitar a visualizacao.
