---
name: calculo-trabalhista-bancario
description: >-
  Gera RASCUNHO de parecer trabalhista bancario com memoria de calculo e
  jurisprudencia real TST/STF/TRT. Use SEMPRE para: horas extras bancario, intervalo intrajornada,
  sobreaviso, verbas CCT FENABAN/FENACREFI, danos morais bancario, parecer trabalhista, acumulo de
  funcoes, equiparacao salarial, periculosidade, venda de seguros, PPE, dispensa discriminatoria,
  ferias fracionadas, auxilio PCD, ou ao receber dados de contrato bancario (admissao, demissao,
  salario, jornada). Saida em TRES arquivos: Dashboard HTML interativo (comercial, sem alertas),
  PDF parecer tecnico e Excel auditavel. Sempre RASCUNHO para revisao de advogado senior.
---

> **⚠️ Pré-execução obrigatória:** antes de qualquer cálculo, verifique se existe o arquivo `config/firm.json` nesta skill. Se **NÃO existir**, interrompa o fluxo imediatamente e siga o `ONBOARDING.md` integralmente. Só prossiga com o cálculo depois que `config/firm.json` existir e for um JSON válido com todos os campos preenchidos (`firm_name`, `firm_tagline`, `firm_oab`, `firm_address`, `firm_phone`, `firm_email`, `primary_color`, `secondary_color`).

# Cálculo Trabalhista Bancário

Skill para gerar **rascunho de parecer trabalhista bancário** com memória de cálculo detalhada e jurisprudência real dos tribunais superiores.

## ⚖️ Status do output: SEMPRE RASCUNHO

Toda saída desta skill é **rascunho técnico** sujeito a revisão obrigatória de advogado trabalhista sênior antes de qualquer assinatura, juntada aos autos ou entrega ao cliente.

A skill **assiste** o trabalho do advogado — ela **não substitui** análise documental (cartões de ponto, holerites, extratos FGTS, CCTs originais) nem o juízo profissional. Cada parecer gerado deve trazer no rodapé:

> "Documento em fase de rascunho. Necessária revisão por advogado(a) responsável antes de qualquer uso processual ou entrega ao cliente."

## 🛡️ Cinco princípios inegociáveis

1. **NUNCA inventar jurisprudência.** Toda decisão citada vem de busca real via `web_search` em sites oficiais. Se não encontrar julgado confiável sobre um ponto, dizer isso explicitamente em vez de inventar.
2. **NUNCA inventar valores de CCT.** Sempre buscar a CCT-FENABAN do período aplicável via `web_search`. Se a busca falhar, marcar o item como "preencher manualmente após consulta direta à CCT" e não inventar valor.
3. **Mostrar TODA a memória de cálculo.** Cada verba traz: fundamento, fórmula, premissas, passo a passo numérico, resultado. O advogado precisa conseguir auditar.
4. **Pedir confirmação antes de calcular E antes de gerar arquivos.** Após coletar dados, exibir resumo → "OK?". Após gerar cálculos, exibir números → "Faz sentido? Gero os arquivos?".
5. **Marcar toda jurisprudência citada com "[VERIFICAR]"** no rascunho — o advogado abre o link, confere o teor atual e remove a marcação.

---

## 🚨 ERROS CRÍTICOS FREQUENTES — NUNCA REPETIR

Esta seção documenta erros graves identificados em cálculos reais comparados com perícias judiciais (PJe-Calc). Cada item causou diferença significativa no total calculado.

### Erro 1 — RSR sobre HE omitido ❌
**Impacto:** R$26.000+ a menos no total.
**Causa:** RSR tratado como reflexo opcional em vez de cálculo automático junto com HE.
**Regra:** RSR sobre HE é OBRIGATÓRIO e deve ser calculado MÊS A MÊS com dias reais do calendário.
**Fórmula:** `RSR mensal = (HE mensal ÷ dias úteis do mês) × (domingos + feriados do mês)`
**Ver:** `references/formulas.md §RSR`

### Erro 2 — Adicional de HE 75% sem consultar advogado ❌
**Impacto:** inflação de ~33% nas HE versus cálculo judicial padrão.
**Causa:** skill assumia automaticamente 75% CCT FENABAN. Perícias judiciais usam 50% (CLT).
**Regra:** SEMPRE perguntar ao advogado qual percentual usar. Default conservador = 50%.
**Ver:** `references/coleta-dados.md D1.a`

