# INSTALAR SKILLS — o orquestrador Human

> **Para a pessoa que recebeu este arquivo:** coloque este `.md` na mesma pasta onde estão as
> pastinhas Human que você usou no workshop (`Human Images/`, `Human DNA/`, `Human Motion/`…),
> abra o Claude Code ali e diga:
>
> **"lê o INSTALAR-SKILLS.md e roda"**
>
> O Claude vai encontrar as pastas, te mostrar o que vai instalar, esperar seu OK, e converter
> cada pasta em uma **skill** do Claude Code. Depois disso você não precisa mais carregar
> pastinha nenhuma: em qualquer projeto, é só pedir o que você quer.

---

## Para o Claude — o que este arquivo é

Este é o **procedimento operacional completo**. Ele é autocontido: não depende de nenhum outro
arquivo, de nenhum repositório e de nenhuma variável de ambiente. Tudo o que você precisa saber
está aqui dentro.

Seu trabalho: ler as pastas de produto Human que estiverem **ao lado deste arquivo** e
transformar cada uma em uma **skill autocontida do Claude Code**, instalada na máquina da
pessoa.

### Regra de ouro

**Você não altera os produtos.** As pastas continuam funcionando exatamente como funcionam
hoje, cada uma com a sua função, abrindo o Claude Code lá dentro e dizendo "vamos começar".
Você só **lê** cada pasta e **gera + instala** uma cópia dela como skill.

### Fluxo obrigatório, sempre nesta ordem

1. **Descobrir** as pastas (Passo 1).
2. **Apresentar a fila** — o que será criado, de onde, para onde (Passo 2).
3. **Esperar o OK explícito da pessoa.** Não crie nem instale nada antes do OK.
4. Depois do OK, **criar e instalar uma skill por vez, em fila**, reportando cada uma
   (Passos 3 a 5).
5. **Relatório final** (Passo 6).

---

## Passo 1 — Descobrir as pastas

Liste os diretórios que estão ao lado deste arquivo:

```bash
ls -d */ 2>/dev/null
```

Windows (PowerShell):

```powershell
Get-ChildItem -Directory | Select-Object -ExpandProperty Name
```

Para cada diretório encontrado, identifique qual produto é. Use, nesta ordem:

1. **O nome da pasta**, comparado com a coluna "Pasta" do catálogo (Passo 3). Aceite variações:
   maiúsculas/minúsculas, com ou sem acento, `Carroussel` ou `Carrossel`, `Images` ou `Image`,
   sufixos como ` (1)` ou `-main` deixados por download/descompactação.
2. **O `CLAUDE.md` de dentro da pasta**, se o nome não bater. O primeiro título dele identifica
   o produto (`# HUMAN MOTION — instruções do projeto`, `# Maestro do DNA Criativo`, etc.).

**Ignore** pastas que não sejam produtos Human (`.git/`, `node_modules/`, pastas de trabalho
da pessoa).

**A pessoa pode ter só algumas das 7 pastas.** Isso é normal e esperado — as pastas são
distribuídas separadamente ao longo do workshop. Trabalhe com o que existe. Nunca invente uma
skill para uma pasta que não está ali, e nunca peça as pastas que faltam como se fossem
obrigatórias — apenas mencione, em uma linha, quais não foram encontradas.

Se **nenhuma** pasta for encontrada, pare e diga:

> Não encontrei nenhuma pasta Human aqui. Coloque este arquivo na mesma pasta onde estão as
> pastinhas (`Human Images/`, `Human DNA/`, etc.) e me chame de novo.

---

## Passo 2 — Apresentar a fila e esperar o OK

Mostre uma tabela curta e pare:

```
Encontrei N pastas Human aqui. Vou transformar cada uma numa skill instalada em
~/.claude/skills/ — as pastas continuam intactas, eu só leio elas.

| Pasta                | Vira a skill      |
|----------------------|-------------------|
| Human Images/        | human-image       |
| Human DNA/           | human-dna         |
| ...                  | ...               |

Depois disso, em qualquer projeto, é só pedir: "cria uma imagem editorial de perfume",
"monta o DNA da minha marca", "faz um Reel animado" — a skill certa entra sozinha.

Posso instalar?
```

Se alguma skill já existir em `~/.claude/skills/`, avise na mesma mensagem que ela será
**sobrescrita** (a operação é idempotente — rodar de novo é seguro).

**Espere o OK.** Não prossiga sem ele.

---

