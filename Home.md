# TaxMan

> Estado documentado em 20 de agosto de 2026.

TaxMan é um MVP B2B para cálculo auditável de IOF. O produto combina autenticação, isolamento por empresa, regras tributárias globais versionadas e histórico imutável de cálculos.

> **Aviso tributário:** esta documentação descreve o comportamento do software. Não substitui parecer jurídico ou tributário. O catálogo inicial precisa ser validado por profissional qualificado antes de uso produtivo.

## Objetivo atual

- permitir que uma empresa autenticada calcule modalidades de IOF suportadas;
- escolher a regra pela data real da operação;
- preservar entrada, resultado, autoria e, quando selecionada, a versão da regra para auditoria;
- permitir que somente a administração da plataforma governe regras globais;
- rejeitar modalidades não suportadas em vez de produzir aproximações.

## Leitura recomendada

1. [[Glossário e decisões|Glossario-e-Decisoes]]
2. [[Regras de negócio do IOF|Regras-de-Negocio-IOF]]
3. [[Governança de regras e auditoria|Governanca-de-Regras-e-Auditoria]]
4. [[Arquitetura, tenancy e segurança|Arquitetura-Tenancy-e-Seguranca]]
5. [[Operação local|Operacao-Local]]

## Limite do MVP

O MVP atende empresas dos segmentos de crédito/fintech e seguros/previdência. As modalidades implementadas são crédito para mutuário PJ com principal e prazo definidos e aportes em VGBL. Câmbio, FIDC, risco sacado, cooperativas, Simples/MEI, crédito para PF e outros seguros estão fora do escopo atual.
