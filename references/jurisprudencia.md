# Busca de Jurisprudência Real (v2)

**REGRA INEGOCIÁVEL:** nunca inventar jurisprudência. Toda citação no parecer vem de busca real via `web_search` ou `web_fetch`.

**REGRA NOVA (Conselho):** toda citação no rascunho leva a marca **[VERIFICAR]** com a URL — o advogado revisa antes de remover a marcação e assinar.

## Princípio

Para cada verba calculada, fazer 1-2 buscas direcionadas. O objetivo é citar **decisão recente, oficial e verificável**, com link.

## Hierarquia da busca

1. **TST** (sempre) — Súmulas, OJs e julgados recentes
2. **STF** — quando houver tema constitucional
3. **TRT da região do reclamante** — para reforço regional

## Sites oficiais

- TST: `https://www.tst.jus.br` (jurisprudência: `https://jurisprudencia-backend.tst.jus.br`)
- STF: `https://portal.stf.jus.br/jurisprudencia/`
- TRTs: cada um tem o seu — pedir UF e buscar `tribunal regional do trabalho [UF]`

## Estratégia de busca por verba

### Horas extras bancárias
- `Súmula 124 TST divisor 180 bancário`
- `Súmula 199 TST pré-contratação horas extras`
- `Súmula 264 TST composição remuneração`
- `Súmula 287 TST cargo de confiança bancário`
- `TST horas extras bancário 7ª 8ª hora [ano]`

### Intervalo intrajornada
- `Súmula 437 TST intervalo intrajornada` (regra antiga)
- `art 71 §4º CLT reforma trabalhista intervalo intrajornada` (regra nova)
- `TST intervalo intrajornada direito intertemporal Lei 13.467`

### Sobreaviso
- `Súmula 428 TST sobreaviso atualizada`
- `TST sobreaviso bancário plantão telemático`
- `CLT art 244 §2º sobreaviso analogia`

### Verbas CCT-FENABAN
- `CCT FENABAN [ano] auxílio refeição alimentação`
- `Súmula 241 TST natureza auxílio alimentação`
- `contraf bancários CCT [ano]` (Confederação Nacional dos Trabalhadores)

### Danos morais
- `STF ADI 6050 6069 6082 tarifação danos morais`
- `CLT art 223-G constitucionalidade STF`
- `TST danos morais bancário [tema do caso]`

### Correção monetária e juros
- `STF ADC 58 59 correção débitos trabalhistas`
- `Tema 1191 STF correção monetária`
- `Lei 14905 2024 SELIC juros trabalhista`

### Verbas rescisórias
- `Lei 12506 aviso prévio proporcional`
- `Súmula 348 TST FGTS prescrição`
- `Súmula 461 TST ônus prova FGTS`

---

### Acúmulo de funções (NOVO)
- `acúmulo de funções TST bancário caixa tesouraria`
- `TST acúmulo função 30% adicional`
- `TRT [UF] acúmulo de funções percentual`

### Periculosidade (NOVO)
- `Súmula 364 TST periculosidade habitualidade`
- `NR 16 periculosidade gerador inflamáveis bancário`
- `Súmula 191 TST base de cálculo periculosidade`
- `TST adicional periculosidade subsolo gerador agência bancária`
- `Lei 12740 2012 segurança patrimonial periculosidade`

### Adicional por venda de seguros (NOVO)
- `Súmula 93 TST venda seguros bancário`
- `TST adicional venda seguros bancário corretora`
- `bancário Porto Allianz Tokio venda seguros TST`

### Remuneração variável / PPE (NOVO)
- `TST programa próprio específico bancário diferenças`
- `CLT 457 §1º remuneração variável bancário`
- `TST regulamento empresa diferenças remuneração variável`

### Equiparação salarial (NOVO)
- `Súmula 6 TST equiparação salarial`
- `art 461 CLT equiparação salarial reforma`
- `TST equiparação salarial bancário paradigma`

### Doença do trabalho (NOVO)
- `Súmula 378 TST estabilidade acidentária`
- `Súmula 32 TST doença INSS`
- `TST LER DORT bancário doença ocupacional`
- `TST transtorno psiquiátrico nexo bancário metas`
- `art 118 Lei 8213 estabilidade acidente trabalho`

### Dispensa discriminatória (NOVO)
- `Súmula 443 TST dispensa discriminatória doença grave`
- `Lei 9029 1995 discriminação dispensa`
- `TST dispensa discriminatória depressão câncer reintegração`

### Férias fracionadas (NOVO)
- `art 134 CLT férias fracionamento reforma`
- `art 137 CLT férias dobro pagamento`
- `TST férias fracionadas irregularmente bancário pagamento dobro`

### Auxílio filho PCD / creche (NOVO)
- `CCT FENABAN auxílio creche filho PCD`
- `Lei 13146 estatuto pessoa com deficiência auxílio`
- `TST auxílio creche bancário cláusula CCT`

---

## Como citar no rascunho (com marca [VERIFICAR])

Para cada citação, capturar e exibir no parecer:

1. **Tribunal e órgão julgador** (ex.: "TST, 6ª Turma" / "STF, Plenário")
2. **Número do processo / Súmula / OJ / Tema**
3. **Relator(a)** quando houver
4. **Data do julgamento ou da edição**
5. **URL** da fonte
6. **Marca `[VERIFICAR]`** — sempre, no rascunho

Exemplo de citação no rascunho:

> Conforme **Súmula 124 do TST [VERIFICAR]**, "para os empregados a que alude o art. 224 da CLT, salvo aqueles que se inserem na exceção do § 2º, o divisor para o cálculo do salário-hora é 180". Disponível em: [URL real obtida via web_search]. Consultado em DD/MM/AAAA.

A marca `[VERIFICAR]` é o sinal para o advogado revisor: abrir o link, conferir o teor atual e remover a marcação após a revisão.

---

## Quando não encontrar julgado

Se uma busca não retornar resultado confiável (tema muito específico, sem julgado direto):

- **Dizer explicitamente** no parecer: "Não foi localizada jurisprudência específica sobre [ponto X] em busca preliminar; recomenda-se aprofundar pesquisa antes do ajuizamento."
- **Nunca** preencher o vazio com citação inventada.
- **Nunca** parafrasear "decisões em geral" sem referência concreta.

## Verificação de Súmulas e OJs

Súmulas e OJs do TST mudam (canceladas, revisadas, novas redações). Antes de citar uma Súmula "de cabeça", buscar o **texto vigente** via `web_search` no site do TST.

## Citação proibida (copyright)

Quando citar trecho de Súmula, decisão ou doutrina:
- **Manter a citação literal sob 15 palavras**
- **Apenas UMA citação literal por fonte**
- O resto, parafrasear com indicação clara da fonte

## Regras especiais para casos polêmicos

Alguns temas têm jurisprudência **dividida** ou em mudança recente. Sinalizar isso no parecer com **dupla marcação**: `[VERIFICAR — TEMA EM MUDANÇA]`.

Temas atuais nessa categoria:
- Reflexo do DSR sobre HE em outras parcelas (OJ 394 SDI-1 — guinada jurisprudencial)
- Tarifação de danos morais (STF firmando tese final)
- Terceirização (STF Tema 725, RE 958.252)
- Direito intertemporal da Reforma Trabalhista
- Banco de horas pós-reforma
- Correção monetária pós Lei 14.905/2024

Para esses casos, citar as duas correntes e indicar a mais favorável ao reclamante (papel do escritório).
