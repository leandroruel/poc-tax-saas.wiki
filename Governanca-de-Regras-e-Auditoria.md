# Governança de regras e auditoria

## Princípio

Regras tributárias são globais e fazem parte do produto. Empresas clientes não editam fórmulas. Somente um `super_admin` pode criar versões ou executar transições editoriais.

## Fluxo editorial

```text
draft → pending_review → approved
                       ↘ rejected

approved → revoked
```

Transições fora desse fluxo são rejeitadas. O MVP permite que a mesma pessoa `super_admin` crie e aprove enquanto ainda não existe uma equipe tributária; isso deve ser revisto antes de produção.

## Vigência e implantação

O status editorial e o status de implantação são conceitos diferentes:

| Status de implantação | Condição |
|---|---|
| `inactive` | Versão ainda não aprovada |
| `scheduled` | Aprovada com início no futuro |
| `active` | Aprovada e dentro da vigência |
| `superseded` | Aprovada, mas o fim da vigência já passou |

A aprovação de uma sucessora pode encerrar a versão anterior na data de início da nova versão. Uma constraint do PostgreSQL impede sobreposição entre períodos aprovados da mesma regra.

Um observador roda ao iniciar a API e depois a cada 60 segundos, usando a data de `America/Sao_Paulo`, para registrar `rule_version.became_active`. Esse evento serve para auditoria e futuras notificações; a correção do cálculo não depende do job.

## Imutabilidade

- tratamento, base legal, fonte e motivo não possuem edição; correções exigem nova versão;
- ao aprovar uma sucessora, o sistema pode ajustar `effectiveTo` da predecessora para encerrar o período sem sobreposição;
- cada versão recebe, na criação, um hash SHA-256 de seu snapshot canônico;
- versões aprovadas criadas pelo seed nunca são reescritas;
- cálculos armazenam `ruleVersionId` e snapshot quando o resultado seleciona uma regra;
- `Calculation` e `AuditLog` rejeitam `UPDATE`, `DELETE` e `TRUNCATE` no banco;
- um recálculo cria novo registro e referencia o anterior.

## Concorrência

- locks transacionais por regra serializam numeração e transições;
- períodos aprovados sobrepostos são bloqueados no banco;
- o evento de ativação possui índice único e inserção idempotente.

## Rollback

Não existe rollback destrutivo nem botão que reescreva histórico. A correção operacional recomendada é publicar uma nova versão com vigência adequada. Revogar uma versão interrompe sua participação, mas pode produzir `no_rule` se não houver substituta aprovada; portanto, revogação exige revisão cuidadosa.

## Auditoria atual

São registrados eventos de identidade, onboarding, criação/transição/ativação de versões e cálculos. A área administrativa lista os 100 eventos mais recentes. Notificações antecipadas de regras agendadas ainda não estão implementadas.

## Limitação conhecida

O hash representa o snapshot criado com a versão. O fechamento automático de `effectiveTo` da predecessora ainda não gera um novo hash; a política definitiva de prova de integridade para esse ajuste temporal precisa ser refinada antes de produção.