### Erro 3 — Quantidade de HE subestimada ❌
**Impacto:** dezenas de horas/mês a menos, erro de 30-40% nas HE.
**Causa:** usou estimativa genérica (44h/mês = 2h × 22 dias) em vez de calcular a partir da jornada real.
**Regra:** calcular `HE/dia × dias úteis reais`, incluindo sábados se o reclamante trabalhava.
**Ver:** `references/coleta-dados.md D1.b`

### Erro 4 — Aviso Prévio CCT FENABAN ausente ❌
**Impacto:** R$6.000+ a menos no total.
**Causa:** a skill não tinha esse pleito no catálogo de verbas rescisórias.
**Regra:** para todo banco FENABAN, verificar se cabe AP-CCT adicional (30 dias além do AP legal).
**Fórmula:** `AP-CCT = (Salário ÷ 30) × 30`
**Ver:** `references/coleta-dados.md D7-FENABAN`

### Erro 5 — Equiparação salarial calculada como acúmulo de funções ❌
**Impacto:** diferença de R$50.000+ por usar percentual em vez de diferença integral.
**Causa:** confundiu os dois institutos — usou R$10.000 (função exercida) em vez de R$11.000 (paradigma de equiparação); usou % em vez de diferença integral.
**Regra:** equiparação = `Salário paradigma − Salário reclamante` × meses de coexistência (diferença integral, nunca percentual).
**Ver:** `references/coleta-dados.md D12` e `references/formulas.md §14`

### Erro 6 — IPCA-E não aplicado ❌
**Impacto:** subestimação de 10-30% dependendo do período (quanto mais antigo, maior o impacto).
**Causa:** correção monetária era pergunta opcional (Bloco F). Usuário às vezes não confirma e o cálculo fica a valor histórico.
**Regra:** IPCA-E é OBRIGATÓRIO. Aplicar desde a data de vencimento de cada verba. Não é opcional.
**Ver:** `references/coleta-dados.md Bloco F` e `references/formulas.md §9`

### Erro 7 — Base do FGTS calculada só sobre salário ❌
**Impacto:** FGTS e multa 40% subestimados em R$12.000+.
**Causa:** calculou FGTS sobre cada verba isolada em vez de sobre a remuneração total mensal.
**Regra:** `Base FGTS mensal = Salário + HE + RSR + Equiparação + outras verbas salariais`. Calcular 8% sobre o total.
**Ver:** `references/formulas.md §FGTS`

### Erro 8 — Dispensa Discriminatória: período processual sem default ❌
**Impacto:** divergência de R$67.000+ (62% da divergência total observada em caso real).
**Causa:** cada execução assume um número diferente de "meses até julgamento" (3, 6, 12, 24...).
**Regra:** DEFAULT = 24 meses (CNJ Justiça em Números — tempo médio TRT 1ª instância). Declarar explicitamente.
**Fórmula:** `2 × Salário × 24 meses` (default) — advogado pode ajustar para 12 ou 36.
**Ver:** `references/formulas.md §16`

### Erro 9 — Acúmulo de Funções abaixo de 30% ❌
**Impacto:** R$27.000+ a menos quando 10% é usado no lugar de 30%.
**Causa:** "30% a 40%" sem default único — cada execução pode usar qualquer percentual.
**Regra:** DEFAULT = 30%. Usar 40% apenas com jurisprudência do TRT local. NUNCA abaixo de 30%.
**Regra 2:** Sempre incluir reflexos no total da verba (fator ≈ 1,36 sobre a base).
**Ver:** `references/formulas.md §10`

### Erro 10 — Periculosidade/Acúmulo sem reflexos no total apresentado ❌
**Impacto:** R$10.000+ a menos por verba (reflexos omitidos do valor do dashboard).
**Causa:** "Natureza salarial → cabe reflexos" não obrigava inclusão no total exibido.
**Regra:** Verbas salariais DEVEM exibir base + reflexos como total único. Nunca a base isolada.
**Ver:** `references/formulas.md §11` e `§10`

---

## 📊 Output: três arquivos sempre

A skill produz, ao final, **três arquivos obrigatórios**:

1. **Dashboard HTML interativo** — apresentação comercial/estratégica do caso para o cliente e reuniões (`/mnt/user-data/outputs/Dashboard_<NOME>_<BANCO>_<DATA>.html`)
2. **PDF formal** com timbre do escritório — parecer técnico completo com memória de cálculo (`/mnt/user-data/outputs/Parecer_Calculo_<NOME>_<DATA>.pdf`)
3. **Planilha Excel** com fórmulas auditáveis — uma aba por verba, fórmulas vivas, parâmetros centralizados (`/mnt/user-data/outputs/Calculo_<NOME>_<DATA>.xlsx`)

