# Projeto myproject01_anhanguera

Pipeline de dados desenvolvido em Python/Jupyter para receber arquivos CSV de produtos, centraliza-los em um banco DuckDB e gerar dados tratados e consolidados em camadas.

O projeto demonstra um fluxo de dados em quatro partes:

1. armazenamento dos arquivos CSV na area de landing;
2. ingestao dos dados brutos na camada Bronze;
3. deduplicacao e padronizacao na camada Silver;
4. criacao de uma dimensao de produtos na camada Gold.

## 1. Visao geral

```mermaid
flowchart LR
    A["Landing<br/>landing/z0019_1.csv<br/>landing/z0019_2.csv"] --> B["Ingestao<br/>ingestao.ipynb"]
    B --> C["Bronze<br/>bronze_z0019"]
    C --> D["Enriquecimento<br/>enriquecimento.ipynb"]
    D --> E["Silver<br/>produtos"]
    E --> F["Refinamento<br/>refinamento.ipynb"]
    F --> G["Gold<br/>dim_produto"]

    H[("DuckDB<br/>scripts/dados_duckdb.db")] <--> B
    H <--> D
    H <--> F
```

### Tecnologias utilizadas

- **Python 3**: processamento dos dados e execucao dos notebooks.
- **Jupyter Notebook**: desenvolvimento e documentacao das etapas por celulas.
- **Pandas**: leitura dos CSVs e transformacao dos DataFrames.
- **DuckDB**: armazenamento local analitico, em formato de um unico arquivo.
- **Mermaid**: representacao visual da arquitetura no README.

## 2. Estrutura do repositorio

```text
myproject01_anhanguera/
|-- README.md
|-- landing/
|   |-- z0019_1.csv
|   `-- z0019_2.csv
`-- scripts/
    |-- ingestao.ipynb
    |-- enriquecimento.ipynb
    |-- refinamento.ipynb
    `-- dados_duckdb.db
```

### Responsabilidade de cada pasta

#### `landing/`

Representa a zona de entrada dos dados. Os arquivos CSV nesta pasta sao os dados de origem do pipeline.

- `z0019_1.csv`: lote inicial de produtos.
- `z0019_2.csv`: lote posterior de produtos.

O codigo identifica a origem por meio da coluna `nome_arquivo`.

#### `scripts/`

Contem os notebooks das transformacoes e o banco de dados gerado pelo DuckDB.

#### `scripts/dados_duckdb.db`

Arquivo persistente do DuckDB. Ele contem todas as tabelas produzidas pelas etapas do projeto.

## 3. Arquitetura das dados

### 3.1 Camada Landing

A landing corresponde aos arquivos CSV, antes da carga em banco. Ela nao deve ser usada como fonte da camada analitica apos a ingestao.

Os dois arquivos atuais possuem esta estrutura logica observada no repositorio:

| Coluna no CSV atual | Conteudo |
|---|---|
| `NATBR` | Codigo do produto |
| `MAKTX` | Nome do produto |
| `MAINS` | Codigo do fornecedor |
| `LABST` | Valor ou quantidade do produto |

Os registros do primeiro lote sao:

| NATBR | MAKTX | MAINS | LABST |
|---:|---|---|---:|
| 1001 | PARAFUSO | BT10 | 100 |
| 1002 | MARTELO | BT50 | 100 |
| 1003 | PREGO | BT10 | 100 |

Nota: a terceira coluna do primeiro lote esta denominada `MAINS`, mas o notebook de enriquecimento a entende como identificador de fornecedor. Cada notebook deve usar uma definicao consistente para esse campo.

### 3.2 Camada Bronze

O notebook `ingestao.ipynb` cria ou abre `dados_duckdb.db` e transforma o CSV em um DataFrame Pandas.

Metadados adicionados durante a carga:

- `nome_arquivo`: nome do arquivo fonte, por exemplo `z0019_1.csv`;
- `data_ingestao`: data e hora da execucao da carga.

Tabela criada no DuckDB:

```sql
CREATE TABLE IF NOT EXISTS bronze_produto (
    NATBR VARCHAR,
    MAKTX VARCHAR,
    WERKS VARCHAR,
    MAINS VARCHAR,
    LABST VARCHAR,
    nome_arquivo VARCHAR,
    data_ingestao TIMESTAMP
);
```

Durante o desenvolvimento, a tabela `bronze_produto` foi renomeada para `bronze_z0019`.

O estado atual do banco possui seis registros nessa tabela:

| NATBR | MAKTX | WERKS | MAINS | LABST | Arquivo |
|---:|---|---|---|---:|---|
| 1001 | PARAFUSO | BT10 | 100 | 100 | z0019_1.csv |
| 1002 | MARTELO | BT50 | 100 | 150 | z0019_1.csv |
| 1003 | PREGO | BT10 | 100 | 50 | z0019_1.csv |
| 1004 | SERRA | BT50 | 100 | 200 | z0019_2.csv |
| 1005 | MACHADO | BT50 | 100 | 100 | z0019_2.csv |
| 1003 | PREGO | BT10 | 100 | 60 | z0019_2.csv |

Os dados do registro 1003 aparecem em ambos os lotes. Essa repeticao e esperada na camada Bronze, pois ela preserva o historico das cargas.

### 3.3 Camada Silver

O notebook `enriquecimento.ipynb` consulta `bronze_z0019`, seleciona o registro mais recente de cada produto e converte os tipos de dados.

Processo de deduplicacao:

```sql
SELECT *
FROM (
    SELECT *,
           ROW_NUMBER() OVER (
               PARTITION BY NATBR
               ORDER BY data_ingestao DESC
           ) AS row
    FROM bronze_z0019
    WHERE data_ingestao >= '2026-12-26'
) deduplicado
WHERE row = 1;
```

A logica:

1. agrupa os registros pelo codigo `NATBR`;
2. ordena cada grupo pela data de ingestao, da mais recente para a mais antiga;
3. atribui o numero 1 ao registro mais recente;
4. elimina as demais linhas da particao.

As colunas sao renomeadas para o modelo final:

| Coluna de origem | Coluna final |
|---|---|
| `NATBR` | `id` |
| `MAKTX` | `nm_produto` |
| `WERKS` | `id_categoria` |
| `MAINS` | `id_fornecedor` |
| `LABST` | `vl_preco` |

Os tipos aplicados sao:

| Campo | Tipo na tabela |
|---|---|
| `id` | BIGINT / inteiro |
| `nm_produto` | TEXT / string |
| `id_categoria` | TEXT / string |
| `id_fornecedor` | BIGINT / inteiro |
| `vl_preco` | FLOAT / numero decimal |

Tabela Silver criada:

```sql
CREATE TABLE IF NOT EXISTS produtos (
    id BIGINT,
    nm_produto TEXT,
    id_categoria TEXT,
    id_fornecedor BIGINT,
    vl_preco FLOAT
);
```

O estado atual da tabela contem cinco produtos, pois o registro mais recente de PREGO substitui o registro anterior:

| id | nm_produto | id_categoria | id_fornecedor | vl_preco |
|---:|---|---|---:|---:|
| 1001 | PARAFUSO | BT10 | 100 | 100 |
| 1002 | MARTELO | BT50 | 100 | 150 |
| 1004 | SERRA | BT50 | 100 | 200 |
| 1005 | MACHADO | BT50 | 100 | 100 |
| 1003 | PREGO | BT10 | 100 | 60 |

### 3.4 Camada Gold

O notebook `refinamento.ipynb` cria uma dimensao simplificada a partir da tabela `produtos`.

Os campos de categoria e fornecedor sao removidos para compor uma tabela analitica de produto:

```sql
CREATE TABLE IF NOT EXISTS dim_produto (
    id_produto BIGINT,
    nm_produto TEXT,
    vl_produto FLOAT
);
```

As tres colunas mantidas sao:

| Campo | Origem |
|---|---|
| `id_produto` | `id` da tabela `produtos` |
| `nm_produto` | `nm_produto` da tabela `produtos` |
| `vl_produto` | `vl_preco` da tabela `produtos` |

A dimensao atual possui cinco registros.

## 4. Processo completo de execucao

O fluxo deve ser executado nesta sequencia:

1. **Ingestao**: abra e execute `scripts/ingestao.ipynb`.
2. **Enriquecimento**: abra e execute `scripts/enriquecimento.ipynb`.
3. **Refinamento**: abra e execute `scripts/refinamento.ipynb`.

Os notebooks usam caminhos relativos e devem ser executados a partir da pasta `scripts/`, pois o banco e referenciado como `dados_duckdb.db` e os arquivos como `../landing/...`.

Exemplo, pela terminal aberta na raiz do projeto:

```powershell
cd scripts
jupyter notebook
```

No Jupyter, execute as celulas dos notebooks na seguinte ordem:

```text
ingestao.ipynb
enriquecimento.ipynb
refinamento.ipynb
```

### Dependencias

Pacotes utilizados diretamente pelos notebooks:

```text
duckdb
pandas
datetime
os
jupyter
```

Instalacao basica:

```powershell
python -m pip install duckdb pandas jupyter
```

## 5. Organizacao do banco

O banco atual pode ser consultado por Python:

```python
import duckdb

