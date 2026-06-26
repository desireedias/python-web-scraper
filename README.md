# Movie Catalog Web Scraper

Web scraper desenvolvido em Python para extrair informações de um catálogo de filmes.

## Tecnologias

- Python 3
- Requests
- BeautifulSoup4
- Concurrent Futures

## Funcionalidades

- Extrai os links dos filmes
- Acessa a página de detalhes
- Coleta:
  - Título
  - Data de lançamento
  - Avaliação
  - Sinopse
- Salva os resultados em `movies.csv`
- Utiliza multithreading para melhorar o desempenho

## Como executar

1. Clone o repositório
2. Crie um ambiente virtual
3. Instale as dependências

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt