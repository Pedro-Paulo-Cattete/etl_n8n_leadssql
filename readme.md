# Pipeline de Integração e Enriquecimento de Leads (ETL)

Este projeto demonstra a construção de um pipeline de dados (ETL) automatizado, focado em replicar um cenário de negócios real: a captura, enriquecimento e armazenamento de leads de clientes.

## O Pipeline

O workflow opera da seguinte forma:
1.  **Extração (E):** Um novo "usuário" é buscado na API `RandomUser` e para enriquecer com quantidade de informações utilizei também a a API `ViaCEP` para buscar dados de endereço.
3.  **Transformação (T):** Os dados de ambas as APIs são combinados, limpos e formatados em um modelo unificado (JSON "plano").
3.  **Carregamento (L):** Os dados transformados são inseridos em uma tabela `leads` em um banco de dados PostgreSQL.

## Ferramentas Utilizadas

* **Plataforma de Integração (iPaaS):** [n8n.io (Cloud)](https://n8n.io/)
* **Banco de Dados (DBaaS):** [Neon](https://neon.tech/) (PostgreSQL Serverless)
* **APIs (Fontes de Dados):**
    * `https://randomuser.me/` (para dados de leads)
    * `https://viacep.com.br/` (para enriquecimento de endereço)
* **Validação de API:** [Postman](https://www.postman.com/)

---

## O Processo ETL na Prática

O foco do projeto foi aplicar o conceito de ETL de forma clara:

### 1. Extrair (Extract)
A extração foi feita em duas etapas:
* **Fonte 1:** Consumo de um endpoint `GET` na API do RandomUser para obter dados brutos do cliente (nome, e-mail, data de nascimento, CEP).
* **Fonte 2:** Consumo de um endpoint `GET` na API do ViaCEP, utilizando o CEP da Fonte 1 como parâmetro para enriquecer os dados.

### 2. Transformar (Transform)
Esta foi a etapa mais crítica. O node `Set` do n8n foi usado para:
* **Combinar** campos (`name.first` + `name.last` -> `nome_completo`).
* **Limpar** dados (ex: `replace('-','')` no CEP, embora o ViaCEP aceite).
* **Selecionar** apenas os campos necessários.
* **Mapear** os dados para o schema do banco (ex: `localidade` do ViaCEP para `localidade` na tabela).
* **Formatar** um JSON "plano" a partir de múltiplos JSONs aninhados.

### 3. Carregar (Load)
Os dados transformados foram carregados no banco de dados Neon (PostgreSQL) usando o node `Postgres` do n8n, configurado para uma operação de `INSERT` na tabela `leads`.

## Estrutura do Banco de Dados

O banco de dados de destino foi preparado com a seguinte estrutura SQL no Neon:

```sql

-- Cria a tabela 'leads'
CREATE TABLE leads (
    id SERIAL PRIMARY KEY,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    nome_completo VARCHAR(255),
    email VARCHAR(255),
    data_nascimento TIMESTAMP,
    cep VARCHAR(10),
    localidade VARCHAR(100),
    uf VARCHAR(2)
);