con = duckdb.connect("dados_duckdb.db", read_only=True)

print(con.execute("SHOW TABLES").fetchdf())
print(con.execute("SELECT * FROM dim_produto").fetchdf())

con.close()
```

Tabelas existentes no estado atual:

| Tabela | Papel | Quantidade atual |
|---|---|---:|
| `bronze_produto` | Tabela Bronze inicial criada pelo desenvolvimento | 6 |
| `bronze_z0019` | Tabela Bronze usada pelas proximas etapas | 6 |
| `produtos` | Tabela Silver consolidada | 5 |
| `dim_produto` | Dimensao Gold de produtos | 5 |

### Relacionamento logico dos dados

```mermaid
erDiagram
    BRONZE_Z0019 {
        VARCHAR NATBR
        VARCHAR MAKTX
        VARCHAR WERKS
        VARCHAR MAINS
        VARCHAR LABST
        VARCHAR nome_arquivo
        TIMESTAMP data_ingestao
    }

    PRODUTOS {
        BIGINT id
        TEXT nm_produto
        TEXT id_categoria
        BIGINT id_fornecedor
        FLOAT vl_preco
    }

    DIM_PRODUTO {
        BIGINT id_produto
        TEXT nm_produto
        FLOAT vl_produto
    }

    BRONZE_Z0019 ||--o| PRODUTOS : "deduplicacao por NATBR"
    PRODUTOS ||--|| DIM_PRODUTO : "projecao das colunas"
```

## 6. Fluxo de transformacao detalhado

### Etapa 1 - Ingestao

```text
CSV da landing
    -> pd.read_csv(..., sep=';')
    -> DataFrame Pandas
    -> inclusao de nome_arquivo
    -> inclusao de data_ingestao
    -> INSERT em bronze_z0019
```

### Etapa 2 - Enriquecimento

```text
bronze_z0019
    -> filtro por data_ingestao
    -> agrupamento por NATBR
    -> selecao do registro mais recente
    -> renomeacao das colunas
    -> conversao dos tipos
    -> INSERT em produtos
```

### Etapa 3 - Refinamento

```text
produtos
    -> remocao de id_categoria
    -> remocao de id_fornecedor
    -> selecao de id, nm_produto e vl_preco
    -> carga em dim_produto
```

## 7. Consultas uteis

### Verificar todos os registros Bronze

```sql
SELECT *
FROM bronze_z0019
ORDER BY NATBR, data_ingestao;
```

### Verificar apenas os produtos da Silver

```sql
SELECT *
FROM produtos
ORDER BY id;
```

### Consultar a dimensao Gold

```sql
SELECT *
FROM dim_produto
ORDER BY id_produto;
```

### Encontrar produtos com mais de uma carga

```sql
SELECT
    NATBR,
    COUNT(*) AS quantidade_cargas
