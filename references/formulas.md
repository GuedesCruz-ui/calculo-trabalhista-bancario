# Fórmulas de Cálculo (v3 — revisado após auditoria de perícia real)

Manual de fórmulas da skill. Cada verba tem fundamento legal, fórmula matemática e exemplo numérico. **Não improvisar fórmulas** — se um caso não estiver coberto aqui, parar e perguntar ao usuário.

> **⚠️ ERROS CRÍTICOS FREQUENTES** — leia antes de calcular qualquer verba:
>
> 1. **RSR sobre HE é OBRIGATÓRIO** — nunca calcular HE sem RSR junto. Impacto típico: +20-25% sobre o valor de HE.
> 2. **Adicional HE: perguntar 50% (CLT) ou 75% (CCT FENABAN)** — a perícia judicial normalmente usa 50%, o advogado pode preferir 75%. NUNCA assumir sem perguntar.
> 3. **Quantidade de HE: perguntar o número exato** — não usar 22 dias fixos. O sistema PJe-Calc conta dias reais do mês incluindo sábados quando "sábado como dia útil = sim".
> 4. **Aviso Prévio CCT FENABAN existe** — é verba adicional de 30 dias além do aviso prévio legal. Perguntar SEMPRE em casos FENABAN.
> 5. **Correção monetária IPCA-E é obrigatória** — aplicar mês a mês sobre cada verba histórica (Súmula 381 TST). Nunca entregar valores sem correção.
> 6. **FGTS: calcular sobre o total remuneratório mensal** — não somar FGTS isolado de cada verba. A base é a REMUNERAÇÃO TOTAL DEVIDA (salário + HE + equiparação + etc.) menos o recolhido.
> 7. **Equiparação salarial ≠ Acúmulo de funções** — perguntar a tese. Na equiparação salarial a diferença é INTEGRAL (salário paradigma − salário pago), não um percentual.

## Convenções gerais

- **Salário-hora normal** = Salário base ÷ (jornada mensal em horas)
- **Jornada mensal**:
  - Bancário comum (6h/dia): **180 horas/mês** (Súmula 124 TST)
  - Cargo de confiança bancária art. 224 §2º (8h/dia): **220 horas/mês**
- **Período em meses:** quando não for inteiro, usar fração (dias ÷ 30).
- **Correção monetária:** SEMPRE aplicar IPCA-E acumulado desde o mês seguinte ao vencimento de cada parcela (Súmula 381 TST). Se não for possível calcular mês a mês, indicar no parecer que os valores são nominais e subestimados.

---

## §1 — Horas Extras + RSR (SEMPRE JUNTOS)

**Fundamento:** CF art. 7º XVI; CLT arts. 59 e 224; Súmula 124 TST; Súmula 264 TST; Súmula 113 TST (DSR bancário); CCT-FENABAN.

### Passo 1 — Confirmar com o advogado ANTES de calcular
```
Pergunta obrigatória 1: "Qual adicional aplicar?"
  → 50% (CLT — padrão em perícia judicial)
  → 75% (CCT FENABAN — mais favorável ao trabalhador)

Pergunta obrigatória 2: "Quantas horas extras por dia? Trabalhava sábados?"
  → Número de HE diárias
  → Se sábado como dia útil: sim/não
  → Resultado: HE mensais = HE diárias × dias úteis reais (incluindo sábados se aplicável)
  → NÃO usar 22 dias fixos — usar calendário real ou perguntar ao advogado

Pergunta obrigatória 3: "Aplicar RSR?" (sempre sim para HE salariais)
```

### Passo 2 — Fórmula HE
```
Salário-hora normal = Salário ÷ Divisor (180 para bancário comum)
Valor da HE         = Salário-hora × (1 + adicional)  ← 1,50 ou 1,75 conforme escolha
HE no mês           = Valor da HE × Qtde HE no mês
HE no período       = Σ(HE de cada mês) corrigido por IPCA-E mês a mês
```

