#  TP1 DevOps: Containerização Rick & Morty API

##  Contexto
Este projeto é a entrega do TP1 da disciplina de DevOps. O objetivo foi resolver o problema clássico de "na minha máquina funciona" através da containerização de uma aplicação Spring Boot (Rick & Morty API) e um banco de dados PostgreSQL utilizando Docker e Docker Compose.

##  Arquitetura da Solução

A infraestrutura foi desenhada seguindo as melhores práticas de segurança e isolamento:

1. **Banco de Dados (PostgreSQL):**
    - Containerizado via `Dockerfile.db` baseado na imagem `postgres:17.8-alpine3.23`.
    - Inicialização automática com os dados do script `data.sql` montado em `/docker-entrypoint-initdb.d/`.
    - **Segurança:** A porta `5432` **não** está exposta para a máquina host.
    - **Persistência:** Os dados são mantidos a salvo no volume nomeado `pgdata`.

2. **Aplicação (Spring Boot):**
    - Containerizada via `Dockerfile.api` utilizando o padrão *Multi-stage Build* (Maven para compilação e JRE Alpine para execução enxuta).
    - **Comunicação:** A API se conecta ao banco de dados utilizando o DNS interno do Docker (nome do serviço `db`), eliminando a dependência do `localhost`.
    - Exposta na porta `8080` do host para acesso externo.

3. **Orquestração (Docker Compose):**
    - O arquivo `docker-compose.yml` une a API e o Banco na mesma rede isolada (`ricknmorty-network`), garantindo a ordem de inicialização (`depends_on`).

## ️ Como Executar

Para subir todo o ambiente de forma automatizada, basta ter o Docker instalado e rodar o comando abaixo na raiz do projeto:

```bash
    docker-compose up -d --build