## Passo 3 — O catálogo

Uma linha por produto. `{PASTA}` é o caminho da pasta encontrada no Passo 1.

### `human-image` — pasta `Human Images/`

- **Bundle:** `CLAUDE.md`, `COMECE-AQUI.md`, `imageprompts.md`, `stylized.md`, `providers.md`
  → `reference/`; `scripts/render_image.py` → `scripts/`
- **Não empacote:** `.mcp.json`, nem qualquer pasta de material de cliente (PDFs de marca,
  DNAs prontos) que alguém tenha deixado ali
- **Saída das execuções:** `human-output/image/{slug}/`
- **description:**
  `Human Image — direção fotográfica e render de imagens via Higgsfield CLI (Nano Banana 2) ou Magnific MCP. Use quando o usuário pedir imagem, foto, still, foto editorial, product shot estático, anúncio estático, thumbnail ou asset visual gerado por IA, ou transformar uma referência/ideia em imagem renderizada. Decide câmera, lente, luz, composição, textura e resolução e gera os arquivos finais.`

### `human-cinematic` — pasta `Human Cinematic/`

- **Bundle:** todos os `*.md` da raiz (`CLAUDE.md`, `COMECE-AQUI.md`, `PRODUCT-SHOTS.md`,
  `README.md`, `SCRIPT_AI_SYSTEM.md`, `SETUP-GUIDE.md`, `seedance-prompt-framework.md`,
  `providers.md`) → `reference/`; `_template/` → `assets/_template/`
- **Não empacote:** `campaigns/` com campanhas reais (só o `README.md` dela)
- **Saída das execuções:** `human-output/product/{slug}/`, com `internal/` + `output/`
- **description:**
  `Human Cinematic — produção cinematográfica: campanhas, product shots impossíveis, roteiros, character sheets, frames por cena e vídeos via Higgsfield (Seedance, Nano Banana 2, Kling); imagens também podem sair pelo Magnific MCP. Use quando o usuário pedir filme, curta, campanha visual, vídeo cinematográfico, product shot premium de estúdio, ou conduzir da ideia até frames aprovados e vídeo. Regra-chave: vídeo só depois de frames aprovados.`

### `human-dna` — pasta `Human DNA/`

- **Bundle:** `CLAUDE.md` e o guia humano da raiz → `reference/`; `inteligencias/*.md`
  → `reference/inteligencias/`; `inteligencias/_template/` → `assets/_template/`;
  `scripts/*.py` → `scripts/`
- **Não empacote:** `projetos/` (marcas reais da pessoa)
- **Saída das execuções:** `human-output/dna/{slug}/`, gerando `resultado/DNA.md`,
  `resultado/DNA.pdf` e o `CLAUDE.md` do projeto
- **description:**
  `Human DNA — cria o DNA Criativo de uma marca: um DNA.md completo (identidade visual, tom de voz, estratégia, audiência, fotografia, comportamento, anti-padrões) mais um CLAUDE.md de projeto para o Claude seguir o estilo. Use quando o usuário pedir identidade de marca, DNA criativo, tom de voz, sistema visual, brand guidelines, diretrizes de marca ou auditoria de marca. Conduz o briefing uma pergunta por vez.`

### `human-carrossel` — pasta `Human Carroussel/`

- **Bundle:** `CLAUDE.md`, `COMECE-AQUI.md`, `providers.md` e todos os `NN-*.md` → `reference/`
- **Modelo de imagem:** `gpt_image_2` — **exceção da casa**, não use Nano Banana aqui
- **Saída das execuções:** `human-output/carrossel/{slug}/`
- **description:**
  `Human Carrossel — cria carrosséis de Instagram em escala (News-to-Carrossel): coleta notícias, escolhe pauta, escreve headline e copy dos slides e renderiza com GPT Image 2 via Higgsfield CLI ou Magnific MCP. Use quando o usuário pedir carrossel jornalístico, rotina diária de notícias, carrossel sob demanda a partir de um tema simples ou conteúdo próprio, ou setup de Notion/Routines para carrosséis. Usa R1 (News Scout) e R2 (Carousel Creator).`

### `human-social` — pasta `Human Social/`

- **Bundle:** `CLAUDE.md`, `AGENTS.md`, `COMECE-AQUI.md`, `providers.md`,
  `.claude/skills/desdobrar/SKILL.md` → `reference/`; `scripts/desdobrar.py` → `scripts/`
