# 📻 GNHF — O Meu Guia Rápido

O GNHF lança o Claude Code (via DeepSeek) repetidamente até atingir um objetivo.
Enquanto ele trabalha, eu durmo, almoço, ou vou viver a vida.

```
Eu → "Corrige os bugs e para quando os testes passarem"
        ↓
    📻 GNHF lança o agente
        ↓
    🤖 Trabalha, faz commits, corre testes
        ↓
    📻 Já cumpre a stop condition?
        ↓
    ❌ Não → Lança outra vez
    ✅ Sim → 🎉 Para!
```

---

## ⚙️ O Meu Setup

| Peça | O que tenho |
|------|-------------|
| Agente | `claude` |
| Modelo | DeepSeek V4 Pro (via `claude-deepseek` wrapper + proxy na porta 3210) |
| Branch principal local | `master` |
| Branch principal no GitHub | `main` (mas eu faço `git push origin master`) |
| Config GNHF | `~/.gnhf/config.yml` |
| DeepSeek proxy | `systemctl --user status deepseek-proxy.service` (porta 3210) |

**O GNHF nunca mexe no meu `master`.**
Cria sempre uma branch `gnhf/...` e trabalha lá.
Se não gostar do resultado, apago a branch e o `master` fica como estava.

---

## 📂 Antes de Lançar (SEMPRE)

```bash
git status --short              # Tudo limpo? Sem ficheiros vermelhos?
git branch --show-current       # Estou no master? (ou onde quero estar?)
git log --oneline -5            # Último estado conhecido
```

Se houver ficheiros por commitar: `git add -A && git commit -m "wip"` ou `git stash`.

---

## 🚀 Comando Base

```bash
gnhf \
  --agent claude \
  --max-iterations 5 \
  --stop-when "<condição>" \
  --prevent-sleep on \
  "<o meu objetivo>"
```

### Exemplo rápido (teste de 1 minuto):

```bash
gnhf \
  --agent claude \
  --max-iterations 1 \
  --stop-when "o ficheiro README tem uma secção de instalação" \
  "Adiciona uma secção de instalação ao README. Para quando terminares."
```

---

## 🎛️ As Minhas Flags

| Flag | Para que serve | O que eu uso |
|------|----------------|--------------|
| `--agent claude` | Usar o Claude Code | Sempre |
| `--max-iterations N` | Máximo de voltas (segurança) | 5 (almoço) / 20 (dormir) |
| `--stop-when "..."` | Condição para parar — **a mais importante** | Algo verificável |
| `--prevent-sleep on` | Impede o PC de adormecer | Sempre |
| `--worktree` | Trabalha numa sandbox isolada | Quando quero extra segurança |
| `--push` | Push automático a cada iteração | Quando quero seguir do telemóvel |

---

## 🍝 Almoço (30-60 min)

Tarefa pequena, bem definida, 5 iterações no máximo:

```bash
git status --short && git branch --show-current

gnhf \
  --agent claude \
  --max-iterations 5 \
  --stop-when "os testes passam e não há erros de lint" \
  --prevent-sleep on \
  "Corrige os bugs que encontras nos testes.
   Preserva o código existente. Não faças refactors não relacionados.
   Corre os testes depois de cada correção."
```

---

## 🌙 Dormir (8 horas)

Feature grande, 20 iterações, sem pressa:

```bash
git status --short && git branch --show-current

gnhf \
  --agent claude \
  --max-iterations 20 \
  --stop-when "a feature está completa, os testes passam, o lint limpo,
               e zero ficheiros não relacionados alterados" \
  --prevent-sleep on \
  "Implementa a feature X.
   Trabalha em slices pequenas e faz um commit por cada slice.
   Depois de cada slice, corre lint e testes.
   Preserva o código existente. Não faças refactors não relacionados."
```

---

## ☀️ Manhã: Analisar o Resultado

```bash
# 1. Que commits é que ele fez?
git log --oneline --max-count=20

# 2. Que ficheiros mudou? (substitui gnhf/... pelo nome real da branch)
git diff --stat master..gnhf/...

# 3. Ver as mudanças exatas
git diff master..gnhf/...

# 4. Ler o diário de bordo que o GNHF escreveu
cat .gnhf/runs/*/notes.md

# 5. Ainda está a correr?
pgrep -fl 'gnhf|claude'
```

### Se gostei do trabalho ✅

```bash
git checkout master            # Volto ao meu caderno original
git merge gnhf/...             # Colo o trabalho do GNHF no master
git push origin master         # Envio para o GitHub
```

### Se NÃO gostei ❌

```bash
git checkout master            # Volto ao meu caderno original
git branch -D gnhf/...         # Apago a branch do GNHF
# O meu master está exatamente como estava. Zero danos.
```

---

## 🗑️ Limpeza

```bash
# Apagar logs antigos do GNHF
rm -rf .gnhf/runs/

# Apagar branches gnhf/... que já não preciso
git branch | grep gnhf
git branch -D gnhf/...
```

---

## 🔧 A Minha Config do DeepSeek

Ficheiro `~/.gnhf/config.yml`:

```yaml
agent: claude

agentPathOverride:
  claude: /home/pedro/.local/bin/claude-deepseek

acpRegistryOverrides:
  claude: /home/pedro/.local/bin/claude-deepseek-acp

preventSleep: true
```

O proxy DeepSeek corre como serviço systemd (porta 3210).
Verificar se está vivo: `systemctl --user status deepseek-proxy.service`

Wrapper local: `~/.local/bin/claude-deepseek`
Wrapper ACP: `~/.local/bin/claude-deepseek-acp`

---

## ☑️ A Minha Checklist (decorei isto)

```
┌──────────────────────────────────────────┐
│  ☐ git status --short  (limpo?)          │
│  ☐ git branch --show-current (master?)   │
│  ☐ stop-when claro e verificável         │
│  ☐ prompt específico, não vago           │
│  ☐ max-iterations definido               │
│  ☐ deepseek-proxy.service está a correr? │
└──────────────────────────────────────────┘
```

---

## 📦 Instalação

```bash
npm install -g gnhf
```
