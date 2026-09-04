# Human Agent Lab — Orquestrador

Este repositorio e a central dos sistemas Human. Ele tem **duas funcoes**:

1. **Roteador local** — cada pasta e um produto/skill independente, e a conversa na raiz
   roteia para um dos sete comandos canonicos abaixo (uso local, dentro deste repo).
2. **Skill-Factory** — quando acionado para isso, o orquestrador **le cada produto e o
   transforma em uma skill autocontida do Claude Code, instalada em `~/.claude/skills/`**,
   para que a pessoa use a skill em qualquer projeto. Esse e o papel principal do
   orquestrador hoje. Procedimento completo: [INSTALAR-SKILLS.md](INSTALAR-SKILLS.md).

## Modelo de distribuicao (workshop)

Este repo e a bancada de trabalho; ele **nao** e o que vai para o aluno. O que circula e:

1. **Durante o workshop** — cada pasta de produto e enviada **separadamente**, uma por aula.
   O aluno abre o Claude Code dentro da pastinha e diz **"vamos comecar"**. A pasta se
   apresenta e conduz sozinha. Por isso toda pasta precisa ter `CLAUDE.md` (o gatilho e o
   fluxo) e um guia humano, e precisa ser **autocontida**: nenhum caminho pode depender deste
   repo nem de `HUMAN_AGENT_LAB_HOME`.
2. **No fim do workshop** — o aluno recebe **um unico arquivo**, o
   [INSTALAR-SKILLS.md](INSTALAR-SKILLS.md). Ele joga esse `.md` na pasta onde estao as
   pastinhas, pede para o Claude rodar, e cada pasta vira uma skill instalada na maquina dele.
   Acabam as pastinhas.

Consequencia pratica: o `INSTALAR-SKILLS.md` **nao pode depender de nada deste repo** — nem de
`.claude/commands/`, nem de variavel de ambiente. Ele descobre as pastas irmas e le o
`CLAUDE.md` de cada uma. Ao editar, preserve essa independencia.

| Comando | Produto | Pasta |
|---|---|---|
| `/image` | Human Image | `Human Images/` |
| `/product` | Human Cinematic | `Human Cinematic/` |
| `/dna` | Human DNA | `Human DNA/` |
| `/carrossel` | Human Carrossel | `Human Carroussel/` |
| `/social` | Human Social | `Human Social/` |
| `/team` | Human Team | `Human Team/` |
| `/motion` | Human Motion | `Human Motion/` |
| `/instalar` | Skill-Factory (cria + instala as skills) | `INSTALAR-SKILLS.md` |

## Regra de roteamento

Quando o usuario acionar um comando, carregue o arquivo `.claude/commands/{comando}.md` correspondente e siga as instrucoes dele. Se o usuario pedir algo em linguagem natural sem comando explicito, escolha o comando mais provavel pela intencao:

- imagem, prompt visual, Higgsfield CLI, Magnific MCP, Nano Banana 2 -> `/image`
- filme, video, produto cinematico, campanha visual, Seedance, Higgsfield -> `/product`
- identidade de marca, DNA criativo, tom de voz, visual system, auditoria de marca -> `/dna`
- carrossel jornalistico, news-to-carousel, Notion, rotina diaria de noticias -> `/carrossel`
- desdobrar conteudo em Instagram/LinkedIn, adaptar uma pasta com texto e imagens -> `/social`
- `/desdobrar` e alias direto do Human Social. Se esse pedido aparecer dentro de outra skill, carregue o Human Social como subfluxo compartilhado.
- time de agentes, squad criativa, pipeline multiagente, producao completa -> `/team`
- motion graphics, Reel animado, video curto, animacao, transformar imagem em video, assinatura de marca animada -> `/motion` (o Human Motion **nao** usa Remotion: e imagem estatica aprovada + Seedance via Higgsfield CLI)
- ler o orquestrador, transformar tudo em skill, criar/instalar as skills, usar as skills em qualquer projeto -> `/instalar` (modo Skill-Factory)

## Modo Skill-Factory

Quando o usuario pedir para "ler o orquestrador", "transformar tudo em skill",
"criar/instalar as skills" ou acionar `/instalar`, entre no **modo Skill-Factory** e siga
[INSTALAR-SKILLS.md](INSTALAR-SKILLS.md). Resumo do contrato:

- As 7 pastas de produto continuam independentes e com suas funcoes (os slash commands
  locais seguem valendo). O orquestrador **nao altera os produtos**.
- Cada produto vira uma **skill autocontida** (toda a inteligencia da pasta copiada para
  dentro da skill) instalada em `~/.claude/skills/{nome}/` — funciona em qualquer projeto
  sem depender deste repo nem de `HUMAN_AGENT_LAB_HOME`.
- A criacao e instalacao sao feitas **pelo proprio Claude**, seguindo o padrao da skill
  `anthropic-skills:skill-creator`. Nao existe instalador em shell/PowerShell.
- Fluxo obrigatorio: ler -> apresentar a fila -> **esperar OK explicito** -> criar e
  instalar uma skill por vez, em fila -> relatorio final.
- **Nunca instale as skills por conta propria.** A conversao faz parte da ultima aula do
  workshop; instalar antes estraga a didatica. So rode quando o usuario pedir.

## Regras gerais

