# amodomio-redis

Stack Redis para deploy via Dokploy.

## Arquivos

- `docker-compose.yml`: serviço Redis para produção.
- `.env.example`: variáveis necessárias para o deploy.

## Deploy no Dokploy

1. Configure o projeto apontando para `./docker-compose.yml` (como no print).
2. Crie a variável de ambiente `REDIS_PASSWORD` no Dokploy com uma senha forte.
3. Faça deploy.

## Acesso da aplicação

- Host: nome do serviço Docker (`redis`) na mesma rede do projeto.
- Porta: `6379`.
- Senha: valor de `REDIS_PASSWORD`.
