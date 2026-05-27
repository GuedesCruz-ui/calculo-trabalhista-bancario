# Coleta de Dados — Roteiro de Entrevista (v3)

Este é o roteiro padrão. Use `ask_user_input_v0` para opções discretas e perguntas em texto livre quando precisar de números/datas/descrições.

**Regra de ouro:** se o usuário já informou algo no prompt inicial, NÃO repita — apenas confirme e siga. Se enviou tudo de uma vez, valide o que falta antes de prosseguir.

**Modo rápido vs Modo completo:** o modo rápido cobre os blocos A, B, C e D1-D6. O modo completo acrescenta os blocos D8-D16. Os blocos E (reflexos), F (correção) e G (confirmação) são sempre executados.

---

## ⚠️ PERGUNTAS CRÍTICAS — NUNCA PULAR

As perguntas abaixo causaram erros graves de cálculo no passado. São **obrigatórias** mesmo no modo rápido:

1. **Adicional de HE a usar:** 50% (CLT — padrão em perícia judicial) ou 75% (CCT FENABAN — mais favorável ao reclamante)? Perguntar sempre ao advogado antes de calcular.
2. **RSR sobre HE:** SEMPRE calcular RSR junto com HE. Não é reflexo opcional — é cálculo automático. Ver fórmula em formulas.md §RSR.
3. **Sábados como dia útil:** o reclamante trabalhava aos sábados? Se sim, incluir na contagem de dias úteis para RSR e na quantidade de HE mensal.
4. **Quantidade exata de HE/dia:** não usar estimativa genérica (ex: 44h/mês). Perguntar: horas por dia × dias por semana, incluindo sábados se aplicável.
5. **Equiparação salarial vs. Acúmulo de funções:** se o usuário mencionar "função de outro cargo" ou "salário de paradigma", perguntar QUAL tese se aplica — são cálculos completamente diferentes (ver D12 e D8).
6. **Aviso Prévio CCT FENABAN:** se o banco for FENABAN, sempre verificar se cabe AP-CCT adicional de 30 dias (além do AP legal). Ver D7.
7. **IPCA-E é OBRIGATÓRIO:** correção monetária (Bloco F) não é opcional — sempre aplicar IPCA-E desde a data de vencimento de cada verba.

---

## Bloco A — Identificação e contrato

1. **Nome do reclamante** (texto livre)
2. **CPF** (opcional, mas útil)
3. **Nome do banco/empregador** (texto livre) — confirmar se é banco FENABAN (Bradesco, Itaú, Santander, CEF, BB, etc.)
4. **Cargo exercido** (texto livre — base para classificar 6h vs 8h)
5. **Cidade onde trabalhou** (define TRT competente)
6. **Data de admissão** (DD/MM/AAAA)
7. **Data de demissão** (DD/MM/AAAA) ou "ainda ativo"
8. **Motivo da rescisão** (sem justa causa, com justa causa, pedido de demissão, acordo art. 484-A, rescisão indireta, ou "ainda ativo")

## Bloco B — Jornada (sempre perguntar)

9. **Você batia ponto?** sim/não/às vezes
   - Se "não": cargo de confiança real ou banco não fornecia? (define se cabe pleito de HE com prova testemunhal — Súmula 338 TST inverte ônus quando o banco não junta cartão)
10. **Jornada contratual:** botões → "6h diárias / 30h semanais (bancário comum — art. 224 CLT)" / "8h diárias / 40h semanais (cargo de confiança — art. 224 §2º CLT)" / "Outra (descrever)"
11. **Tinha subordinados?** (caracteriza ou afasta cargo de confiança real — Súmula 287 TST)
12. **Poderia repassar crédito além do autorizado no sistema?** (idem — caracteriza fidúcia bancária especial)
13. **Jornada efetivamente cumprida:** texto livre. "ENTRADA - SAÍDA com intervalo de XXmin, de SEG a SEX". Exemplo: "08h às 18h com 30 min de intervalo, segunda a sexta".
14. **Almoçava em quanto tempo?** (caracteriza supressão do intervalo)
15. **Trabalhava aos sábados?** sim/não — se sim, qual horário. ⚠️ Importante para RSR e contagem de HE mensal.
16. **Houve variação relevante de jornada ao longo do contrato?** sim/não — se sim, listar períodos