### Passo 3 — RSR sobre HE (OBRIGATÓRIO — nunca omitir)
```
RSR mensal = (HE mensal ÷ dias úteis do mês) × (dias de repouso + feriados do mês)

Exemplo julho/2022 (SP): 26 dias úteis, 5 repousos
  RSR = (3.000 ÷ 26) × 5 = R$ 576,92

RSR no período = Σ(RSR de cada mês) corrigido por IPCA-E mês a mês
```

> **Por que RSR sobre HE?** O empregado que trabalha horas extras em dias úteis tem direito a que essa remuneração extra também se reflita no repouso semanal. A omissão é um dos erros mais frequentes e mais caros — impacto típico de 20-25% sobre o valor bruto de HE.

### Citações a buscar
- Súmula 124 TST — divisor 180 bancário
- Súmula 113 TST — RSR bancário (domingos)
- Súmula 264 TST — composição da remuneração para HE
- OJ 394 SDI-1 TST — RSR sobre HE (verificar status atual via web_search)

---

## §2 — Intervalo intrajornada suprimido

**Fundamento:** CLT art. 71; Súmula 437 TST (pré); Lei 13.467/2017 (pós); art. 71 §4º (atual).

### Pré-Reforma (até 10/11/2017) — Súmula 437 TST
```
Valor por dia = Salário-hora × 1,5  (hora cheia + 50%)
Total = Valor por dia × dias de supressão no período
```
Natureza salarial → cabe reflexos (RSR, 13º, férias+1/3, FGTS, aviso prévio).

### Pós-Reforma (a partir de 11/11/2017) — art. 71 §4º
```
Valor por dia = (Salário-hora × min_suprimidos / 60) × 1,5
Total = Valor por dia × dias de supressão no período
```
Natureza indenizatória → não cabe reflexos.

### Contratos que cruzam 11/11/2017
Segmentar (cada regra no seu período) ou aplicar regra única — **perguntar ao usuário** (ver `reforma-trabalhista.md`).

---

## §3 — Sobreaviso

**Fundamento:** CLT art. 244 §2º (analogia); Súmula 428 TST.

### Fórmula
```
Hora de sobreaviso = Salário-hora × 1/3
Valor mensal       = Hora de sobreaviso × horas em sobreaviso no mês
Total              = Σ (valor mensal) corrigido por IPCA-E
```

### Súmula 428 TST (essencial)
- Item I: uso de instrumentos telemáticos por si só não caracteriza sobreaviso.
- Item II: caracteriza-se quando o trabalhador, à distância e submetido a controle patronal, permanece em regime de plantão aguardando chamado durante o descanso.

Natureza salarial → cabe reflexos (RSR, 13º, férias+1/3, FGTS, aviso prévio).

---

## §4 — Verbas de CCT descumpridas

**Fundamento:** CF art. 7º XXVI; CLT art. 611+; CCT-FENABAN do período.

### Procedimento
1. **Buscar a CCT-FENABAN** via `web_search` (sites: `contraf.org.br`, sistema mediador MTE).
2. Identificar valor mensal devido por cada verba.
3. Calcular: valor mensal × meses de descumprimento, corrigido por IPCA-E.
4. Se houve aumento durante o período, aplicar cada valor no seu intervalo.

### Itens típicos
- Auxílio-refeição (por dia útil)
- Auxílio-alimentação / cesta-alimentação (mensal)
- 13ª cesta alimentação (anual)
- Auxílio home office (a partir de 2020)
- Auxílio-creche / Auxílio filho PCD

### Fórmula genérica
```
Valor devido no período = Σ (valor CCT × meses dentro de cada vigência) × IPCA-E
```

### Natureza
Em regra **indenizatória** (Súmula 241 TST sobre auxílio-alimentação só para casos específicos — buscar e confirmar).

---

## §5 — Danos materiais (uso de bens próprios)

**Fundamento:** CLT art. 2º (riscos do empregador); CC art. 884.

### Fórmula
```
Total = Valor mensal pleiteado × meses de uso
```

### Referências práticas do escritório (ponto de partida)
| Item | Valor mensal | Observação |
|---|---|---|
| Celular pessoal | ~R$ 120 | Pode ser maior se uso intensivo |
| Veículo particular | ~R$ 300 | Pode ser maior conforme km |
| Internet/luz home office | Variável | Conforme prova |