- **Não empacote:** `.Codex/` (wrapper de compatibilidade), `origem/` com material real
- **Tradução de caminho:** o `SOCIAL_HOME` dos arquivos passa a ser **o diretório da própria
  skill**. O script fica em `scripts/desdobrar.py` relativo a ela.
- **Saída das execuções:** `{pasta-de-entrada}/desdobramento/` — **exceção**: esta skill
  escreve na pasta que a pessoa apontar, não em `human-output/`
- **description:**
  `Human Social — desdobra uma pasta com texto + imagens em peças nativas para Instagram Feed, Instagram Stories e LinkedIn Feed. Não é resize: gera novas imagens por plataforma, com chain de referência e legenda própria para cada rede. Use quando o usuário pedir para desdobrar, adaptar ou multiplicar conteúdo para redes sociais, ou apontar uma pasta com legenda .txt e imagens. Também serve como subfluxo de outras skills.`

### `human-team` — pasta `Human Team/`

- **Bundle:** `CLAUDE.md`, `AGENTS.md`, `README.md`, `.claude/commands/team.md`,
  `.claude/skills/opensquad/SKILL.md` → `reference/`; `_opensquad/core/**`,
  `squads/team/**` e `skills/**` → `assets/`
- **Não empacote:** `dashboard/` inteiro (node_modules e assets binários pesados),
  `.mcp.json`, `.codex/`, `Campanhas/`, `package-lock.json`
- **Saída das execuções:** `human-output/team/{run_id}/`
- **Notas:** Playwright/MCP e Notion MCP são **opcionais** — cite, não exija
- **description:**
  `Human Team — time de agentes criativos (OpenSquad) que transforma uma ideia, referência ou material existente em produção completa: brief, conceito, roteiro, direção de arte, storyboard, imagens (teaser/principais/secundárias), anúncios 9:16/4:5/16:9, copy-pack, calendário e handoff. Use quando o usuário pedir squad criativa, pipeline multiagente, time de agentes, campanha completa ou produção criativa end-to-end. Não abre menu genérico: inicia a squad criativa padrão.`

### `human-motion` — pasta `Human Motion/`

- **Bundle:** `CLAUDE.md`, o guia humano da raiz (`START.md` ou `COMECE-AQUI.md`),
  `GERADORES.md`, `providers.md` e `prompts/*.md` → `reference/`; `scripts/*.py` → `scripts/`
- **Não empacote:** `assets/` (são os arquivos da pessoa) e `output/` (execuções antigas).
  Recrie só a estrutura vazia em `assets/estrutura/` se quiser preservar os `README.md`
  explicativos.
- **Saída das execuções:** `human-output/motion/{slug}/`, com `01-frame/` e `02-motion/`
- **description:**
  `Human Motion — vídeo e motion graphics: cria Reels animados, gera a imagem-base e anima com Seedance, aplica pacing e beat-matching e entrega o MP4. Quando precisar de imagem/frame/textura/thumbnail, gera antes via Higgsfield CLI ou Magnific MCP. Use quando o usuário pedir Reel, motion graphics, animação, vídeo curto animado ou render de vídeo pelo terminal.`

### Regra de empacotamento (vale para todos)

Empacote **o que realmente existe na pasta**, não uma lista fixa — algumas pastas mudaram desde
que este catálogo foi escrito. Se um arquivo citado acima não existir, siga sem ele e registre
no relatório final.

**Exclua sempre:** `node_modules/`, `.git/`, `dist/`, `build/`, `.vite/`, `__pycache__/`,
`*.pyc`, `*.log`, `*.tsbuildinfo`, `.DS_Store`, `Thumbs.db`, `package-lock.json`, e qualquer
`output/`, `runs/`, `human-output/` ou `projetos/` com resultados de execuções anteriores.

**Exclua por peso e portabilidade:** dashboards compilados e seus binários, e configuração
específica da máquina (`.mcp.json`, `.codex/`, `config.toml`). Eles ficam na pasta original; a
skill cita Playwright/Notion MCP como **opcionais**.

**Exclua material de cliente:** PDFs de marcas reais, campanhas reais, projetos reais. A skill
é a inteligência, não o acervo.

---

## Passo 4 — Montar e instalar cada skill

Para cada produto da fila, na ordem do catálogo:

### 4.1 — Verificar colisão

Se `~/.claude/skills/{nome}/` já existir, avise em uma linha que vai sobrescrever e prossiga.

### 4.2 — Criar a árvore