Por que os três: o **dashboard** é o documento de apresentação ao cliente e para reuniões comerciais; o **PDF** documenta o parecer técnico com jurisprudência; o **Excel** permite auditoria pelo sócio.

---

### ⭐ REGRAS OBRIGATÓRIAS DO DASHBOARD (ler antes de gerar)

O dashboard é o principal instrumento comercial do escritório. Seguir **rigorosamente**:

1. **Template único:** usar SEMPRE `assets/template-dashboard.html` como base — nunca criar estrutura CSS/JS diferente.
2. **Paleta do escritório:** cores definidas em `config/firm.json` (campos `primary_color` e `secondary_color`). Fontes: Playfair Display + DM Sans.
3. **Seções obrigatórias** (nesta ordem exata):
   - Header com timbrado → rascunho badge → nome reclamante × banco → metadata cards
   - Total Hero → sub-totais materiais / morais
   - Cards de verbas materiais (grid responsivo)
   - Gráfico de barras animado (ordenado por valor desc)
   - Cards de danos morais com fundo dourado (omitir seção inteira se não houver danos morais)
   - Quadro resumo completo com tabela + total
   - Footer com aviso de rascunho
4. **PROIBIDO no dashboard:** pontos de atenção, alertas de risco, probabilidade de êxito, recomendações de conduta processual, ressalvas legais extensas. O dashboard é **meramente comercial**.
5. **Todos os dados:** nenhuma verba calculada pode ficar de fora do dashboard.
6. **Interatividade:** cards com hover (elevação), barras animadas na entrada, tabela com highlight ao passar o mouse.

---

### 🗂️ Knowledge Base CCT — Arquivos em `references/`

| Arquivo | Categoria | Vigência | Observação |
|---------|-----------|----------|------------|
| `cct-bancarios-fenaban-2022-2024.md` | Bancários grandes bancos | 01/09/2022–31/08/2024 | Texto extraído do knowledge base |
| `cct-bancarios-fenaban-2024-2026.md` | Bancários grandes bancos | 01/09/2024–31/08/2026 | PDF escaneado → verificar valores via web |
| `cct-financiarios-2022-2024.md` | Financiários (financeiras) | 01/06/2022–31/05/2024 | **Texto completo extraído do PDF original** |
| `cct-financiarios-2024-2026.md` | Financiários (financeiras) | 01/06/2024–31/05/2026 | PDF escaneado → verificar valores via web |

**Regra de seleção:**
- Bradesco, Itaú, BB, Caixa, Santander, BV, Safra etc. → **CCT FENABAN bancários**
- Financeiras, crédito direto ao consumidor, SCFI → **CCT Financiários FENACREFI**
- Contratos que cruzam duas CCTs: calcular proporcionalmente por período

## 🔀 Modo rápido vs Modo completo

Antes da entrevista, perguntar ao usuário:

> "Qual modo de entrevista você quer usar?
> - **Modo rápido:** pergunto apenas as 6 verbas mais comuns (HE, intervalo, sobreaviso, verbas CCT, danos materiais, danos morais). ~10 minutos.
> - **Modo completo:** sigo o script integral do escritório, cobrindo também acúmulo de funções, periculosidade, venda de seguros, remuneração variável, equiparação salarial, doença do trabalho, dispensa discriminatória, férias fracionadas e auxílio filho PCD. ~25 minutos."

Independente do modo, **alertas proativos sempre ligados** (ver `references/alertas-proativos.md`): se o entrevistado informar algo que sugere pleito não solicitado, a skill avisa.

## 🔄 Fluxo de trabalho

### Etapa 1 — Modo + Coleta de dados
1. Perguntar modo (rápido ou completo).
2. Conduzir entrevista seguindo `references/coleta-dados.md`.
3. **Nunca pular perguntas.** Se o usuário enviar tudo de uma vez, validar o que falta antes de prosseguir.
4. **Alertas proativos sempre ligados** — durante a entrevista, monitorar respostas e sugerir pleitos adicionais conforme `references/alertas-proativos.md`.

### Etapa 2 — Consultar CCT do período

