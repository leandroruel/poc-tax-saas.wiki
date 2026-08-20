# Operação local

## Docker Compose

O Docker Compose lê variáveis do arquivo `.env` na raiz do repositório. `apps/api/.env` é usado pelo desenvolvimento direto da API e não substitui o arquivo da raiz.

```bash
cp .env.example .env
# substitua senhas e gere as chaves indicadas no README
docker compose up -d
docker compose ps
```

Serviços:

| Serviço | Endereço |
|---|---|
| Web | http://localhost:3001 |
| API | http://localhost:3000 |
| Health check | http://localhost:3000/health |
| PostgreSQL | localhost:5433 |

O container da API executa migrações, seed e inicialização. O seed cria ou promove o administrador definido por `TAXMAN_ADMIN_EMAIL` e `TAXMAN_ADMIN_PASSWORD`, sem apagar atores históricos nem reescrever versões aprovadas.

Se a porta 3001 estiver ocupada por `next dev`, pare o servidor de desenvolvimento antes de iniciar o container web.

## Desenvolvimento com pnpm

```bash
pnpm install
pnpm --filter api prisma:migrate
pnpm --filter api seed
pnpm dev
```

## Verificações

```bash
pnpm test
pnpm build
pnpm --filter api exec prisma validate
pnpm --filter api exec prisma migrate status
docker compose config --quiet
```

## Dados locais

O volume `taxman_postgres` preserva banco, regras, usuários, auditoria e cálculos entre reinicializações. `docker compose down` mantém o volume; usar `docker compose down -v` apaga os dados locais e deve ser uma decisão consciente.
