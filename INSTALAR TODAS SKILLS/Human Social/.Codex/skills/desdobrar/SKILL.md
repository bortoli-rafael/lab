---
name: desdobrar
description: Compatibilidade Codex para o Human Social. Desdobra uma pasta com texto + imagens em Instagram Feed, Instagram Stories e LinkedIn Feed usando Higgsfield CLI (GPT Image 2) ou Magnific MCP, imagem-base por referencia e PDF final.
---

# /desdobrar — Human Social

Este arquivo existe para roteadores que procuram a skill em `.Codex/skills/desdobrar/SKILL.md`.

A skill canonica fica em:

```text
${SOCIAL_HOME}/.claude/skills/desdobrar/SKILL.md
```

Antes de executar, leia:

1. `${SOCIAL_HOME}/AGENTS.md`
2. `${SOCIAL_HOME}/CLAUDE.md`
3. `${SOCIAL_HOME}/providers.md`
4. `${SOCIAL_HOME}/.claude/skills/desdobrar/SKILL.md`

## Regras de compatibilidade

- Nunca procure `scripts/desdobrar.py` relativo ao projeto atual do usuario.
- Use sempre o caminho absoluto:

```bash
python3 "$SOCIAL_HOME/scripts/desdobrar.py" ...
```

- Todo render visual sai por um de dois motores: Higgsfield CLI (`gpt_image_2`) ou Magnific MCP. Resolva pela ordem do `providers.md`; se os dois existirem, pergunte ao usuario uma vez qual usar. Um motor por execucao.
- Toda chamada `generate` precisa receber `--base <arte-mae>`.
- No caminho Magnific: `build-prompt` para pegar o prompt final, e `save-external` para gravar o retorno. Nunca use o prompt cru nem baixe o arquivo na mao.
- O padrao e `--reference-mode base-only`, para manter todos os formatos muito perto da arte-mae.
- Desdobramento nao e redesign: preservar identidade, fonte, paleta, elementos, logo/assinatura e hierarquia da imagem enviada.
- Feed e LinkedIn ficam muito fieis a foto/fundo da arte-mae. Stories precisam variar imagem/background/crop/cena/iluminacao entre os 3 frames, mantendo campanha, marca, fonte, paleta e linguagem.
- Toda execucao concluida termina com:

```bash
python3 "$SOCIAL_HOME/scripts/desdobrar.py" presentation-pdf "<pasta>"
```

A saida final fica em `<pasta>/desdobramento/`; a pasta amigavel para o usuario fica em `<pasta>/desdobramento/output/`.
