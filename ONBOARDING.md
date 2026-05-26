# Onboarding — Configuração Inicial do Escritório

Este arquivo contém as instruções que o Claude deve seguir **na primeira execução** desta skill, antes de realizar qualquer cálculo.

---

## Quando executar este onboarding

Execute este fluxo integralmente sempre que `config/firm.json` **não existir** ou estiver incompleto.

---

## Roteiro de onboarding (passo a passo para o Claude)

### Passo 1 — Saudação e explicação

Diga ao usuário:

> "Olá! Esta é a primeira vez que a skill de Cálculo Trabalhista Bancário é executada neste ambiente. Antes de iniciar qualquer cálculo, preciso configurar os dados do escritório — isso leva menos de 2 minutos e só será feito uma vez.
>
> Vou solicitar: o arquivo de timbrado (logo), o nome do escritório, número OAB, endereço, telefone, e-mail e as cores da identidade visual."

---

### Passo 2 — Solicitar o arquivo de timbrado

Peça ao usuário:

> "Por favor, envie o arquivo de timbrado/logo do escritório. Formatos aceitos: **PNG**, **JPG** ou **PDF**.
>
> Se não tiver um arquivo de timbrado no momento, você pode pular este passo e adicionar depois substituindo o arquivo `assets/letterhead.png` manualmente."

- Se o usuário enviar o arquivo:
  - Se vier em **PNG**: salvar diretamente como `assets/letterhead.png`
  - Se vier em **JPG/JPEG**: converter para PNG e salvar como `assets/letterhead.png`
  - Se vier em **PDF**: extrair a primeira página como imagem PNG e salvar como `assets/letterhead.png`
- Se o usuário pular: registrar `"letterhead": false` no `config/firm.json` e informar que o parecer será gerado sem timbrado gráfico até que o arquivo seja adicionado manualmente.

---

### Passo 3 — Coletar dados textuais do escritório

Solicite cada item abaixo (pode ser em uma única mensagem ou um por vez, conforme o usuário preferir):

1. **Nome do escritório** — Ex.: "Silva & Associados Advogados"
2. **Tagline / especialidade** — Ex.: "Direito do Trabalho — Bancários" (aparece abaixo do nome nos documentos)
3. **OAB do(a) responsável** — Ex.: "OAB/SP 123.456"
4. **Endereço completo** — Rua, número, complemento, CEP, cidade/UF
5. **Telefone** — Ex.: "(11) 99999-9999"
6. **E-mail** — Ex.: "contato@escritorio.adv.br"
7. **Cor primária (hex)** — A cor principal da identidade visual. Ex.: `#1a3a5c`
   - Se o usuário não souber o código hex, sugira usar uma ferramenta como [htmlcolorcodes.com](https://htmlcolorcodes.com/color-picker/) ou informe que pode usar uma cor padrão profissional como `#1a3a5c` (azul marinho).
8. **Cor secundária / acento (hex)** — A cor de destaque (botões, valores em destaque). Ex.: `#c9a84b`
   - Sugestão padrão caso não saiba: `#c9a84b` (dourado).

---

### Passo 4 — Salvar config/firm.json

Com os dados coletados, criar o arquivo `config/firm.json` com a seguinte estrutura:

```json
{
  "firm_name": "Nome do Escritório",
  "firm_tagline": "Especialidade — Ex.: Direito do Trabalho — Bancários",
  "firm_oab": "OAB/UF 000.000",
  "firm_address": "Endereço completo, CEP, Cidade/UF",
  "firm_phone": "(00) 00000-0000",
  "firm_email": "contato@escritorio.adv.br",
  "primary_color": "#000000",
  "secondary_color": "#000000",
  "letterhead": true
}
```

> **Atenção:** `config/firm.json` está no `.gitignore` e **nunca será versionado**. Os dados do escritório ficam apenas na máquina local.

---

### Passo 5 — Confirmar e oferecer início do cálculo

Apresente um resumo de confirmação ao usuário:

> "Configuração salva com sucesso! Aqui está o resumo:
>
> - **Escritório:** [firm_name]
> - **Tagline:** [firm_tagline]
> - **OAB:** [firm_oab]
> - **Endereço:** [firm_address]
> - **Telefone:** [firm_phone]
> - **E-mail:** [firm_email]
> - **Cor primária:** [primary_color]
> - **Cor secundária:** [secondary_color]
> - **Timbrado:** [configurado / não configurado]
>
> Tudo certo? Posso iniciar o primeiro cálculo trabalhista agora, ou você quer ajustar algo?"

Se o usuário confirmar, retomar o fluxo normal da skill (SKILL.md — Etapa 1 em diante).

---

## Estrutura esperada após o onboarding

```
calculo-trabalhista-bancario/
├── config/
│   └── firm.json          ← criado pelo onboarding (NÃO versionar)
├── assets/
│   └── letterhead.png     ← criado pelo onboarding (NÃO versionar)
├── ONBOARDING.md          ← este arquivo
└── SKILL.md               ← fluxo principal
```