## Bloco C — Salário

17. **Salário base na admissão** (R$)
18. **Salário base na demissão** (R$) — ou último salário se ativo
19. **Houve evolução salarial relevante?** sim/não — se sim, pedir tabela de salários por período. Se não souber detalhar, calcular pela média (informar isso como premissa no parecer).

---

## Bloco D — Verbas a pleitear

Para cada item abaixo, perguntar via `ask_user_input_v0` se o usuário quer pleitear. Só seguir aos subitens se "Sim".

**Sempre que houver alerta proativo** disparado por uma resposta (ver `alertas-proativos.md`), avisar o usuário e perguntar se deseja incluir o pleito sugerido.

### D1 — Horas extras

> ⚠️ ATENÇÃO: Horas extras têm 3 sub-perguntas obrigatórias antes de calcular.

- Pleitear HE? (sim/não)
- Se sim, perguntar obrigatoriamente:

  **D1.a — Adicional de HE:**
  > "Qual adicional de HE devo usar?
  > - 50% (CLT — padrão adotado em perícias judiciais e cálculos do PJe-Calc)
  > - 75% (CCT FENABAN — mais favorável ao reclamante, mas pode ser contestado pelo banco)
  > Se não souber, use 50% como padrão conservador."

  **DEFAULT quando dados chegam sem confirmação explícita = 50% (CLT)**
  ⚠️ Qualquer que seja o percentual usado, declarar EXPLICITAMENTE no G1 (confirmação de premissas):
  > "Adicional de HE adotado: **50% CLT** (conservador). Para usar 75% CCT FENABAN, confirmar com o advogado."
  Nunca silenciar sobre o percentual usado — é fonte crítica de divergência entre execuções.

  **D1.b — Quantidade de HE:**
  > "Quantas horas extras por dia o reclamante fazia? E em quantos dias por semana (incluindo sábado se trabalhava)?"
  > Não usar estimativa de 44h/mês como padrão — calcular a partir da resposta:
  > `HE mensal = HE/dia × dias úteis por semana × (semanas no mês)`
  > Se trabalhava sábados: incluir sábados na contagem de dias úteis.

  **D1.c — RSR sobre HE (OBRIGATÓRIO):**
  > RSR é calculado automaticamente junto com HE. Não precisa perguntar — sempre incluir.
  > Ver fórmula completa em formulas.md §RSR.
  > `RSR mensal = (HE mensal ÷ dias úteis do mês) × (domingos + feriados do mês)`

- **Buscar a CCT-FENABAN do período via `web_search`** para confirmar o percentual se necessário.

### D2 — Intervalo intrajornada suprimido
- Houve supressão? (sim/não — atenção ao item 14: se "almoçava em 30min" com jornada de 8h, supressão evidente)
- Quantos minutos por dia? Período da supressão (contrato todo ou parte)?
- **Se cruza 11/11/2017:** perguntar regra a aplicar (pré-reforma / pós-reforma / segmentar — ver `reforma-trabalhista.md`)

### D3 — Sobreaviso
- **Banco te deu celular corporativo?** (gatilho — Súmula 428 TST)
- **Era comum atender clientes pelo celular após sair da agência?**
- Houve sobreaviso configurado? Quantas horas/dias por mês? Em qual período?
- Premissa: 1/3 da hora normal sobre as horas em que ficou aguardando chamado.