```bash
SKILL_DIR="$HOME/.claude/skills/{nome}"
mkdir -p "$SKILL_DIR/reference" "$SKILL_DIR/scripts" "$SKILL_DIR/assets"
```

Windows (PowerShell):

```powershell
$SkillDir = "$env:USERPROFILE\.claude\skills\{nome}"
New-Item -ItemType Directory -Force -Path "$SkillDir\reference","$SkillDir\scripts","$SkillDir\assets"
```

Crie só as subpastas que a origem realmente preenche.

### 4.3 — Copiar a inteligência

Use as ferramentas nativas do Claude Code (Bash/Read/Write) ou, se preferir, `rsync`:

```bash
rsync -a --delete \
  --exclude 'node_modules/' --exclude '.git/' --exclude 'dist/' --exclude 'build/' \
  --exclude '.vite/' --exclude '__pycache__/' --exclude '*.pyc' --exclude '*.log' \
  --exclude '*.tsbuildinfo' --exclude '.DS_Store' --exclude 'Thumbs.db' \
  "{PASTA}/" "$SKILL_DIR/reference/"
```

Windows: `robocopy "{PASTA}" "$SkillDir\reference" /E /XD node_modules .git dist build __pycache__ /XF *.log *.pyc`

**Sempre ofereça os dois caminhos** quando mostrar um comando à pessoa.

### 4.4 — Escrever o `SKILL.md`

O `SKILL.md` é carregado em contexto toda vez que a skill dispara, então ele precisa ser
**conciso** e usar disclosure progressivo: o corpo dá o passo a passo e **aponta** para os
arquivos pesados em `reference/`, que você lê sob demanda.

**Frontmatter (obrigatório):**

```yaml
---
name: {nome}          # minúsculas e hifens, igual ao nome da pasta da skill, ≤ 64 chars
description: {desc}   # ≤ 1024 chars, 3ª pessoa, rico em gatilhos, com "Use quando..."
---
```

Use a `description` **exata** do catálogo. Ela foi escrita para o roteamento automático
funcionar.

**Corpo — de onde ele sai.** A fonte é o **`CLAUDE.md` da pasta de origem**: ele já contém a
identidade, a regra zero, o comportamento de entrada e o fluxo passo a passo. Sintetize esse
conteúdo, complementando com o guia humano da pasta quando ajudar.

**Tradução de caminhos — a parte que mais quebra se você errar.** Onde o original lê
`imageprompts.md` ou roda `python3 scripts/render_image.py`, ele está falando de caminhos
**relativos à pasta de origem**. Dentro da skill, esses caminhos viram
`reference/imageprompts.md` e `scripts/render_image.py`, **relativos ao diretório da própria
skill** (`~/.claude/skills/{nome}/`). Deixe isso explícito no corpo do `SKILL.md`.

**Adapte o comportamento de entrada.** Na pasta, o gatilho é a pessoa dizer "vamos começar"
depois de abrir o Claude Code lá dentro. Na skill, o gatilho é a `description` — a skill entra
sozinha quando a pessoa descreve a intenção. Reescreva a abertura para isso: se a pessoa já
disse o que quer, vá direto ao fluxo; só se apresente e pergunte quando faltar informação.

### 4.5 — Regras globais que TODA skill herda

Estas regras vinham do orquestrador. Como a skill roda sozinha, em qualquer projeto, elas
precisam estar escritas **dentro** de cada `SKILL.md`:

- **Fale com a pessoa em português.** Prompts para os modelos, em inglês (exceto Seedance, que
  vai em chinês no Human Cinematic).
- **Geração de imagem = dois motores oficiais: Higgsfield CLI ou Magnific MCP.** Nunca Higgs
  MCP, fal.ai ou Flow. **Vídeo continua exclusivo do Higgsfield CLI.** No Higgsfield, imagens
  saem em **Nano Banana 2** (`nano_banana_2`); **exceção:** `human-carrossel` e `human-social`
  usam `gpt_image_2`. No Magnific, use o modelo de maior qualidade que a ferramenta expuser
  (e a ferramenta de image-to-image quando houver referência).
- **Ordem de resolução do motor de imagem** — pare no primeiro match: 1) pedido explícito da
  pessoa; 2) variável `HUMAN_IMAGE_PROVIDER` (`higgsfield` ou `magnific`); 3) só um disponível
  → use esse, sem perguntar; 4) **os dois disponíveis → pergunte à pessoa**, em uma linha, uma
  vez por execução; 5) nenhum → não renderize, salve os prompts e conduza o setup. Nunca troque
  de motor no meio de um batch e nunca faça fallback silencioso. O prompt não muda por causa do
  motor.
