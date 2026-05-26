# calculo-trabalhista-bancario

Skill para o Claude Code que gera **rascunho de parecer trabalhista bancário** com memória de cálculo detalhada e jurisprudência real (TST/STF/TRT).

> **Aviso:** toda saída desta skill é RASCUNHO técnico. Exige revisão obrigatória de advogado trabalhista sênior antes de qualquer assinatura, juntada ou entrega ao cliente.

---

## O que a skill produz

Para cada caso informado, gera três arquivos:

| Arquivo | Finalidade |
|---|---|
| `Dashboard_*.html` | Apresentação comercial interativa para reuniões com o cliente |
| `Parecer_*.pdf` | Parecer técnico-jurídico com memória de cálculo completa |
| `Calculo_*.xlsx` | Planilha Excel auditável com fórmulas vivas por verba |

---

## Requisitos

- **Claude Code** (CLI ou extensão VS Code / JetBrains)
- Acesso às skills públicas `pdf` e `xlsx` no ambiente Claude

---

## Instalação

1. Clone ou baixe este repositório:
   ```bash
   git clone <url-do-repositorio> calculo-trabalhista-bancario
   ```

2. Mova a pasta para o diretório de skills do Claude:
   - **macOS/Linux:** `~/.claude/skills/`
   - **Windows:** `C:\Users\<seu-usuario>\.claude\skills\`

   Resultado esperado:
   ```
   ~/.claude/skills/calculo-trabalhista-bancario/
   ├── SKILL.md
   ├── ONBOARDING.md
   ├── config/
   ├── assets/
   └── references/
   ```

3. Reinicie o Claude Code para que a skill seja reconhecida.

---

## Primeira execução — onboarding automático

Na **primeira vez** que você invocar a skill, o Claude detectará que `config/firm.json` ainda não existe e executará o fluxo de onboarding automaticamente:

1. Solicitará o arquivo de timbrado/logo do escritório (PNG, JPG ou PDF).
2. Coletará: nome do escritório, OAB, endereço, telefone, e-mail, cor primária e secundária.
3. Salvará tudo localmente em `config/firm.json` e `assets/letterhead.png`.

Esses arquivos ficam **apenas na sua máquina** — eles estão no `.gitignore` e não são versionados.

---

## Como usar

Após o onboarding, basta invocar a skill e fornecer os dados do caso:

```
calculo-trabalhista-bancario: João Silva, Itaú Unibanco, admissão 01/03/2018,
demissão 30/06/2024, cargo escriturário, salário R$ 5.000,00, jornada 8h...
```

A skill conduzirá uma entrevista estruturada, calculará as verbas devidas com base na CCT-FENABAN/FENACREFI aplicável e gerará os três arquivos de output.

---

## Estrutura do repositório

```
calculo-trabalhista-bancario/
├── SKILL.md                          # Instruções e fluxo principal da skill
├── ONBOARDING.md                     # Roteiro de configuração inicial
├── README.md                         # Este arquivo
├── LICENSE                           # MIT
├── .gitignore                        # Exclui dados do escritório do versionamento
├── config/                           # Configuração local (não versionada)
│   └── firm.json                     # Criado pelo onboarding — NÃO commitar
├── assets/                           # Templates e timbrado
│   ├── letterhead.png                # Criado pelo onboarding — NÃO commitar
│   ├── template-dashboard.html       # Template do dashboard interativo
│   ├── template-parecer.html         # Template do parecer técnico (→ PDF)
│   └── template-planilha.md          # Especificação da planilha Excel
└── references/                       # Base de conhecimento jurídico
    ├── cct-bancarios-fenaban-2022-2024.md
    ├── cct-bancarios-fenaban-2024-2026.md
    ├── cct-financiarios-2022-2024.md
    ├── cct-financiarios-2024-2026.md
    ├── coleta-dados.md
    ├── formulas.md
    ├── jurisprudencia.md
    ├── alertas-proativos.md
    └── reforma-trabalhista.md
```

---

## Licença

MIT — veja [LICENSE](LICENSE).
