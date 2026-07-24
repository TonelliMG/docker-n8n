# Docker n8n

Stack de infraestrutura para executar o n8n auto-hospedado com PostgreSQL, usando Docker Compose. Não há código-fonte de aplicação nem gerenciador de pacotes neste repositório.

## Tecnologias

- Docker Compose
- n8n `2.32.0` (imagem oficial `n8nio/n8n`)
- PostgreSQL `15.18`

## Pré-requisitos

- Docker Desktop com Docker Compose disponível no PowerShell 7.

## Configuração

Crie o arquivo local de configuração a partir do exemplo:

```powershell
Copy-Item .env.example .env
```

Antes de executar a stack, defina valores seguros para `DB_POSTGRESDB_PASSWORD` e `N8N_ENCRYPTION_KEY`. A chave de criptografia deve ser mantida depois que houver credenciais salvas no n8n.

Para expor a instância em um domínio, ajuste `N8N_HOST`, `N8N_PROTOCOL`, `N8N_WEBHOOK_URL` e `N8N_SECURE_COOKIE` de acordo com o ambiente.

## Instalação

A imagem do n8n é criada pelo Docker Compose a partir do `Dockerfile` local:

```powershell
docker compose up -d --build
```

## Execução local

Com os valores padrão do `.env.example`, acesse `http://localhost:5678`. No primeiro acesso, o n8n solicita a criação da conta de proprietário.

## Scripts disponíveis

Este repositório não possui `package.json`, gerenciador de pacotes ou scripts de desenvolvimento, lint, type check, testes ou build. Os comandos disponíveis são do Docker Compose:

| Comando | Descrição |
| ------- | --------- |
| `docker compose up -d --build` | Cria a imagem local do n8n e inicia a stack em segundo plano. |
| `docker compose logs -f n8n` | Acompanha os logs do serviço n8n. |
| `docker compose ps` | Exibe o status dos serviços. |
| `docker compose down` | Para e remove os containers e a rede, preservando os volumes nomeados. |
| `docker compose config` | Renderiza e valida a configuração do Compose. |

## Variáveis de ambiente

Configure as variáveis no arquivo `.env`, criado a partir de `.env.example`:

| Variável | Descrição |
| -------- | --------- |
| `COMPOSE_PROJECT_NAME` | Prefixo usado nos nomes de containers e volumes. |
| `N8N_PORT` | Porta do host publicada para o n8n. |
| `N8N_HOST` | Host público da instância n8n. |
| `N8N_PROTOCOL` | Protocolo público da instância. |
| `N8N_WEBHOOK_URL` | URL pública usada pelos webhooks. |
| `N8N_SECURE_COOKIE` | Define o uso de cookies seguros. |
| `GENERIC_TIMEZONE` | Fuso horário usado pelo n8n. |
| `TZ` | Fuso horário do container e argumento de build. |
| `DB_TYPE` | Tipo de banco configurado para o n8n. |
| `DB_POSTGRESDB_HOST` | Host do PostgreSQL. |
| `DB_POSTGRESDB_PORT` | Porta do PostgreSQL. |
| `DB_POSTGRESDB_DATABASE` | Nome do banco de dados. |
| `DB_POSTGRESDB_USER` | Usuário do PostgreSQL. |
| `DB_POSTGRESDB_PASSWORD` | Senha do PostgreSQL; mantenha-a secreta. |
| `N8N_DATABASE_SSL` | Define o uso de SSL na conexão com o banco. |
| `N8N_ENCRYPTION_KEY` | Chave usada para criptografar credenciais armazenadas pelo n8n; mantenha-a secreta e estável. |
| `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS` | Controla a verificação de permissões do arquivo de configurações pelo n8n. |
| `N8N_DIAGNOSTICS_ENABLED` | Controla o envio de diagnósticos pelo n8n. |

## Estrutura do projeto

```text
.
├── docker-compose.yml  # Serviços, rede, volumes e health checks
├── Dockerfile          # Imagem do n8n e configuração de fuso horário
└── .env.example        # Modelo de configuração por ambiente
```

## Testes e validações

Não há testes automatizados, lint ou type check configurados. Para validar somente a sintaxe e a interpolação do Docker Compose, execute:

```powershell
docker compose config
```

## Docker

O Compose inicia os serviços `n8n` e `postgres` em uma rede bridge isolada. O n8n aguarda o health check do PostgreSQL antes de iniciar.

Os dados persistem nos volumes nomeados `postgres_data` e `n8n_data`, cujos nomes finais recebem o prefixo definido em `COMPOSE_PROJECT_NAME`. `docker compose down` preserva esses dados; não use `docker compose down -v` a menos que queira removê-los intencionalmente.

## Deploy

Não há processo, plataforma ou workflow de deploy documentado neste repositório.

## Observações importantes

- O arquivo `.env` contém configurações sensíveis e é ignorado pelo Git.
- A imagem do n8n e a do PostgreSQL usam versões fixadas nas configurações do projeto.
