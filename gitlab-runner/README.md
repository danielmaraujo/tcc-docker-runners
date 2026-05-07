# GitLab Runner no Docker

Runner do GitLab rodando em Docker para Windows.

## Pré-requisitos

- Docker Desktop instalado

## Como usar

### 1. Subir o container

#### PowerShell

```powershell
docker-compose up -d
```

#### CMD

```cmd
docker-compose up -d
```

### 2. Registrar o runner (primeira vez)

#### PowerShell

```powershell
docker exec -it gitlab-runner gitlab-runner register --non-interactive --url "https://gitlab.com/" --token "seu_token_aqui" --executor "docker" --docker-image "docker:24-cli" --docker-privileged --docker-volumes "/var/run/docker.sock:/var/run/docker.sock" --docker-cpus "0.98" --docker-memory "1.97g"
```

#### CMD

```cmd
docker exec -it gitlab-runner gitlab-runner register --non-interactive --url "https://gitlab.com/" --registration-token "seu_token_aqui" --executor "docker" --docker-image "docker:24-cli" --docker-privileged --docker-volumes "/var/run/docker.sock:/var/run/docker.sock" --docker-cpus "1" --docker-memory "2g"
```

### 3. Verificar status

```powershell
docker-compose logs -f
```

## Monitoramento de recursos

Os logs de uso de CPU e memória são salvos automaticamente em `monitor-logs/docker-stats.csv` a cada 5 segundos, incluindo todos os subcontainers criados pelo runner.

## Limites de recursos

Os containers criados pelo runner têm os seguintes limites configurados:
- **CPU**: 1 core (100% de uma CPU)
- **Memória**: 2GB

Esses limites são aplicados através dos parâmetros `--docker-cpus` e `--docker-memory` no comando de registro.

## Observações

- O token de registro pode ser obtido em: Settings > CI/CD > Runners no seu projeto/grupo GitLab
- Após o registro, o runner ficará disponível automaticamente
- A configuração é persistida no volume `gitlab-runner-config`
