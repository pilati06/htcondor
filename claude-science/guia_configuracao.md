# Claude Science no ciaagro.uel.br: guia do usuário

Validado em 30/11/2026 na conta epilati: instalação, login por túnel e um job HTCondor (cluster 111) rodando no pool real.

Cada usuário usa um par de portas próprio (a escolhida e ela + 1). Já em uso: 8200/8201 (epilati).
Sugestão para o professor: **8210/8211**. Troque `USUARIO` pelo seu login.

## 1. No notebook: abrir o túnel (deixe a janela aberta)

```bash
ssh -L 8210:localhost:8210 -L 8211:localhost:8211 USUARIO@ciaagro.uel.br
```

## 2. No servidor (dentro dessa sessão SSH): colar o bloco inteiro, só na primeira vez

```bash
# instala o Claude Science em ~/.local/bin
curl -fsSL https://claude.ai/install-claude-science.sh | bash
. ~/.profile

# chave + apelido SSH para o Claude Science rodar o HTCondor fora do sandbox
mkdir -p ~/.ssh && chmod 700 ~/.ssh
[ -f ~/.ssh/claude_science ] || ssh-keygen -t ed25519 -f ~/.ssh/claude_science -N "" -C claude-science
grep -qxF "$(cat ~/.ssh/claude_science.pub)" ~/.ssh/authorized_keys 2>/dev/null || cat ~/.ssh/claude_science.pub >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
grep -q '^Host ciaagro-local$' ~/.ssh/config 2>/dev/null || printf '\nHost ciaagro-local\n    HostName localhost\n    User %s\n    IdentityFile ~/.ssh/claude_science\n    IdentitiesOnly yes\n' "$USER" >> ~/.ssh/config
chmod 600 ~/.ssh/config
ssh -o StrictHostKeyChecking=accept-new ciaagro-local hostname   # deve imprimir: ciaagro

# inicia em segundo plano e mostra o link de login
claude-science serve --port 8210 --no-browser --detached
chmod 700 ~/.claude-science
claude-science url
```

## 3. No navegador do notebook

Abra o link `http://localhost:8210/?nonce=...` (vale por ~3 minutos; para outro, rode `claude-science url`).
Se o login não voltar pelo túnel, escolha **Paste code instead**. A conta Claude precisa ser Pro, Max, Team ou Enterprise.
O primeiro uso leva alguns minutos e ocupa ~10 GB na home.

## 4. No Claude Science: cadastrar o HTCondor

Customize → Compute → SSH → alias `ciaagro-local`.
Peça os comandos do HTCondor (condor_submit, condor_q...) **nesse alvo**. Dentro do sandbox o HTCondor não aparece configurado.

## Uso diário (trocar de notebook)

1. Abrir o túnel do passo 1.
2. No servidor: `claude-science url` (ou `claude-science serve --port 8210 --no-browser --detached` se tiver parado).
3. Abrir o link no navegador.

Outros comandos: `claude-science status`, `claude-science stop`, `claude-science update`.
Nunca use `--host 0.0.0.0` nem `--dangerously-no-sandbox`.
