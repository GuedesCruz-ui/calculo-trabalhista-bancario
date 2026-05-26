# Template da Planilha Excel — Auditoria de Cálculo

**Por que existe:** o conselho identificou que advogados sêniores auditam por planilha (verificam fórmulas, conferem premissas), enquanto clientes leem PDF. A skill produz **as duas saídas** sempre.

## Princípios

1. **Fórmulas vivas, não valores fixos.** Cada célula de cálculo deve ser uma fórmula referenciando os parâmetros, não o resultado já computado. Quem auditar pode mudar um parâmetro e ver tudo recalcular.
2. **Aba Parâmetros centralizada.** Todos os inputs ficam numa aba só. Outras abas referenciam essa.
3. **Uma aba por verba.** Para isolar cada cálculo e facilitar revisão.
4. **Aba Resumo no final** com os totais e referências.

## Estrutura obrigatória

### Aba 1 — `Parâmetros`

Contém TODAS as variáveis editáveis. Estrutura:

| Célula | Conteúdo | Exemplo |
|---|---|---|
| B2 | Nome do reclamante | "João Silva" |
| B3 | CPF | "000.000.000-00" |
| B4 | Banco | "Itaú" |
| B5 | Cargo | "Escriturário" |
| B6 | UF | "SP" |
| B7 | Data admissão | 01/02/2018 |
| B8 | Data demissão | 30/06/2024 |
| B9 | Modalidade rescisão | "Sem justa causa" |
| B11 | Jornada contratual (h/dia) | 6 |
| B12 | Jornada efetiva (h/dia) | 8 |
| B13 | Divisor | 180 |
| B14 | Salário base inicial | 3500,00 |
| B15 | Salário base final | 5000,00 |
| B16 | **Salário-hora** | `=B15/B13` (fórmula!) |
| B18 | Percentual HE (CCT) | 50% |
| B19 | Período total (meses) | `=DATEDIF(B7;B8;"M")` |

**Importante:** células de cálculo devem ser **fórmulas** (B16, B19), não valores escritos.

### Aba 2 — `HE` (Horas Extras)

| Coluna | Conteúdo |
|---|---|
| A | Mês/ano (lista todos os meses do período) |
| B | Salário-hora do mês = `Parâmetros!$B$16` (referência) |
| C | HE/dia = `MAX(0; Parâmetros!$B$12 - Parâmetros!$B$11)` |
| D | Dias úteis no mês (input ou fórmula) |
| E | HE no mês = `B*C*D` |
| F | Valor HE com adicional = `E*(1+Parâmetros!$B$18)` |

Linha final: **Subtotal HE** = `SUM(F:F)`

### Aba 3 — `Intervalo Intrajornada`

Dependendo da regra (pré ou pós-reforma), a fórmula muda. Estrutura sugerida:

| Coluna | Conteúdo |
|---|---|
| A | Mês/ano |
| B | Regra aplicável ("pré" ou "pós") |
| C | Salário-hora |
| D | Minutos suprimidos/dia |
| E | Dias úteis |
| F | Valor pré (se B="pré") = `C*1,5*E` |
| G | Valor pós (se B="pós") = `(C*D/60)*1,5*E` |
| H | Valor a aplicar = `IF(B="pré"; F; G)` |

Subtotal: `SUM(H:H)`

### Aba 4 — `Sobreaviso`

| Coluna | Conteúdo |
|---|---|
| A | Mês/ano |
| B | Salário-hora = `Parâmetros!$B$16` |
| C | Hora sobreaviso = `B/3` |
| D | Horas em sobreaviso no mês |
| E | Valor mensal = `C*D` |

Subtotal: `SUM(E:E)`

### Aba 5 — `Verbas CCT`

Uma linha por verba CCT, com período aplicável:

| Coluna | Conteúdo |
|---|---|
| A | Verba (auxílio refeição, alimentação, etc.) |
| B | Valor mensal CCT |
| C | Valor pago pelo banco |
| D | Diferença mensal = `B-C` |
| E | Meses no período |
| F | Total = `D*E` |

Subtotal: `SUM(F:F)`

### Aba 6 — `Danos Materiais`

| Coluna | Conteúdo |
|---|---|
| A | Item (celular, veículo, internet) |
| B | Valor mensal pleiteado |
| C | Meses |
| D | Total = `B*C` |

Subtotal: `SUM(D:D)`

### Aba 7 — `Danos Morais`

Apenas valor pleiteado e fundamento (não tem fórmula complexa).

### Abas 8-16 — Modo completo (uma por verba dos novos pedidos)

Seguir mesmo padrão: parâmetros referenciados, fórmulas vivas, subtotal no final.

- `Acúmulo de Funções`
- `Periculosidade`
- `Adicional Seguros`
- `Remuneração Variável (PPE)`
- `Equiparação Salarial`
- `Doença do Trabalho`
- `Dispensa Discriminatória`
- `Férias Fracionadas`
- `Auxílio Filho PCD`

### Aba — `Reflexos`

Tabela cruzada:

| Linha | Verba salarial | Total | DSR | 13º | Férias+1/3 | FGTS | Multa 40% | Total reflexos |
|---|---|---|---|---|---|---|---|---|

Cada coluna de reflexo é uma fórmula sobre o total da verba.

### Aba — `Correção Monetária`

Tabela mês a mês com:
- Valor histórico
- Índice (IPCA-E ou SELIC) — input manual ou via fórmula
- Valor atualizado = `histórico × índice`

### Aba final — `Resumo`

Tabela única referenciando os subtotais de cada aba:

| Verba | Subtotal | Aba de origem |
|---|---|---|
| Horas extras | `=HE!F100` | HE |
| Intervalo | `=Intervalo!H100` | Intervalo |
| ... | ... | ... |
| **TOTAL GERAL** | `=SUM(...)` | — |

## Como gerar (uso da skill xlsx)

Quando for gerar a planilha:

1. Carregar a skill `xlsx` (`/mnt/skills/public/xlsx/`).
2. Criar arquivo seguindo a estrutura acima.
3. **Manter as fórmulas vivas** (não substituir por valores fixos).
4. Salvar em `/mnt/user-data/outputs/Calculo_<NOME>_<DATA>.xlsx`.
5. Apresentar via `present_files` junto com o PDF.

## Marca de "rascunho" na planilha

Em todas as abas, célula A1 deve conter:

> "RASCUNHO — exige revisão por advogado(a) responsável antes de uso processual"

Formatada em vermelho, fundo amarelo claro, fonte 10pt negrito.

## Resultado

O sócio abre o Excel, mexe num parâmetro (ex.: aumenta o salário base), e vê **todos os totais recalcularem automaticamente**. É a auditoria que o conselho exigiu.
