# Docker n8n

## Overview

Infraestrutura para executar n8n auto-hospedado com PostgreSQL via Docker Compose.
O repositório é plano e contém apenas configuração de infraestrutura; não há código-fonte de aplicação nem gerenciador de pacotes.

## Stack

- Docker Compose com os serviços `n8n` e `postgres`.
- n8n `2.32.0`, definido no `Dockerfile` e na tag da imagem do Compose.
- PostgreSQL `15.18`.
- Rede bridge `n8n_network` e volumes nomeados `n8n_data` e `postgres_data`.

## Commands

Development:

```powershell
docker compose up -d --build
docker compose logs -f n8n
docker compose ps
docker compose down
```

Validation:

```powershell
docker compose config
```

Não há comandos configurados de lint, type check, testes ou build de aplicação.

## Architecture

```text
.
├── docker-compose.yml  # Orquestra n8n e PostgreSQL
├── Dockerfile          # Imagem n8n e fuso horário
└── .env.example        # Modelo de configuração do ambiente
```

- `postgres` mantém os dados em `postgres_data` e expõe saúde via `pg_isready`.
- `n8n` é construído localmente, lê o `.env`, persiste em `n8n_data` e só inicia após o PostgreSQL estar saudável.
- Os nomes finais de containers e volumes recebem o prefixo de `COMPOSE_PROJECT_NAME`.

## Conventions

- Mantenha configuração por ambiente no `.env` e o modelo correspondente em `.env.example`.
- Preserve o versionamento explícito das imagens ao atualizar n8n ou PostgreSQL.
- Para novos pacotes ou nodes do n8n, estenda o `Dockerfile`; o Compose já constrói a imagem local.
- Não versione `.env`, arquivos de backup ou logs.

## Validation

- Após mudanças em Compose, Dockerfile ou variáveis, execute `docker compose config`.
- Não há suíte automatizada, lint ou type check configurados.
- Os health checks verificam PostgreSQL com `pg_isready` e n8n em `/healthz`.

## Deployment

- Não há workflow de CI/CD, plataforma ou processo de deploy documentado.
- A stack usa `restart: unless-stopped` nos dois serviços e limites de memória definidos no Compose.

## Project Notes

- O n8n usa PostgreSQL (`DB_TYPE=postgresdb`); mantenha os parâmetros `DB_POSTGRESDB_*` coerentes com o serviço `postgres`.
- `N8N_ENCRYPTION_KEY` cifra credenciais salvas no n8n; não a altere após dados existirem.
- Para domínio com HTTPS, ajuste conjuntamente `N8N_HOST`, `N8N_PROTOCOL`, `N8N_WEBHOOK_URL` e `N8N_SECURE_COOKIE` no `.env`.
- `docker compose down` preserva os volumes. `docker compose down -v` remove dados persistidos.
- Graphify data is available at `graphify-out/graph.json`.
- Prefer Graphify for architecture, dependency and impact questions.
- Validate important Graphify conclusions against the source code.
