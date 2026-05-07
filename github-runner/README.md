# GitHub Runner no Docker

Runner do GitHub rodando em Docker para Windows.

## Pré-requisitos

- Docker Desktop instalado

## Como usar

### PowerShell

```powershell
$env:GITHUB_TOKEN="seu_token_aqui"; $env:GITHUB_REPO_URL="url_do_repositorio"; docker-compose up -d
```

### CMD

```cmd
set GITHUB_TOKEN=seu_token_aqui && set GITHUB_REPO_URL=url_do_repositorio && docker-compose up -d
```

## Monitoramento de recursos

Os logs de uso de CPU e memória são salvos automaticamente em `monitor-logs/docker-stats.csv` a cada 5 segundos, incluindo todos os subcontainers criados pelo runner.
