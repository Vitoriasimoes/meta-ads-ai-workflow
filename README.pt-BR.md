# Anúncios Meta com IA — VS Marketing

Plugin do Claude que transforma um anúncio que você admira em um anúncio da **sua** marca, pronto para Instagram e Facebook.

## Como usar (3 frases)

1. **configurar**: prepara a pasta de trabalho e confere se o fal.ai e o Paper estão conectados.
2. **nova marca**: cadastra a marca (cores, fontes, logo, tom de voz, produtos) e cria uma skill só dela.
3. **anúncio**: mande objetivo, produto, oferta e uma imagem de referência. O Claude cria a imagem, aplica os textos e salva a arte.

Escreva em qualquer idioma: o Claude responde no mesmo.

## Antes de começar

- Claude para computador (plano Pro ou superior): https://claude.ai/download
- Conta no fal.ai com créditos (US$ 5 rendem cerca de 30 imagens): https://fal.ai
- Paper Desktop: https://paper.design. No Paper, abra o painel MCP e clique em **Add to Claude**.

## Segurança

- O plugin só contém instruções de texto (skills). Não traz programas, scripts nem hooks, e não executa nada no seu computador por conta própria.
- Cria e edita arquivos **apenas** dentro da pasta de trabalho que você abrir no Claude (`Marcas/…` e `.claude/skills/marca-…`). Nunca apaga nem sobrescreve arquivos.
- Nunca pede senhas, chaves de API ou dados de cartão. O fal.ai é conectado com login no navegador, e o Paper pelo botão do próprio aplicativo.
- Antes de gerar imagens, mostra o custo estimado e espera sua confirmação.
- Envia ao fal.ai só as imagens do anúncio em produção (referência e produto).
- Conexão incluída: `fal` → `https://mcp.fal.ai/mcp-relay` (servidor oficial do fal.ai).

## Estrutura criada

```
Sua pasta de trabalho/
├─ .claude/skills/marca-<nome>/SKILL.md   ← skill da marca
└─ Marcas/<Marca>/
   ├─ brand.md
   ├─ produtos/ logo/ fontes/ referencias/
   └─ anuncios/<data>_<campanha>/   ← briefing, layout, copy, bases e artes finais
```

## Dúvidas comuns

- **"Sem créditos" / "out of credits"**: adicione créditos no fal.ai e diga "pode continuar".
- **A fonte da marca não aparece**: instale a fonte (dois cliques → Instalar) e reinicie o Paper.
- **"Paper não está aberto"**: abra o Paper e qualquer arquivo dentro dele.
- **Letras estranhas no rótulo**: peça outra variação ou peça para usar a foto real do produto.

Feito pela VS Marketing.