Natureza **indenizatória** → sem reflexos.

---

## §6 — Danos morais

**Fundamento:** CF art. 5º V e X; CLT arts. 223-A a 223-G (tarifação pós-reforma).

### Procedimento
1. Valor é pleiteado pela parte — a skill registra.
2. Buscar julgados em casos análogos (TST/TRT) via `web_search`.
3. Verificar status atual da constitucionalidade do art. 223-G no STF (ADIs 6.050, 6.069, 6.082) — buscar antes de citar como inconstitucional.

---

## §7 — Verbas rescisórias (sob demanda)

**Fundamento:** CLT arts. 477+; arts. 487-491; Lei 8.036/90; Lei 12.506/2011; CCT-FENABAN.

### Aviso prévio legal (Lei 12.506/2011)
```
Dias = 30 + (anos completos × 3), limitado a 90
Valor = (Salário ÷ 30) × Dias
Corrigir por IPCA-E até a data de referência
```

### ⚠️ Aviso Prévio CCT FENABAN — VERBA ADICIONAL OBRIGATÓRIA
```
A CCT FENABAN prevê aviso prévio adicional de 30 dias além do legal.
Valor CCT = (Salário ÷ 30) × 30
Total AP = AP legal + AP CCT

Exemplo: 3 anos de casa
  AP legal = 39 dias → R$ 7.800
  AP CCT   = 30 dias → R$ 6.000
  Total    = R$ 13.800 (antes da correção IPCA-E)
```
> **Sempre perguntar ao advogado:** a cláusula CCT de AP adicional aplica ao caso concreto? Verificar vigência da cláusula via web_search.

### Multa de 40% FGTS
```
Base = FGTS TOTAL acumulado durante o contrato (estimado: 8% × Σ remunerações devidas mensais)
Multa = Base × 40%
Corrigir por IPCA-E
```
> **ATENÇÃO:** a base da multa 40% é o FGTS TOTAL devidos durante o contrato (incluindo sobre HE, equiparação, etc.), NÃO apenas 8% × salário × meses. Usar a mesma base do §FGTS abaixo.

### Férias proporcionais + 1/3
```
Avos = meses no período aquisitivo (15+ dias = 1 avo)
Valor = (Salário × Avos / 12) × 4/3
```

### 13º proporcional
```
Avos = meses no ano (15+ dias = 1 avo)
Valor = Salário × Avos / 12
```

### Saldo de salário
```
Saldo = (Salário ÷ 30) × dias trabalhados no mês da rescisão
```

### Multas dos arts. 467 e 477 §8º CLT
- Art. 467: 50% sobre verbas rescisórias incontroversas não pagas no prazo.
- Art. 477 §8º: 1 salário se descumprido o prazo de 10 dias para pagamento.

---

## §8 — Reflexos (aplicar sempre sobre verbas salariais)

Reflexos cabem em verbas de **natureza salarial**. Não cabem para indenizações puras (danos morais/materiais, intervalo pós-reforma, em regra).

### RSR (Repouso Semanal Remunerado) — ver §1, Passo 3
Calcular conforme fórmula do §1. **Nunca omitir quando há HE.**

### 13º salário
```
Reflexo = (Total da verba salarial no ano × avos do ano) ÷ 12
```

### Férias + 1/3
```
Reflexo = (Total verba salarial no período aquisitivo × avos) ÷ 12 × 4/3
```
> Atenção: férias são calculadas por período aquisitivo (junho a junho para FENABAN bancários, geralmente). Não somar anualmente de forma genérica — calcular por período.

### FGTS — BASE CORRETA
```
⚠️ A base do FGTS NÃO é calculada sobre cada verba isolada.

Remuneração total devida mensal = Salário + HE do mês + RSR do mês + Equiparação do mês + outras verbas salariais
FGTS devido = Remuneração total devida × 8%
FGTS recolhido = Salário pago × 8%
Diferença FGTS do mês = FGTS devido − FGTS recolhido
Total FGTS = Σ(diferenças mensais) corrigido por IPCA-E

Exemplo (caso Vinicius, mês típico):
  Devida: R$6.000 (sal) + R$3.000 (HE) + R$5.000 (equiparação) = R$14.000
  FGTS devido:    8% × R$14.000 = R$1.120
  FGTS recolhido: 8% × R$6.000  = R$480
  Diferença:      R$640/mês
```

