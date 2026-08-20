# Regras de negócio do IOF

## Regras transversais

1. A data `operation.occurredOn` seleciona a vigência. A data atual não altera um cálculo histórico.
2. Períodos são semiabertos: `[effectiveFrom, effectiveTo)`.
3. Somente versões com status editorial `approved` participam do cálculo.
4. Deve existir exatamente uma versão aplicável. Nenhuma gera `no_rule`; mais de uma gera `ambiguous_rule`.
5. O segmento da Empresa habilita a modalidade, mas não modifica a regra global.
6. Valores monetários aceitam no máximo duas casas decimais e são convertidos para centavos.
7. Cada componente tributário positivo é arredondado para o centavo mais próximo antes da soma.
8. Toda tentativa válida de avaliação é registrada, inclusive resultados sem cálculo.

## Crédito PJ com principal e prazo definidos

### Entrada aceita

- Empresa do segmento `credit_provider`;
- modalidade `principal_defined`;
- mutuário pessoa jurídica;
- valor positivo;
- prazo em dias inteiro, positivo e seguro;
- data da operação.

### Fórmula

```text
dias_tributáveis = min(prazo_em_dias, 365)
componente_diário = arredondar(valor × alíquota_diária × dias_tributáveis)
componente_adicional = arredondar(valor × 0,38%)
IOF = componente_diário + componente_adicional
```

### Versões iniciais

| Vigência | Alíquota diária | Adicional |
|---|---:|---:|
| 01/01/2025 a 10/06/2025 | 0,0041% | 0,38% |
| 11/06/2025 a 26/06/2025 | 0,0082% | 0,38% |
| 27/06/2025 a 16/07/2025 | 0,0041% | 0,38% |
| Desde 17/07/2025 | 0,0082% | 0,38% |

O intervalo de 27/06 a 16/07/2025 representa o período de suspensão da majoração no catálogo atual.

## VGBL

### Entrada aceita

- Empresa do segmento `insurance_pension`;
- segurado pessoa física;
- pagador `policyholder` ou `employer`;
- valor positivo;
- aportes anteriores no ano-calendário, no escopo exigido pela versão;
- data do aporte.

Aportes informados são os realizados **antes** da operação atual. O sistema ainda não agrega automaticamente valores entre seguradoras.

### Base tributável incremental

```text
base = max(aportes_anteriores + aporte_atual - limite, 0)
     - max(aportes_anteriores - limite, 0)

IOF = arredondar(base × 5%)
```

Se o pagador for o empregador, o resultado é `not_applicable`. Se o acumulado exigido não for informado, o resultado é `requires_context`.

### Versões iniciais

| Vigência | Tratamento |
|---|---|
| 01/01/2025 a 10/06/2025 | Não incidência no recorte catalogado |
| 11/06/2025 a 26/06/2025 | 5% sobre o excedente de R$ 300 mil na mesma seguradora |
| 27/06/2025 a 16/07/2025 | Não incidência durante a suspensão |
| 17/07/2025 a 31/12/2025 | 5% sobre o excedente de R$ 300 mil na mesma seguradora |
| Desde 01/01/2026 | 5% sobre o excedente anual de R$ 600 mil em todas as seguradoras |

## Resultados possíveis

| Resultado | Significado |
|---|---|
| `calculated` | Cálculo concluído com uma regra |
| `not_applicable` | Há regra, mas a operação não sofre incidência |
| `requires_context` | Falta um fato obrigatório, como aportes anteriores |
| `unsupported` | O segmento não possui capacidade para a modalidade |
| `no_rule` | Nenhuma versão aprovada cobre a data/modalidade |
| `ambiguous_rule` | Mais de uma versão cobriu o mesmo caso; exige correção administrativa |

## Fora do escopo

Não são aproximados por uma regra semelhante: crédito PF, crédito sem principal/prazo definidos, Simples/MEI, cooperativas, risco sacado, câmbio, FIDC e seguros diferentes de VGBL.

## Fontes registradas no catálogo

- [Decreto nº 6.306/2007 compilado](https://www.planalto.gov.br/ccivil_03/_ato2007-2010/2007/decreto/d6306compilado.htm)
- [STF — período de suspensão da majoração](https://noticias.stf.jus.br/postsnoticias/decisao-que-restabeleceu-aumento-do-iof-nao-alcanca-periodo-de-suspensao-esclarece-stf/)
- [SUSEP — atualização da regra de VGBL](https://www.gov.br/susep/pt-br/central-de-conteudos/noticias/2025/junho/novo-decreto-atualiza-regra-de-iof-para-planos-vgbl)