### D4 — Verbas de CCT descumpridas
- Houve descumprimento? (sim/não)
- Itens típicos no bancário (perguntar quais):
  - Auxílio-refeição
  - Auxílio-alimentação (cesta alimentação)
  - 13ª cesta alimentação
  - Auxílio home office (após 2020)
  - Outros — listar
- Para cada: valor mensal devido (se souber) e período. Se não souber, **buscar na CCT-FENABAN via `web_search`**. Se busca falhar, marcar para preenchimento manual.

### D5 — Danos materiais
- **Nos atendimentos, havia necessidade de ir presencialmente e usar veículo próprio?**
- **Recebia algum valor por km?** (quantifica diferença a pleitear)
- **Usava celular pessoal a serviço? Internet em home office sem auxílio?**
- Itens típicos e referências práticas do escritório:
  - Celular pessoal: **DEFAULT = R$ 120/mês** (não usar R$80 — este é o valor de referência do escritório)
  - Veículo particular (~R$ 300/mês — pode variar conforme km)
  - Internet/luz em home office
- Para cada item: valor mensal pleiteado e período.
- ⚠️ Quando o advogado não informar o valor do celular, usar **R$ 120/mês** como default determinístico.

### D6 — Danos morais (perguntas qualitativas do script)
- **Já teve problema com a chefia?**
- **Havia exposição de ranking na agência?**
- **Era comum ameaças de demissão?**
- **Era comum comparar você com outros empregados?**
- Se alguma resposta for "sim": há pleito de danos morais? Qual valor? Qual fundamento principal (assédio moral, metas abusivas, exposição vexatória, acidente de trabalho)?

### D7 — Verbas rescisórias (sob demanda)
- Pleitear verbas rescisórias? (sim/não — pular se não)
- Se sim:
  - Já tenho modalidade da rescisão (Bloco A8) — confirmar
  - O que pleitear (aviso prévio indenizado, multa do 40% FGTS, férias proporcionais + 1/3, 13º proporcional, saldo de salário, multas dos arts. 467 e 477 §8º CLT etc.)

  **D7-FENABAN — Aviso Prévio CCT (OBRIGATÓRIO para bancos FENABAN):**
  > ⚠️ Se o empregador for banco FENABAN, perguntar:
  > "A CCT FENABAN prevê aviso prévio adicional de 30 dias (além do AP legal da Lei 12.506/2011). Deseja incluir esse pleito?"
  > Fórmula: `AP-CCT = (Salário ÷ 30) × 30 dias`
  > Exemplo: R$6.000 ÷ 30 × 30 = R$6.000,00 (valor nominal, antes de IPCA-E)
  > Base: Cláusula de aviso prévio das CCTs FENABAN (verificar cláusula específica do período).
  > **Não confundir com o AP legal** — são duas verbas separadas no cálculo.

---

## ⏸️ Pausa: modo rápido termina aqui

Se o usuário escolheu **modo rápido**, pular direto para o **Bloco E (Reflexos)**.

Se escolheu **modo completo**, seguir para D8.

---

## Bloco D — Modo Completo (continuação)

### D8 — Acúmulo de funções

> ⚠️ ATENÇÃO: Acúmulo de funções ≠ Equiparação salarial. São teses distintas com cálculos distintos.
> - **Acúmulo de funções:** reclamante exercia FUNÇÕES EXTRAS além do seu cargo (ex: fazia caixa sendo gerente). Cálculo = % adicional sobre salário (30-40%).
> - **Equiparação salarial (D12):** reclamante fazia o MESMO trabalho que um colega que ganhava mais. Cálculo = diferença integral de salário (ver D12).
> Se o usuário mencionar as duas situações, perguntar qual se aplica antes de calcular.

- **Fazia função de caixa?** (gatilho — pleito de acúmulo)
  - Se sim: recebia gratificação? Teve que fazer alguma restituição (saldo negativo)?
- **E tesouraria?** Recebia carro forte? Fazia transporte de numerário?
- Se houve acúmulo: descrever as funções acumuladas e o período. (Não há tarifação legal — usual é pleitear 30%-40% sobre o salário, conforme jurisprudência do TST/TRT a buscar.)