### Aviso prévio
```
Reflexo sobre HE = (HE média mensal ÷ 30) × dias de aviso prévio
Reflexo sobre equiparação = (diferença mensal ÷ 30) × dias de aviso prévio
```

**Atenção:** Súmula 376 TST veda bis in idem. Verificar OJ 394 SDI-1 e jurisprudência atual antes de aplicar reflexo do DSR sobre demais reflexos.

---

## §9 — Correção monetária e juros (OBRIGATÓRIA em cálculo completo)

**Fundamento:** STF Tema 1.191; ADCs 58 e 59 (2020); Súmula 381 TST; Lei 14.905/2024.

### ⚠️ Regra obrigatória
Para qualquer cálculo que envolva verbas históricas (não pagas no passado), a correção monetária pelo IPCA-E é **OBRIGATÓRIA** — não é opção. Apresentar valores sem correção significa subestimar o crédito do trabalhador.

### Tese consolidada (verificar status via web_search)
- **Pré-judicial** (vencimento → ajuizamento): IPCA-E
- **Judicial** (ajuizamento → pagamento): SELIC
- Correção acumula a partir do mês SEGUINTE ao vencimento de cada parcela (Súmula 381 TST)

### Procedimento
1. Para cada verba, calcular o valor nominal de cada mês.
2. Multiplicar pelo índice IPCA-E acumulado desde o mês seguinte ao vencimento até a data de referência.
3. Se impossível calcular mês a mês (por falta de dados), usar índice médio do período e indicar como estimativa.
4. Indicar claramente a data-base da atualização no parecer.

### Estimativa rápida de impacto IPCA-E
| Período passado | Fator estimado de correção |
|---|---|
| 1 ano | ~1,05x (5%) |
| 2 anos | ~1,10x (10%) |
| 3 anos | ~1,16x (16%) |
| 4+ anos | ~1,20x+ (20%+) |
> Esses são valores de referência. Sempre buscar o índice real via web_search antes de aplicar.

---

## §10 — Acúmulo de funções

**Fundamento:** CLT art. 456 parágrafo único (a contrario); jurisprudência TST/TRT.

### ⚠️ Distinguir de Equiparação Salarial (§14)
```
Acúmulo de funções: empregado faz funções ALÉM das contratadas
  → adicional percentual (30%-40%) sobre o salário base
  → NÃO é a diferença integral de salário

Equiparação salarial: empregado faz a MESMA função de um paradigma que ganha mais
  → diferença INTEGRAL (salário paradigma − salário pago)
  → ver §14
```

### Quando cabe acúmulo
Quando o trabalhador exerce simultaneamente, com habitualidade e sem contraprestação adicional, função estranha à originalmente contratada — quebrando a comutatividade do contrato.

Casos típicos no bancário:
- Caixa que também faz tesouraria
- Bancário que opera carro forte
- Atendente que também é caixa

### Fórmula
```
Adicional = Salário base × Percentual × Meses de acúmulo
Total = Σ(adicionais mensais) corrigido por IPCA-E
```

### ⚠️ DEFAULT OBRIGATÓRIO — percentual
```
DEFAULT = 30%  (quando o advogado não especificar)
Usar 40% somente com jurisprudência do TRT local que suporte — buscar e citar.
NUNCA usar percentual abaixo de 30% — fora do range jurisprudencial consolidado.
```

### ⚠️ REFLEXOS OBRIGATÓRIOS — incluir no total apresentado
Natureza salarial → reflexos são OBRIGATÓRIOS e devem ser calculados e somados:
```
Fator de reflexos estimado = 36%  (13%/12 + 11,11% férias + 8% FGTS + RSR ≈ 36%)
Total Acúmulo c/ reflexos  = Adicional_base × 1,36

Exemplo (sal R$3.739, 30%, 23 meses, fator 1,36):
  Base     = 3.739 × 30% × 23 = R$25.799,10
  Reflexos = R$25.799,10 × 36% = R$9.288
  Total    = R$35.087  ← este é o valor a apresentar no dashboard
```
O dashboard deve exibir o total COM reflexos. Nunca a base isolada.