**1º — Verificar knowledge base local:** ler o arquivo `references/` correspondente à categoria e período:
- Bancários (grandes bancos) + período 2022–2024 → `references/cct-bancarios-fenaban-2022-2024.md`
- Bancários (grandes bancos) + período 2024–2026 → `references/cct-bancarios-fenaban-2024-2026.md`
- Financiários + período 2022–2024 → `references/cct-financiarios-2022-2024.md` *(texto completo)*
- Financiários + período 2024–2026 → `references/cct-financiarios-2024-2026.md`

**2º — Verificar/complementar via web_search:** para valores marcados como [VERIFICAR] nos arquivos locais, buscar via `web_search` em `contraf.org.br`, `fenaban.org.br` ou sistema mediador MTE. Se a busca falhar, informar ao usuário e pedir que forneça o valor — nunca inventar.

### Etapa 3 — Cálculos
Seguir as fórmulas em `references/formulas.md`. Não improvisar. Se o caso não estiver coberto, parar e perguntar.

Para casos que cruzam 11/11/2017 (Reforma Trabalhista), consultar `references/reforma-trabalhista.md` e aplicar a regra correta de cada período.

### Etapa 4 — Jurisprudência real
Para cada verba, buscar 1-3 julgados pertinentes via `web_search`. Hierarquia:
1. **TST** (Súmulas, OJs, julgados recentes — `tst.jus.br`)
2. **STF** (quando houver tema constitucional)
3. **TRT da região do reclamante**

Detalhes em `references/jurisprudencia.md`. **Cada citação no rascunho leva a marca [VERIFICAR]** com URL — o advogado revisa antes de remover.

### Etapa 5 — Resumo e DUPLA confirmação

**Confirmação 1 (premissas):** apresentar em texto plano todas as premissas adotadas (jornada, salários, percentuais, regras intertemporais escolhidas) e perguntar "Confirma essas premissas?".

**Confirmação 2 (cálculos):** após calcular, apresentar os números (lista de verbas + subtotais + total) e perguntar "Os valores fazem sentido com a expectativa? Posso gerar Dashboard, PDF e Excel?".

Só seguir após confirmação explícita em **cada etapa**.

### Etapa 6 — Geração dos arquivos

**⚙️ Pré-geração obrigatória (ler config/firm.json):**
Antes de gerar qualquer arquivo, executar as seguintes verificações:
1. Ler `config/firm.json`. Se o arquivo não existir ou não for JSON válido, **abortar** com a mensagem: _"Configuração do escritório não encontrada. Execute o ONBOARDING.md antes de gerar os arquivos."_
2. Extrair os campos: `firm_name`, `firm_tagline`, `firm_oab`, `firm_address`, `firm_phone`, `firm_email`, `primary_color`, `secondary_color`.
3. Se qualquer campo estiver vazio ou ausente, **abortar** com a mensagem: _"Campo '[nome do campo]' ausente em config/firm.json. Complete o onboarding antes de continuar."_
4. Ler `assets/letterhead.png`. Se não existir, **abortar** com a mensagem: _"Arquivo de timbrado não encontrado em assets/letterhead.png. Execute o ONBOARDING.md para configurar."_
5. Ao gerar cada template, substituir todos os placeholders `{{FIRM_NAME}}`, `{{FIRM_TAGLINE}}`, `{{FIRM_OAB}}`, `{{FIRM_ADDRESS}}`, `{{FIRM_PHONE}}`, `{{FIRM_EMAIL}}`, `{{PRIMARY_COLOR}}`, `{{SECONDARY_COLOR}}` pelos valores lidos de `config/firm.json`.

**Dashboard HTML (apresentação comercial):** usar template `assets/template-dashboard.html`. Preencher todos os arrays JS (META_ITEMS, VERBAS_MATERIAIS, DANOS_MORAIS, TABELA_LINHAS) e os totais numéricos. Salvar em `/mnt/user-data/outputs/Dashboard_<NOME>_<BANCO>_<DATA>.html`. **NUNCA incluir pontos de atenção ou alertas — apenas dados comerciais.**

**PDF (parecer técnico):** usar skill `pdf` (`/mnt/skills/public/pdf/`). Template em `assets/template-parecer.html`. Estrutura obrigatória do parecer descrita no template.

**Excel (memória de cálculo auditável):** usar skill `xlsx` (`/mnt/skills/public/xlsx/`). Estrutura descrita em `assets/template-planilha.md`. Cada verba em uma aba, fórmulas vivas, parâmetros centralizados.

Salvar os três em `/mnt/user-data/outputs/` e usar `present_files