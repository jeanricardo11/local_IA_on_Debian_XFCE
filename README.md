# 🤖 Assistente de IA Local — Debian 13 (XFCE)

![Debian 13](https://img.shields.io/badge/Debian-13%20Trixie-A81D33?style=for-the-badge&logo=debian&logoColor=white)
![XFCE4](https://img.shields.io/badge/Desktop-XFCE4-2284F2?style=for-the-badge&logo=xfce&logoColor=white)
![Ollama](https://img.shields.io/badge/Engine-Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![Python 3](https://img.shields.io/badge/Python-3-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Shell-Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![RAM Alvo](https://img.shields.io/badge/RAM%20Alvo-16%20GB-00E0EB?style=for-the-badge)

Automação e guia operacional para executar modelos de linguagem locais via **Ollama** em laptop com **Debian 13 + XFCE** (CPU Intel Core i5, 16 GB de RAM, GPU integrada), integrando **ShellGPT (`sgpt`)**, script Python próprio (`ia` em modo CLI e GUI via `zenity`), atalhos globais de teclado no XFCE e controle rígido de memória no `systemd`.

---

## 📑 Sumário

- [📋 Arquitetura do Ambiente](#-arquitetura-do-ambiente)
- [🧠 Modelos e Gestão de Memória](#-modelos-e-gestão-de-memória)
- [⚙️ Pré-requisitos](#️-pré-requisitos)
- [🚀 Instalação Automatizada](#-instalação-automatizada)
- [💻 Comandos Básicos do Dia a Dia](#-comandos-básicos-do-dia-a-dia)
- [🛠️ Procedimentos Manuais de Referência](#️-procedimentos-manuais-de-referência)
- [✅ Validação do Ambiente](#-validação-do-ambiente)
- [🗂️ Arquivos e Caminhos Criados](#️-arquivos-e-caminhos-criados)
- [🩺 Solução de Problemas Comuns](#-solução-de-problemas-comuns)
- [⚠️ Avisos de Segurança](#️-avisos-de-segurança)

---

## 📋 Arquitetura do Ambiente

O **Ollama** roda como serviço único em segundo plano na porta local `11434`. Todas as interfaces (terminal, ShellGPT e janelas do XFCE) consultam a mesma API local sem duplicar o consumo de RAM.

| Componente | Interface | Função |
| :--- | :--- | :--- |
| **Ollama (`systemd`)** | `http://127.0.0.1:11434` | Motor local que carrega e descarrega os modelos na RAM |
| **ShellGPT (`sgpt`)** | Terminal (via `pipx` + `litellm`) | Consultas rápidas, análise de logs/pipes e geração de comandos |
| **Assistente (`ia`)** | `~/scripts/assistente.py` | Script Python próprio com confirmação antes de executar |
| **Modo Gráfico (`ia --gui`)** | `zenity` + `xfce4-terminal` | Caixa de entrada, edição do comando e execução em terminal via atalho |

---

## 🧠 Modelos e Gestão de Memória

Manter os dois modelos baixados ocupa apenas espaço em disco (~7 GB a 8 GB somados). A política configurada no `systemd` garante que no máximo **1 modelo** fique carregado na RAM por vez e que ele seja liberado após **2 minutos** de inatividade.

| Modelo | RAM Estimada | Uso Indicado | Chamada Padrão |
| :--- | :--- | :--- | :--- |
| **`qwen3.5:4b`** | ~3,8 GB | Operação rápida do sistema, dúvidas curtas, textos e atalho diário | `ia`, `sgpt`, `Ctrl + Alt + I` |
| **`qwen2.5-coder:7b`** | ~5 GB a 6 GB | Programação, scripts complexos, depuração e análise de erros longos | `iacode`, `sgptcode`, `Ctrl + Alt + C` |

> **Alternativas leves compatíveis com 16 GB de RAM:** `gemma3:4b` (uso geral, menos de 4 GB de RAM) e `llama3.2:3b` (máxima velocidade, ~2,5 GB de RAM).

---

## ⚙️ Pré-requisitos

- Sistema baseado em **Debian 13** com `apt-get` e `systemd`.
- Sessão gráfica **XFCE4** ativa no momento da instalação (para registro automático dos atalhos via `xfconf-query`).
- Usuário comum com permissão de `sudo` (o instalador bloqueia execução direta como `root`).
- Dependências instaladas automaticamente pelo script: `curl`, `pipx`, `python3`, `python3-requests`, `zenity`, `libnotify-bin`.

---

## 🚀 Instalação Automatizada

1. Coloque o script `setup-ia-local.sh` na pasta desejada e dê permissão de execução:

```bash
chmod +x setup-ia-local.sh
```

2. Execute a partir de um terminal **dentro da sessão gráfica do XFCE** (sem `sudo` na frente):

```bash
./setup-ia-local.sh
```

3. Recarregue o `~/.bashrc` na sessão atual do terminal:

```bash
source ~/.bashrc
```

### 🔧 Personalização na execução (opcional)

Qualquer parâmetro pode ser sobrescrito via variável de ambiente antes do comando:

```bash
OLLAMA_MODEL=qwen3.5:4b \
OLLAMA_CODER_MODEL=qwen2.5-coder:7b \
OLLAMA_KEEP_ALIVE=2m \
OLLAMA_MAX_LOADED_MODELS=1 \
XFCE_SHORTCUT='<Primary><Alt>i' \
XFCE_CODER_SHORTCUT='<Primary><Alt>c' \
./setup-ia-local.sh
```

---

## 💻 Comandos Básicos do Dia a Dia

### ⚡ Assistente próprio (`ia` e `iacode`)

```bash
# Gerar comando com o modelo rápido (qwen3.5:4b) e confirmar [s/N]
ia "mostrar uso de disco por partição"

# Gerar comando ou script complexo com o modelo Coder (qwen2.5-coder:7b)
iacode "criar comando rsync para backup incremental da pasta Documentos"

# Chamar qualquer outro modelo instalado sem alterar arquivos
OLLAMA_MODEL=gemma3:4b ia "compactar a pasta Projetos em tar.gz"

# Abrir a janela gráfica (zenity) manualmente pelo terminal
ia --gui
```

### 💬 ShellGPT (`sgpt` e `sgptcode`)

```bash
# Gerar comando shell com confirmação interativa ([E]xecute, [D]escribe, [A]bort)
sgpt -s "listar processos ordenados por uso de RAM"

# Analisar saída de comandos ou logs via pipe
dmesg | tail -n 20 | sgpt "existe algum erro crítico nestas linhas?"

# Consultas de programação e depuração com qwen2.5-coder:7b
sgptcode "explicar e corrigir erro de índice fora do intervalo em Python"
```

### ⌨️ Atalhos Globais no XFCE

| Atalho | Modelo | Fluxo de Execução |
| :--- | :--- | :--- |
| **`Ctrl + Alt + I`** | `qwen3.5:4b` | Abre caixa `zenity` → consulta API → exibe comando editável → executa no `xfce4-terminal` |
| **`Ctrl + Alt + C`** | `qwen2.5-coder:7b` | Mesmo fluxo gráfico usando o modelo focado em código e automação |

### 🦙 Gerenciamento do Ollama

```bash
# Listar modelos baixados em disco
ollama list

# Ver qual modelo está carregado na RAM no momento
ollama ps

# Baixar um novo modelo
ollama pull qwen2.5-coder:7b

# Descarregar um modelo da RAM imediatamente (sem esperar 2 minutos)
ollama stop qwen3.5:4b
ollama stop qwen2.5-coder:7b

# Abrir chat interativo direto no terminal (use /set nothink no qwen3.5 se quiser respostas curtas)
ollama run qwen3.5:4b

# Remover um modelo do disco
ollama rm nome_do_modelo
```

---

## 🛠️ Procedimentos Manuais de Referência

Caso precise reaplicar algum ajuste separadamente sem rodar o `setup-ia-local.sh` inteiro:

### 1. Limite de RAM e tempo de liberação no `systemd`

```bash
sudo mkdir -p /etc/systemd/system/ollama.service.d
sudo tee /etc/systemd/system/ollama.service.d/override.conf >/dev/null <<'EOF'
[Service]
Environment="OLLAMA_KEEP_ALIVE=2m"
Environment="OLLAMA_MAX_LOADED_MODELS=1"
EOF

sudo systemctl daemon-reload
sudo systemctl restart ollama
```

### 2. Aliases no `~/.bashrc`

```bash
cat >> ~/.bashrc <<'EOF'
# --- setup-ia-local start ---
alias iacode='OLLAMA_MODEL=qwen2.5-coder:7b ia'
alias sgptcode='sgpt --model ollama/qwen2.5-coder:7b'
# --- setup-ia-local end ---
EOF
source ~/.bashrc
```

### 3. Registro de atalhos no XFCE via `xfconf-query`

> **Nota:** o gerenciador de atalhos do XFCE não lê aliases do `~/.bashrc` nem interpreta atribuição direta de variável sem `/usr/bin/env`. Use sempre aspas simples no parâmetro `-p`.

```bash
# Atalho padrão (Ctrl + Alt + I)
xfconf-query -c xfce4-keyboard-shortcuts \
  -p '/commands/custom/<Primary><Alt>i' \
  -n -t string \
  -s '/usr/local/bin/ia --gui'

# Atalho Coder (Ctrl + Alt + C)
xfconf-query -c xfce4-keyboard-shortcuts \
  -p '/commands/custom/<Primary><Alt>c' \
  -n -t string \
  -s '/usr/bin/env OLLAMA_MODEL=qwen2.5-coder:7b /usr/local/bin/ia --gui'
```

Para remover um atalho criado:

```bash
xfconf-query -c xfce4-keyboard-shortcuts -p '/commands/custom/<Primary><Alt>c' -r
```

---

## ✅ Validação do Ambiente

Execute o bloco abaixo para confirmar que todos os componentes estão ativos e configurados:

```bash
# 1. Status do serviço Ollama (esperado: active)
systemctl is-active ollama

# 2. Variáveis de memória carregadas sem truncamento do paginador
systemctl show --no-pager ollama -p Environment --value | tr ' ' '\n' | grep -E '^OLLAMA_'

# 3. Modelos disponíveis em disco
ollama list

# 4. Binários acessíveis no PATH
which ia sgpt

# 5. Atalhos registrados no XFCE
xfconf-query -c xfce4-keyboard-shortcuts -p '/commands/custom/<Primary><Alt>i'
xfconf-query -c xfce4-keyboard-shortcuts -p '/commands/custom/<Primary><Alt>c'
```

### Teste prático do limite de 1 modelo na RAM

```bash
ollama run qwen3.5:4b "ok" >/dev/null
ollama run qwen2.5-coder:7b "ok" >/dev/null
ollama ps
```

Resultado esperado: `ollama ps` deve listar apenas `qwen2.5-coder:7b`, confirmando que `qwen3.5:4b` foi descarregado automaticamente.

---

## 🗂️ Arquivos e Caminhos Criados

| Caminho | Descrição |
| :--- | :--- |
| `/etc/systemd/system/ollama.service.d/override.conf` | Variáveis `OLLAMA_KEEP_ALIVE` e `OLLAMA_MAX_LOADED_MODELS` do serviço |
| `~/.config/shell_gpt/.sgptrc` | Configuração do ShellGPT apontando para o Ollama local via LiteLLM |
| `~/scripts/assistente.py` | Script Python unificado para os modos CLI e `--gui` |
| `/usr/local/bin/ia` | Link simbólico apontando para `~/scripts/assistente.py` |
| `~/.bashrc` | Bloco delimitado com os aliases `iacode` e `sgptcode` |
| `~/.config/xfce4/xfconf/xfce-perchannel-xml/xfce4-keyboard-shortcuts.xml` | Armazenamento interno do XFCE atualizado via `xfconf-query` |

---

## 🩺 Solução de Problemas Comuns

- **Saída cortada (`lines 1-1/1 (END)`) ao inspecionar variáveis com `systemctl show`:**
  Pressione `q` para sair do paginador `less` e utilize a flag `--no-pager`:
  ```bash
  systemctl show --no-pager ollama -p Environment --value | tr ' ' '\n'
  ```
- **Confirmar se o `systemd` leu o arquivo `override.conf`:**
  ```bash
  systemctl cat --no-pager ollama
  ```
  O final da saída deve exibir `# /etc/systemd/system/ollama.service.d/override.conf` com as duas diretivas `Environment=`.
- **Atalho `Ctrl + Alt + I` ou `Ctrl + Alt + C` já está em uso:**
  O instalador não sobrescreve atalhos existentes. Verifique o que ocupa a tecla com `xfconf-query -c xfce4-keyboard-shortcuts -p '/commands/custom/<Primary><Alt>c'` e escolha outra combinação (por exemplo, `<Super>i` ou `<Super>c`).
- **`sgpt` não encontrado logo após a instalação:**
  O `pipx` adiciona `~/.local/bin` ao `PATH`. Execute `source ~/.bashrc` ou abra um novo terminal.

---

## ⚠️ Avisos de Segurança

- O instalador oficial do Ollama utiliza execução remota via pipe (`curl -fsSL https://ollama.com/install.sh | sh`).
- Modelos de IA podem sugerir comandos incorretos ou destrutivos. **Revise sempre o comando exibido** antes de confirmar no terminal (`[s/N]`), no ShellGPT (`[E]`) ou na caixa editável do `zenity` — especialmente operações envolvendo `sudo`, `rm`, `dd`, `chmod`/`chown` recursivos e redirecionamentos de disco.
