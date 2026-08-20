# Arquitetura, tenancy e segurança

## Arquitetura hexagonal

```text
HTTP / Next.js
      ↓
Casos de uso da aplicação
      ↓
Portas
      ↓
Domínio
      ↓
Adaptadores Better Auth / Prisma / PostgreSQL
```

| Camada | Responsabilidade |
|---|---|
| `domain/iof` | Operações, regras, resultados e cálculo determinístico |
| `domain/rule-governance` | Transições editoriais e status de implantação |
| `domain/identity` | Normalização e validação de CPF/CNPJ |
| `application` | Orquestra casos de uso sem conhecer HTTP |
| `application/ports` | Contratos de persistência, autenticação e consulta |
| `infrastructure` | Better Auth, Prisma, criptografia e jobs |
| `interfaces/http` | Validação de payload, autenticação e apresentação HTTP |
| `apps/web` | Dashboard Next.js autenticado |

O domínio não importa Fastify, Prisma ou Better Auth. `IofEngine` e `RuleVersionLifecycle` concentram as decisões de negócio; integrações ficam fora deles.

## Tenancy e autorização

- Better Auth `Organization` é a Empresa e o tenant canônico;
- IDs são UUIDv7;
- `Member.userId` é único: um usuário pertence a no máximo uma Empresa;
- a primeira pessoa da Empresa torna-se `owner`;
- a sessão guarda `activeOrganizationId`;
- rotas de cálculo e consulta derivam o tenant da sessão e confirmam o vínculo no banco;
- `tenantId` não é aceito no corpo enviado pelo cliente;
- consultas de dashboard, empresa e histórico sempre recebem o tenant autenticado;
- administração de regras exige `platformRole = super_admin`, não um papel da Empresa.

## Identidade e dados cadastrais

- login por e-mail e senha é delegado ao Better Auth;
- a senha em texto puro não é persistida;
- CPF é validado, normalizado e armazenado separadamente em `UserProfile`;
- CPF usa AES-256-GCM com IV aleatório e autenticação;
- pesquisas de unicidade usam índice cego HMAC-SHA256;
- a API não devolve CPF;
- CNPJ numérico ou alfanumérico fica em `Organization.taxId` com unicidade;
- chaves e segredo de autenticação são obrigatórios por ambiente;
- fallbacks inseguros exigem ativação explícita e só são aceitáveis em ambiente local descartável.

## Limites de segurança conhecidos

- e-mail e outros campos centrais do Better Auth não possuem criptografia reversível por campo no MVP;
- CNPJ é armazenado em formato normalizado e pesquisável;
- criptografia de volume e backups não está configurada pelo projeto local;
- a política de retenção e pseudonimização para exclusão de usuários/empresas ainda precisa ser definida;
- vínculos de auditoria e cálculos são restritivos para preservar histórico fiscal;
- o MVP não deve ser publicado como produção sem revisão de ameaças, LGPD, gestão de chaves, recuperação e observabilidade.

## Superfície HTTP atual

- pública: `GET /health` e endpoints do Better Auth;
- autenticada: onboarding, contexto do usuário, dashboard, empresa, histórico e cálculo;
- `super_admin`: catálogo, criação/transição de versões e auditoria global;
- não há API pública de cálculo para clientes externos no MVP.