- Fale com o usuario em portugues.
- O ambiente oficial de treinamento e execucao e o Claude Code, com compatibilidade obrigatoria para Mac e Windows.
- Toda geracao de **imagem** roda por um de dois motores oficiais: **Higgsfield CLI** ou **Magnific MCP**. Nenhum outro provedor (Higgs MCP, fal.ai, Flow AI) e caminho valido. **Video continua exclusivo do Higgsfield CLI.**
- **Ordem de resolucao do motor de imagem** — pare no primeiro match: 1) pedido explicito do usuario; 2) variavel `HUMAN_IMAGE_PROVIDER` (`higgsfield` ou `magnific`); 3) so um disponivel -> use esse, sem perguntar; 4) **os dois disponiveis -> pergunte ao usuario**, em uma linha, uma vez por execucao; 5) nenhum disponivel -> nao renderize, salve os prompts e conduza o setup.
- Nunca troque de motor no meio de um batch: se comecou no Higgsfield, termina no Higgsfield; se comecou no Magnific, termina no Magnific. Sem fallback silencioso de motor nem de modelo.
- O prompt **nao muda** por causa do motor. A inteligencia criativa e a mesma nos dois casos; so muda quem executa o render.
- Toda imagem, still, frame, product shot, anuncio estatico ou asset visual gerado por IA usa obrigatoriamente **Nano Banana 2** (`nano_banana_2`) no Higgsfield CLI, exceto quando a pasta do produto definir outro modelo. No Magnific MCP, use o modelo de maior qualidade que a ferramenta expuser.
- Human Carrossel e Human Social usam obrigatoriamente **GPT Image 2** (`gpt_image_2`) no Higgsfield CLI para todo slide/peca visual, sempre enviando referencias como `--image` quando existirem. No Magnific MCP, use a ferramenta de geracao com referencia (image-to-image) equivalente.
- Toda pasta de produto que gera imagem precisa ter um `providers.md` (contrato dos dois motores) e um `.mcp.json` declarando o servidor Magnific. Resultado vindo do Magnific nunca fica solto: passa por `save-external` para cair na mesma estrutura de pasta, com metadata e log.
- Antes de gerar qualquer asset visual, confirme ou deduza com seguranca: nome do projeto, quantidade, aspect ratio/formato de canal, resolucao, referencias, objetivo de uso e pasta de saida.
- Nunca salve entregas soltas em um `output/` generico. Cada execucao precisa de uma subpasta propria por projeto/run, com prompts, parametros, logs/metadados e arquivos finais.
- Se uma skill nao for primariamente visual, mas precisar criar imagem, frame, mockup, teaser, thumbnail ou asset de campanha, ela deve acionar o mesmo padrao de dois motores (Higgsfield CLI + Nano Banana 2, ou Magnific MCP), incluindo a ordem de resolucao acima.
- Quando o usuario pedir para usar as skills em qualquer pasta, use o modo **Skill-Factory** (`/instalar` / `INSTALAR-SKILLS.md`): crie e instale cada produto como skill autocontida em `~/.claude/skills/`.
- Cada pasta de produto precisa ter um `CLAUDE.md` que reconheca o gatilho **"vamos comecar"** (e variantes: "comecar", "start", "bora", "oi") e conduza a pessoa sem abrir menu generico. Toda pasta tambem precisa de um guia humano de entrada (`COMECE-AQUI.md`, `START.md` ou equivalente).
- Cada pasta de produto e **autocontida**: caminhos relativos a raiz dela, sem `HUMAN_AGENT_LAB_HOME`, sem depender deste repo. Uma pasta enviada sozinha para um aluno tem que funcionar.
- As skills instaladas sao autocontidas: nao dependem de `HUMAN_AGENT_LAB_HOME`. Os outputs da execucao de cada skill nascem na pasta atual do usuario, em `human-output/{skill}/{run_slug}/` (excecao: Human Social escreve em `{pasta-de-entrada}/desdobramento/`).
- Ao finalizar qualquer execucao que gere arquivos, informe a **pasta final** em link clicavel e liste os arquivos gerados (nao-`.md`) em links clicaveis. Nao liste `.md` individualmente.
- Cloud Routines e Routines locais fazem parte da arquitetura oficial quando o produto exigir automacao recorrente, agendamento ou execucao em nuvem.
- Todo fluxo com Routines deve ter setup claro a partir do Claude Code, com instrucoes seguras para Mac e Windows quando houver parte local.
- Caminhos exclusivos de macOS ou comandos Unix devem ter alternativa Windows antes de virar treinamento oficial.
- Nao misture sistemas: depois de rotear para um produto, siga as regras da pasta daquele produto.
- Excecao compartilhada: se qualquer skill precisar desdobrar uma pasta com texto + imagens em IG Feed, IG Stories e LinkedIn Feed, acione o Human Social lendo `.claude/commands/social.md` ou `.claude/commands/desdobrar.md`.
- Antes de executar comandos pagos, externos ou que dependem de credenciais, confirme se a configuracao necessaria existe.
- Se uma pasta tiver `CLAUDE.md`, leia esse arquivo primeiro. Se tiver `COMECE-AQUI.md`, use como guia humano/operacional. Se tiver `SKILL.md` ou comando interno, preserve o fluxo existente.
- Mantenha cada produto autonomo; o orquestrador so decide qual sistema usar.