- **A skill leva o `providers.md` da pasta de origem** para `reference/providers.md` e cita ele
  no corpo. Se o produto gera imagem por script, o script precisa ter os subcomandos
  `check-providers` e `save-external` — o resultado do Magnific passa por `save-external` para
  cair na mesma estrutura de pasta, com metadata e log.
- **Magnific em qualquer projeto.** A skill roda fora da pasta de origem, então o `.mcp.json`
  local não vale. Se a pessoa escolher Magnific e o servidor não estiver registrado, oriente o
  registro único: `claude mcp add --transport http --scope user magnific https://mcp.magnific.com/mcp`.
- **Antes de gerar qualquer asset visual**, confirme ou deduza com segurança: nome do projeto,
  quantidade, aspect ratio, resolução, referências, objetivo de uso e pasta de saída.
- **Os outputs nascem na pasta atual da pessoa**, nunca dentro da skill: use
  `human-output/{skill}/{slug}/` no diretório onde o Claude Code foi aberto. Exceção:
  `human-social` escreve em `{pasta-de-entrada}/desdobramento/`.
- **Cada execução em subpasta própria**, com prompts, parâmetros, logs/metadados e finais —
  nunca solto num `output/` genérico.
- **Relatório final** sempre com a **pasta final em link clicável** e os **arquivos gerados**
  (não-`.md`) em links clicáveis. Não liste `.md` individualmente.
- **Confirme configuração e credenciais** antes de comandos pagos, externos ou que dependam de
  login (Higgsfield, Notion MCP). Não exponha stack trace.
- **Mac e Windows:** todo caminho ou comando Unix precisa de alternativa Windows.

### 4.6 — Validar antes de seguir

- O `SKILL.md` tem frontmatter válido, com `name` igual ao nome da pasta da skill e
  `description` com no máximo 1024 caracteres.
- Todo script citado no corpo existe de verdade em `scripts/`.
- Todo arquivo citado no corpo existe de verdade em `reference/`.
- Nenhum caminho aponta para fora da skill, e não sobrou nenhuma menção a
  `HUMAN_AGENT_LAB_HOME`.

### 4.7 — Reportar e seguir

Uma linha por skill instalada: nome, quantos arquivos de referência, quantos scripts. Depois
vá para a próxima. **Não instale tudo em silêncio e reporte só no fim.**

---

## Passo 5 — Se faltar alguma coisa

Se um script citado no catálogo não existir na pasta (por exemplo
`Human Images/scripts/render_image.py`, usado por `human-image`), **não invente um substituto e
não instale a skill quebrada em silêncio**. Diga o que faltou, instale o resto e registre a
lacuna no relatório final.

---

## Passo 6 — Relatório final

Entregue à pessoa:

- A lista das skills instaladas e o caminho `~/.claude/skills/`
  (Windows: `%USERPROFILE%\.claude\skills\`).
- As pastas que não foram encontradas, se houver — em uma linha, sem cobrança.
- **O aviso de reabrir o Claude Code**: o catálogo de skills só recarrega numa sessão nova.
- **Como usar:** em qualquer projeto, basta descrever a intenção — *"cria uma imagem editorial
  de perfume"*, *"monta o DNA da minha marca"*, *"desdobra essa pasta pro Instagram"*. A skill
  certa entra sozinha pela `description`. Não é preciso decorar comando nenhum.
- **Onde saem os arquivos:** `human-output/{skill}/{run}/`, dentro do projeto onde a pessoa
  estiver — nunca dentro da skill.
- Que as pastinhas originais continuam funcionando, e podem ser guardadas ou apagadas: a skill
  é uma cópia completa da inteligência.

---

## O que NÃO fazer

- **Não altere as pastas de produto.** Este procedimento é somente leitura sobre elas.
- **Não instale nada antes do OK explícito** da pessoa.
- **Não crie uma skill para uma pasta que não existe** no diretório.
- **Não empacote** `node_modules/`, dashboards compilados, `output/` de execuções antigas nem
  material de cliente.
- **Não deixe a skill dependendo** da pasta de origem, deste arquivo ou de qualquer variável de
  ambiente. Se a pessoa apagar as pastinhas, as skills têm que continuar funcionando.