---

## §11 — Periculosidade

**Fundamento:** CLT art. 193; NR-16; Súmula 364 TST; Lei 12.740/2012.

### Fórmula
```
Adicional_base = Salário base × 30% × meses de exposição
Total = Σ corrigido por IPCA-E
```

Atenção: incide sobre o **salário base** (Súmula 191 TST — verificar versão atual via web_search).

### ⚠️ REFLEXOS OBRIGATÓRIOS — incluir no total apresentado
Natureza salarial → reflexos são OBRIGATÓRIOS e devem ser calculados e somados:
```
Fator de reflexos estimado = 36%  (13%/12 + 11,11% férias + 8% FGTS + RSR ≈ 36%)
Total Periculosidade c/ reflexos = Adicional_base × 1,36

Exemplo (sal R$3.739, 30%, 23 meses):
  Base     = 3.739 × 30% × 23 = R$25.799,10
  Reflexos = R$25.799,10 × 36% = R$9.288
  Total    = R$35.087  ← este é o valor a apresentar no dashboard
```
O dashboard deve exibir o total COM reflexos. Nunca a base isolada.

---

## §12 — Adicional por venda de seguros

**Fundamento:** Súmula 93 TST; CLT art. 8º + art. 9º.

### Fórmula (mais comum em pleitos)
```
Adicional = Salário base × 1/15 × meses
Total = Σ corrigido por IPCA-E
```
Ou pleito de arbitramento judicial com base na média de comissões.
Natureza salarial → cabe reflexos.

---

## §13 — Remuneração variável / PPE

**Fundamento:** CLT art. 457 §1º; jurisprudência sobre regulamentos internos.

### Procedimento
1. **Pedir documentos** (regulamento do PPE, holerites) — sem documentos, cálculo é estimativo.
2. Calcular diferença entre o que era devido pelo regulamento e o que foi pago.
3. Marcar no parecer como "pleito a quantificar após análise documental completa".
Natureza salarial → cabe reflexos.

---

## §14 — Equiparação salarial (art. 461 CLT)

**Fundamento:** CLT art. 461; Súmula 6 TST.

### ⚠️ Diferença crítica: Equiparação vs. Desvio de Função vs. Acúmulo
```
Equiparação salarial (art. 461):
  - Existe um PARADIGMA específico (empregado identificado que faz a mesma função e ganha mais)
  - Diferença = Salário paradigma − Salário reclamante → aplicada INTEGRALMENTE mês a mês
  - NÃO é um percentual sobre o salário atual

Desvio de função:
  - Reclamante faz função diferente da que foi contratado (sem paradigma específico)
  - Pleito de diferença salarial baseada no salário da função exercida
  - Geralmente há uma tabela salarial ou valor de mercado como referência

PERGUNTAR SEMPRE: "Qual é a tese jurídica? Equiparação com paradigma identificado, ou desvio de função?"
```

### Requisitos (art. 461 CLT — verificar pré/pós Reforma 2017)
1. Mesma função e mesmo empregador
2. Diferença na função inferior a 2 anos
3. Tempo no emprego inferior a 4 anos (introduzido pela reforma)
4. Idêntica produtividade e perfeição técnica
5. Sem quadro de carreira homologado

### Fórmula
```
Diferença mensal = Salário paradigma − Salário reclamante
Total nominal    = Σ(diferença × meses de coexistência)
Total corrigido  = Σ(diferença do mês × IPCA-E acumulado desde aquele mês)

Exemplo (caso Vinicius):
  Paradigma: R$11.000 / mês | Reclamante: R$6.000 / mês
  Diferença: R$5.000/mês × 42 meses = R$210.000 nominal
  Com IPCA-E (~9,3%): ≈ R$229.471,78 corrigido ✓
```

Natureza salarial → cabe reflexos (13º, férias+1/3, FGTS, aviso prévio, RSR).

