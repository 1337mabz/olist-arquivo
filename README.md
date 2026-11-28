# Arquivo — Base Olist

Arquivo da base **Brazilian E-Commerce Public Dataset by Olist**, usada nos meus
estudos de SQL. Este repositório existe só para preservar os dados depois que
encerrei essa etapa; o material de estudo (consultas, exercícios e insights)
fica no repositório [Portfolio-dados](https://github.com/1337mabz/Portfolio-dados).

## Origem

- **Fonte:** Kaggle — [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- **Licença:** Creative Commons BY-NC-SA 4.0, conforme indicado na página do
  Kaggle. Consulte o texto oficial antes de reutilizar.
- **Conteúdo:** 9 arquivos CSV com pedidos, itens, pagamentos, avaliações,
  produtos, vendedores, clientes, geolocalização e tradução de categorias.

## O que tem aqui

| Caminho | Descrição | Tamanho |
|---|---|---|
| `csv/` | os 9 CSVs originais, sem alteração | ~121 MB |
| `olist.duckdb` | banco DuckDB já carregado | ~57 MB |
| `setup_olist.sql` | script que cria as 9 tabelas a partir dos CSVs | 1,4 KB |

### Tabelas

| Tabela | Linhas |
|---|---:|
| `customers` | 99.441 |
| `geolocation` | 1.000.163 |
| `order_items` | 112.650 |
| `orders` | 99.441 |
| `payments` | 103.886 |
| `products` | 32.951 |
| `reviews` | 99.224 |
| `sellers` | 3.095 |
| `category_translation` | 71 |

## Como reconstruir o banco

O script `setup_olist.sql` espera os CSVs em `data/olist/`. Para recriar o
banco do zero:

```bash
mkdir -p data
cp -r csv data/olist
duckdb data/olist.duckdb < setup_olist.sql
```

Para conferir:

```bash
duckdb -readonly data/olist.duckdb -c "SELECT count(*) FROM orders;"
```

O resultado deve ser `99441`.

## Sobre o tamanho

O `olist.duckdb` tem ~57 MB, acima do limite **recomendado** de 50 MB do
GitHub (o push mostra um aviso), mas abaixo do limite rígido de 100 MB. Como
este é um repositório de arquivo, o tamanho é esperado.

## Status

Estudos encerrados em novembro de 2026. Sem atualizações previstas.