### D9 — Periculosidade
- **Sabe se na agência tinha subsolo com geradores de energia?** (gatilho — NR-16, anexo 2)
- **Em qual andar você trabalhava?** (proximidade a geradores de alta potência caracteriza)
- Premissa: Súmula 364 TST + NR-16. Adicional de 30% sobre o salário base, no período.

### D10 — Adicional por venda de seguros
- **Vendia seguros (Porto Seguro, Allianz, Tokio Marine, Azul, HDI, Mapfre, ou outros)?**
- **Tinha metas de vendas de seguros?**
- Se sim: discutir aplicação da Súmula 93 TST (gratificação por acumulação de função extracontratual). Pleito típico: 1/15 ao mês sobre a remuneração ou valor a arbitrar.

### D11 — Remuneração variável / Programa Próprio Específico (PPE)
- **Além do salário fixo e do PLR, recebia alguma remuneração variável?**
- **Em média, quanto recebia por trimestre/semestre?**
- **Sabe qual era o teto que poderia atingir?**
- **Esses valores variavam muito?**
- Se houver suspeita de pagamento abaixo do devido: pleito de diferenças do PPE. **Pedir documentos** (regulamentos, holerites) — sem isso, o cálculo é apenas estimativo. Anotar no parecer como "pleito a ser quantificado após análise documental".

### D12 — Equiparação salarial (art. 461 CLT)

> ⚠️ ATENÇÃO CRÍTICA: Equiparação salarial ≠ Acúmulo de funções.
> - **Equiparação** = reclamante e paradigma fazem MESMA função, mesmo empregador, diferença de até 4 anos na função (pós-reforma) ou 2 anos (pré-reforma). Cálculo = DIFERENÇA INTEGRAL de salário, mês a mês, por TODOS os meses de coexistência.
> - Fórmula: `Diferença mensal = Salário paradigma − Salário reclamante` (valor integral, não percentual)
> - Exemplo: R$11.000 − R$6.000 = R$5.000/mês × 42 meses = R$210.000 nominal (+ IPCA-E ≈ R$229.471)
> - **NUNCA calcular como percentual do salário** — isso é o erro típico de confundir com acúmulo.

- **Tinha alguém que fazia a mesma coisa que você e ganhava mais, com diferença de até 2 anos na função (pré-reforma) ou 4 anos (pós-reforma)?**
- Se sim, perguntar obrigatoriamente:
  - Nome/cargo do paradigma
  - **Salário do paradigma** (R$ — valor EXATO, não estimado)
  - Função que ambos exerciam
  - Período de coexistência (mês inicial e mês final)
  - O paradigma ainda trabalhava no banco quando reclamante saiu?
- Premissa: Súmula 6 TST. Diferença salarial × meses de coexistência + reflexos (13º, férias, FGTS, AP).

### D13 — Doença do trabalho / dano existencial
- **Já foi afastado pelo INSS? Qual doença?**
- **Se não foi afastado, já teve algum atestado de doença psiquiátrica?**
- Se sim: discutir nexo com o trabalho, estabilidade acidentária (art. 118 Lei 8.213/91, Súmula 378 TST), eventual indenização por dano existencial.

### D14 — Dispensa discriminatória
- **O que o banco alegou na sua demissão?**
- Se houve doença grave (HIV, câncer, depressão grave) próxima à dispensa: aplicar Súmula 443 TST (presunção de discriminação). Pleito de reintegração ou indenização em dobro.

### D15 — Férias fracionadas irregularmente
- **Costumava fracionar férias?**
- Se sim: como era o fracionamento? (Pré-reforma: art. 134 §1º CLT proibia fracionamento, salvo casos excepcionais. Pós-reforma 11/11/2017: permite até 3 períodos, sendo um de no mínimo 14 dias e os outros de no mínimo 5 dias.)
- Se houve fracionamento irregular: pleito de pagamento em dobro das férias irregularmente fracionadas (art. 137 CLT).