FROM bronze_z0019
GROUP BY NATBR
HAVING COUNT(*) > 1;
```

### Consultar a versao mais recente de um produto

```sql
SELECT *
FROM (
    SELECT *,
           ROW_NUMBER() OVER (
               PARTITION BY NATBR
               ORDER BY data_ingestao DESC
           ) AS sequencia
    FROM bronze_z0019
) resultado
WHERE sequencia = 1
  AND NATBR = '1003';
```

## 8. Aspectos de qualidade e observacoes importantes

### Incompatibilidade entre os CSVs e o notebook

Os arquivos CSV atualmente presentes na landing possuem quatro campos:

- `NATBR`;
- `MAKTX`;
- `MAINS`;
- `LABST`.

Por outro lado, o notebook de ingestao define cinco campos na leitura:

- `NATBR`;
- `MAKTX`;
- `WERKS`;
- `MAINS`;
- `LABST`.

Isso pode causar erro ou deslocamento de coluna ao executar o notebook. Recomenda-se padronizar a estrutura dos arquivos CSV e manter exatamente os mesmos nomes de campos no Pandas e no banco.

### Duplicidade de carga

As operacoes `INSERT INTO` nas tabelas podem adicionar registros novamente toda vez que os notebooks forem executados. Portanto, o banco deve ser recarregado ou protegido por uma chave/idempotencia em futuras evolucoes.

No estado atual:

- a Bronze preserva todas as cargas;
- a Silver seleciona apenas o registro mais recente por `NATBR`;
- a Gold atualmente pode conter produtos repetidos se `produtos` tiver sido carregada mais de uma vez.

### Filtro fixo por data

O notebook de enriquecimento usa o filtro:

```sql
WHERE data_ingestao >= '2026-12-26'
```

Esse filtro e especifico da data do desenvolvimento. Em novas cargas, convem parametriza-lo ou removê-lo.

### Nomes e significados das colunas

Existe uma ambiguidade entre os campos `MAINS` e `WERKS`:

- o CSV atual traz `MAINS`;
- o banco atual ja possui `WERKS`;
- a Silver renomeia `WERKS` para `id_categoria`;
- a Silver renomeia `MAINS` para `id_fornecedor`.

Os nomes dos arquivos e do notebook precisam ser conciliados para que cada campo tenha uma definicao unica.

### Integridade entre Bronze e dimensao

O projeto nao cria chaves primarias, indices ou restricoes do tipo `UNIQUE`. Isso simplifica o estudo inicial, mas nao garante integridade em cargas maiores.

## 9. Possiveis evolucoes

Melhorias naturais para uma versao posterior:

1. padronizar o contrato dos CSVs;
2. separar `id_categoria`, `id_fornecedor` e `vl_preco` em dimensoes independentes;
3. criar chave primaria em `NATBR` e `id`;
4. usar `MERGE/INSERT ... ON CONFLICT` para carga idempotente;
5. substituir o filtro fixo por uma variavel de execucao;
6. separar configuracao de banco, arquivos e parametros em um arquivo de ambiente;
7. implementar validacao de quantidade de linhas e tipos antes da carga;
8. registrar logs com arquivo, linha, valor, erro e horario;
9. adicionar testes para deduplicacao e conversao de tipos;
10. automatizar o pipeline com script Python ou ferramenta de orquestracao;
11. implementar monitoramento de dados como nulos, duplicidades e intervalos invalidos;
12. criar uma tabela de categorias e uma tabela de fornecedores.

## 10. Diagnostico rapido

Para confirmar a integridade basica:

```sql
SELECT COUNT(*) AS registros_bronze
FROM bronze_z0019;

SELECT COUNT(*) AS produtos_silver
FROM produtos;

SELECT COUNT(*) AS produtos_gold
FROM dim_produto;

SELECT COUNT(*) AS fornecedores
FROM produtos
WHERE id_fornecedor IS NULL;

SELECT COUNT(*) AS produtos_sem_nome
FROM produtos
WHERE nm_produto IS NULL;
```