# 📻 GNHF — Good Night, Have Fun

**A rádio que trabalha por ti enquanto dormes, almoças, ou vives a vida.**

O GNHF é um orquestrador de agentes de código. Dás-lhe um objetivo e uma condição de paragem.
Ele lança o Claude Code (ou outro agente), o agente trabalha, faz commits, e quando termina... o GNHF lança-o **outra vez**.
Este ciclo repete-se até o objetivo estar cumprido ou o número máximo de iterações ser atingido.

```
TU  →  📼 "Corrige os bugs e para quando os testes passarem"
           ↓
       📻 GNHF lança o agente
           ↓
       🤖 Agente trabalha (edita código, corre testes, faz commits)
           ↓
       📻 GNHF verifica: "Os testes já passam?"
           ↓
       ❌ Não → Lança o agente OUTRA VEZ
       ✅ Sim → 🎉 PARA! Missão cumprida!
```

---

## 🧠 Como funciona por dentro

O GNHF é um programa Node.js que faz um **loop com verificação**:

```
Loop:
  1. Lança o agente de coding com o teu prompt
  2. O agente faz o seu trabalho (edita ficheiros, corre testes, faz commits)
  3. O agente termina a iteração
  4. GNHF verifica a "stop condition" (condição de paragem)
  5. Se NÃO está cumprida → volta ao passo 1
  6. Se ESTÁ cumprida → acaba!
```

**O GNHF nunca trabalha diretamente na tua branch.**
Cria sempre uma branch nova (`gnhf/...`) e faz commits lá.
A tua branch original fica intocada.

---

## 📂 Pré-requisitos

Antes de lançar o GNHF, a tua pasta precisa de estar em ordem:

```bash
# 1. Confirmar que é um repositório Git
git status

# 2. Confirmar que está tudo limpo (sem alterações por commitar)
git status --short

# 3. Confirmar que estás na branch principal
git branch --show-current
```

Se o `git status` mostrar ficheiros modificados por commitar, faz commit ou stash primeiro.

---

## 🚀 Comando Base

```bash
gnhf \
  --agent claude \
  --max-iterations <N> \
  --stop-when "<condição>" \
  --prevent-sleep on \
  "<o teu objetivo>"
```

### Exemplo mínimo (para testar):

```bash
gnhf \
  --agent claude \
  --max-iterations 1 \
  --stop-when "o ficheiro README tem uma secção de instalação" \
  "Adiciona uma secção de instalação ao README. Para quando terminares."
```

---

## 🎛️ Todas as Flags

| Flag | O que faz | Exemplo |
|------|-----------|---------|
| `--agent <agente>` | Qual agente usar | `--agent claude` |
| `--max-iterations <N>` | Número máximo de voltas | `--max-iterations 5` |
| `--max-tokens <N>` | Tokens máximos gastos | `--max-tokens 500000` |
| `--stop-when "<condição>"` | Condição para parar (**a mais importante**) | `--stop-when "todos os testes passam"` |
| `--prevent-sleep <on/off>` | Impede o PC de adormecer | `--prevent-sleep on` |
| `--worktree` | Trabalha numa cópia isolada da pasta | `--worktree` |
| `--current-branch` | Trabalha na branch atual (⚠️ cuidado) | `--current-branch` |
| `--push` | Push automático após cada iteração | `--push` |
| `--meteor-frequency <0-5>` | Intensidade das intervenções (default: 3) | `--meteor-frequency 3` |

---

## 🍝 Durante o Almoço (30-60 min)

Tarefa focada e bem definida:

```bash
gnhf \
  --agent claude \
  --max-iterations 5 \
  --stop-when "os testes passam com 'npm test' e não há erros de lint" \
  --prevent-sleep on \
  "Corrige os bugs que encontrares nos testes.
   Não mexas em ficheiros não relacionados.
   Depois de cada correção, corre os testes.
   Preserva o código existente."
```