### D16 — Auxílio filho PCD / auxílio creche
- **Possui filhos? Receberam auxílio creche?**
- **O banco paga auxílio em casos de filhos PCD — seria seu caso?**
- Se sim: identificar cláusula da CCT, valor mensal devido, período, e se houve pagamento.

---

## Bloco E — Reflexos (perguntar caso a caso)

> ⚠️ ATENÇÃO: RSR sobre HE NÃO está neste bloco. RSR é calculado automaticamente dentro de D1 (ver D1.c). O que está aqui são os reflexos das verbas salariais sobre outras verbas (13º, férias, FGTS).

Após definir as verbas, perguntar via `ask_user_input_v0` (multi_select):

> "Sobre quais reflexos devo aplicar nas verbas de natureza salarial (HE, sobreaviso, intervalo pré-reforma, periculosidade, equiparação, etc.)?
> - DSR/RSR (13º salário, férias — reflexo de 2ª ordem sobre HE+RSR)
> - 13º salário
> - Férias + 1/3
> - FGTS (8%) sobre remuneração total + multa de 40% se houver rescisão
> - Aviso prévio
>
> ⚠️ FGTS: a base de cálculo é a REMUNERAÇÃO TOTAL MENSAL (salário + HE + RSR + equiparação + outras verbas salariais), não apenas o salário. Ver formulas.md §FGTS.
>
> Reflexos só fazem sentido para verbas de natureza salarial — não cabem para indenizações puras (danos morais, danos materiais, intervalo pós-reforma, em regra)."

## Bloco F — Correção monetária (OBRIGATÓRIA)

> ⚠️ IPCA-E é OBRIGATÓRIO — não é opcional. A correção monetária deve ser aplicada em TODOS os cálculos, desde a data de vencimento de cada verba até a data do cálculo.

Confirmar apenas o período de aplicação:

> "Confirma a aplicação de IPCA-E (Súmula 381 TST / Tema 1.191 STF) sobre todas as verbas, desde a data de vencimento de cada uma até hoje (**{data_atual}**)?"
> Opções:
> - Sim, aplicar até hoje (padrão — recomendado)
> - Aplicar até uma data específica (informar)
> - Apenas valor histórico (SEM correção — somente se o advogado solicitar expressamente; alertar que isso subestima o pedido)

**Estimativa de impacto IPCA-E:**
- Verbas de 2022: acréscimo ~25-30% sobre valor nominal
- Verbas de 2023: acréscimo ~15-20%
- Verbas de 2024: acréscimo ~8-12%
- Verbas de 2025: acréscimo ~3-7%
Usar tabela IPCA-E do IBGE ou calcular via script para precisão.

## Bloco G — Confirmação DUPLA

### G1 — Confirmação de premissas (antes de calcular)
Exibir resumo em texto plano:
- Identificação e contrato
- Jornadas (contratual + efetiva)
- Salários
- CCT aplicável
- **Adicional de HE escolhido (50% ou 75%)**
- **Quantidade de HE/mês calculada (detalhar: X h/dia × Y dias)**
- **Paradigma de equiparação (se aplicável): nome, cargo, salário**
- Verbas que serão calculadas (lista)
- Regras intertemporais escolhidas (se aplicável)
- Reflexos a aplicar
- **Confirmação que IPCA-E será aplicado**

Perguntar: **"Confirma essas premissas? Posso fazer os cálculos?"**

### G2 — Confirmação dos cálculos (antes de gerar arquivos)
Após calcular, exibir lista de verbas com seus subtotais e o total geral. Perguntar:

**"Os valores fazem sentido com a expectativa do caso? Posso gerar o PDF + Excel?"**

Só seguir com geração após confirmação explícita em **cada uma** das duas etapas.
