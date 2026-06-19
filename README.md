# Web Scraping - Citações Famosas

![Python](https://img.shields.io/badge/Python-3.14-blue)
![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-4.12-green)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen)

## Sobre o Projeto
Projeto de **Web Scraping** que extrai citações famosas do site [Quotes to Scrape](https://quotes.toscrape.com/).

## O que foi feito
- Extração de citações de **3 páginas**
- Total de **30 citações** coletadas
- Informações extraídas: **citação, autor e tags**
- Dados salvos em arquivo **CSV**

## Análise dos Dados

### Autores com mais citações
1. Albert Einstein (6 citações)
2. J.K. Rowling (3 citações)
3. Marilyn Monroe, Bob Marley e Dr. Seuss (2 citações cada)

### Tags mais comuns
1. **life** (7 vezes)
2. **love** (6 vezes)
3. **inspirational** (5 vezes)
4. **humor** (4 vezes)
5. **friends** (3 vezes)

## Como Executar

```bash
pip install requests beautifulsoup4 pandas
python scraping_citacoes.py
```

## Tecnologias
- Python
- Requests (requisições HTTP)
- BeautifulSoup (parser HTML)
- Pandas (manipulação de dados)