### Citações a buscar
- Súmula 6 TST (texto atual completo, todos os incisos)
- Jurisprudência sobre equiparação no setor bancário
- Decisões pós-reforma sobre novos requisitos do art. 461

---

## §15 — Doença do trabalho / dano existencial

**Fundamento:** Lei 8.213/91 art. 118; Súmula 378 TST; CC art. 927 parágrafo único.

### Fórmula (indenização do período de estabilidade)
```
Indenização = Salário × 12 meses + reflexos (13º, férias+1/3, FGTS+40%)
Total corrigido = Σ corrigido por IPCA-E
```
Atenção: exige laudo médico ou perícia. Anotar no parecer.

---

## §16 — Dispensa discriminatória

**Fundamento:** Lei 9.029/95; Súmula 443 TST.

### Fórmula (indenização — alternativa à reintegração)
```
Indenização = (Salário × meses entre dispensa e julgamento) × 2 + reflexos
Total corrigido = Σ corrigido por IPCA-E
```

### ⚠️ DEFAULT OBRIGATÓRIO — período processual (fonte de divergência crítica)
```
Quando o advogado NÃO informar o período estimado até julgamento:
  DEFAULT = 24 meses  (tempo médio TRT 1ª instância — CNJ Justiça em Números)
  Valor padrão = 2 × Salário × 24

  Alternativas que o advogado pode escolher explicitamente:
    12 meses → TRT com pauta célere
    24 meses → DEFAULT (TRT médio)
    36 meses → varas com alta carga processual
```
SEMPRE declarar explicitamente no parecer e no dashboard qual período foi assumido.
NUNCA calcular sem declarar — é a principal causa de divergência entre execuções.

---

## §17 — Férias fracionadas irregularmente

**Fundamento:** CLT arts. 134 e 137.

### Regra pré-reforma: um único período ou máximo dois (sendo um ≥10 dias corridos)
### Regra pós-reforma: até 3 períodos (um ≥14 dias, outros ≥5 dias)
```
Para cada período com fracionamento irregular:
  Valor = (Salário do período + 1/3) × 2  ← pagamento em dobro (art. 137 CLT)
```

---

## §18 — Auxílio creche / Auxílio filho PCD

**Fundamento:** CCT-FENABAN (cláusulas específicas); CF art. 7º XXV.

### Fórmula
```
Total = Valor mensal CCT × meses de descumprimento
Total corrigido = Σ corrigido por IPCA-E
```

---

## §FGTS — FGTS total (base correta — ver também §8)

```
Para cada mês do contrato:
  Remuneração total devida = Salário + Equiparação (se houver) + HE (se houver) + RSR (se houver) + outras verbas salariais
  FGTS devido = Remuneração total devida × 8%
  FGTS recolhido = Salário pago × 8%  (base recolhida pelo banco)
  Diferença do mês = FGTS devido − FGTS recolhido

FGTS total = Σ(diferenças mensais) corrigidas por IPCA-E

Multa FGTS (rescisão DSJC):
  Base = FGTS total DEVIDO acumulado (não apenas a diferença)
  Multa = Base × 40%
```

---

## Casos especiais e armadilhas

- **Bancário 6h → cargo de confiança 8h ao longo do contrato:** divisor diferente em cada período.
- **Reflexo sobre reflexo:** vedado (Súmula 376 TST).
- **OJ 394 SDI-1:** teve guinada jurisprudencial. Buscar status atual via `web_search`.
- **Teto da Lei 9.029/95 (dobra):** algumas decisões limitam a dobra apenas até a data do ajuizamento. Verificar.
- **Periculosidade x insalubridade:** vedado o cumulativo (art. 193 §2º CLT). O trabalhador opta pela mais favorável.
- **RSR bancário:** Súmula 113 TST — repouso semanal do bancário é o domingo (sábado é dia não trabalhado, mas pode ser dia útil para fins de contagem dependendo da CCT — verificar).
- **IPCA-E vs. SELIC:** ADC 58/STF fixou IPCA-E pré-judicial e SELIC judicial. Verificar status atual via web_search (pode haver alteração legislativa posterior a 2020).
