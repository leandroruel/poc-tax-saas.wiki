# Glossário e decisões

## Linguagem canônica

**Empresa**
Pessoa jurídica cliente do TaxMan. No modelo atual é persistida como uma `Organization` do Better Auth.

**Tenant**
Fronteira técnica de isolamento de uma Empresa. `Organization` é o tenant canônico; não existe uma entidade `Tenant` paralela.
_Evitar:_ usar tenant e empresa como entidades diferentes.

**Usuário**
Pessoa física que se autentica por e-mail e senha. O CPF cadastral fica em `UserProfile`.

**Membro**
Vínculo entre Usuário e Empresa. Um usuário pode possuir no máximo um vínculo, garantido por unicidade no banco; uma Empresa pode possuir vários membros.

**Segmento**
Capacidade operacional da Empresa: `credit_provider` ou `insurance_pension`. O segmento habilita modalidades, mas não altera fórmulas.

**Regra tributária**
Identidade global de uma regra, por exemplo `IOF_CREDIT_PJ_PRINCIPAL_DEFINED`.

**Versão de regra**
Conteúdo jurídico e matemático de uma Regra tributária durante um intervalo de vigência.

**Operação**
Conjunto de fatos submetidos ao motor: modalidade, valor, data e contexto necessário.

**Cálculo**
Registro imutável de uma avaliação, incluindo entrada, resultado, autor, empresa e snapshot da versão utilizada.

**Recálculo**
Novo Cálculo que referencia um cálculo anterior. O registro anterior não é substituído.

**Superadministrador**
Usuário com papel de plataforma `super_admin`. É o único autorizado a administrar regras globais.

## Decisões aceitas

| Tema | Decisão |
|---|---|
| Público | Exclusivamente B2B |
| Tenant | Better Auth `Organization` é a Empresa e o tenant canônico |
| Associação | Um Usuário pertence a no máximo uma Empresa |
| Identificação | Usuário possui CPF cadastral; Empresa possui CNPJ numérico ou alfanumérico |
| Autenticação | E-mail e senha; MFA fica para o futuro |
| Uso | Cálculo somente pelo dashboard autenticado no MVP |
| Regras | Globais, versionadas e administradas apenas por `super_admin` |
| Variação por cliente | Não existe override de fórmula por tenant |
| Persistência | PostgreSQL com Prisma |
| Arquitetura | Hexagonal, com domínio isolado de frameworks |
| IDs | UUIDv7 gerado pela aplicação |
| Dinheiro | Centavos em `bigint`; sem aritmética tributária em ponto flutuante |
| Implantação atual | Docker Compose em ambiente local |

## Decisões pendentes

- revisão integral das regras por analista tributário;
- política completa de retenção, pseudonimização e exclusão de titulares;
- convites e gestão de equipe além do proprietário inicial;
- MFA;
- notificações de regras agendadas por e-mail, SMS ou WhatsApp;
- acesso externo à API e integração no-code;
- inclusão de novos segmentos e modalidades.