---

## 🌙 Antes de Dormir (8 horas)

Feature grande ou tarefa complexa:

```bash
gnhf \
  --agent claude \
  --max-iterations 20 \
  --stop-when "a feature está completa, os testes passam, o lint está limpo,
               e não foram alterados ficheiros não relacionados" \
  --prevent-sleep on \
  "Implementa a feature de exportação PDF.
   Usa a biblioteca jsPDF. Inclui cabeçalho, rodapé e tabelas formatadas.
   Trabalha em slices pequenas. Depois de cada slice, corre lint e testes.
   Preserva todo o código existente."
```

---

## ☀️ De Manhã: Analisar o Resultado

```bash
# Ver o que foi feito
git log --oneline --max-count=20

# Ver que ficheiros mudaram
git diff --stat main..gnhf/...

# Ver as mudanças exatas
git diff main..gnhf/...

# Ler o diário de bordo do GNHF
cat .gnhf/runs/*/notes.md

# Ver se o GNHF ainda está a correr
pgrep -fl 'gnhf|claude'
```

### Se gostaste do trabalho:

```bash
git checkout main             # Volta ao teu caderno original
git merge gnhf/...            # Cola o trabalho do GNHF
git push                      # Envia para o GitHub
```

### Se não gostaste:

```bash
git branch -D gnhf/...        # Apaga a fotocópia
# O teu caderno original fica como estava. Simples.
```

---

## ⚠️ Nunca te esqueças

```
┌─────────────────────────────────────────────────┐
│           ☑️ CHECKLIST ANTES DE LANÇAR            │
│                                                   │
│  ☐ git status --short  (está tudo limpo?)         │
│  ☐ git branch --show-current (branch certa?)      │
│  ☐ Tenho um --stop-when claro e verificável       │
│  ☐ O prompt descreve bem o objetivo               │
│  ☐ --max-iterations está definido (segurança)     │
└─────────────────────────────────────────────────┘
```

- **Nunca uses `--current-branch`** a menos que saibas exatamente o que estás a fazer.
- **O `--stop-when` é a peça mais importante.** Sê específico: "os testes passam" é melhor que "está bom".
- **O GNHF é um multiplicador, não um substituto.** Tu continuas a ser o revisor final.

---

## 📊 Merge vs Push (sem jargão)

| Operação | O que faz | Metáfora |
|----------|-----------|----------|
| **Merge** | Junta o trabalho do GNHF ao teu projeto | 📄 → 📒 Passar as anotações da fotocópia para o caderno |
| **Push** | Envia o projeto para o GitHub | 📒 → ☁️ Tirar foto do caderno e pôr online |

**A ordem é sempre: merge primeiro, push depois.**

---

## 🗑️ Limpeza

O GNHF cria ficheiros de log em `.gnhf/runs/`. Podes apagar esta pasta quando quiseres — são só registos.

```bash
rm -rf .gnhf/runs/
```

Branches `gnhf/...` que já não precisas:

```bash
git branch -D gnhf/...
```

---

## 🔧 Configuração (DeepSeek)

Para usar o GNHF com DeepSeek em vez de Anthropic (muito mais barato), cria o ficheiro `~/.gnhf/config.yml`:

```yaml
agent: claude

agentPathOverride:
  claude: /home/pedro/.local/bin/claude-deepseek

preventSleep: true
```

O wrapper `claude-deepseek` redireciona o tráfego para um proxy DeepSeek local.
Ver detalhes em [10X](https://github.com/Pedro2004-Leite/10X).

---

## 📦 Instalação

```bash
npm install -g gnhf
```

Requisitos:
- Node.js 18+
- Git
- Um agente de código instalado (Claude Code, Codex, Copilot, etc.)

---

## 📚 Créditos

GNHF é um projeto open-source de [kunchenguid](https://github.com/kunchenguid).
Este guia foi escrito para ser a referência rápida de bolso.
