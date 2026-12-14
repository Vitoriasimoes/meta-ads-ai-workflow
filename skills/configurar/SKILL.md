---
name: configurar
description: Configura o computador para criar anúncios Meta com IA (fluxo VS Marketing) — verifica as conexões com fal.ai e Paper, cria a pasta de trabalho com a estrutura Marcas/, e explica cada passo em linguagem simples. Use na primeira vez, ou quando a pessoa disser "configurar", "setup", "instalar", "começar", "não está funcionando".
---

# Configurar o fluxo de anúncios (primeira vez)

Você está ajudando uma pessoa **que não é técnica**. Fale sempre no idioma em que ela escreveu, com frases curtas, sem jargão. Uma etapa por vez: explique o que vai fazer, faça, diga o que aconteceu.

## Regras de segurança (não negociáveis)

1. **Só crie coisas dentro da pasta de trabalho** (a pasta aberta nesta sessão). Nunca escreva fora dela, nunca mexa em pastas do sistema, nunca altere configurações do computador.
2. **Nunca apague nem sobrescreva** arquivos existentes. Antes de criar um arquivo, verifique se ele já existe; se existir, deixe como está e avise.
3. **Nunca peça, guarde ou digite senhas, chaves de API ou dados de cartão.** O fal.ai e o Paper são conectados pela própria pessoa, com login no navegador ou no aplicativo.
4. **Nunca baixe nem execute programas.** Instalar aplicativos (Claude, Paper) e fontes é a pessoa quem faz, com o passo a passo abaixo.
5. **Não comece nada que custe dinheiro** nesta skill. Gerar imagens só acontece na skill `anuncio-meta`, com confirmação de custo.

## Passo 1 — Pasta de trabalho

Veja qual é a pasta aberta nesta sessão.
- Se for uma pasta de sistema, a pasta pessoal inteira ou a Área de Trabalho cheia de arquivos, recomende criar/abrir uma pasta dedicada (ex.: `Documentos/Anuncios`) e explique como trocar de pasta no aplicativo do Claude. Espere a pessoa trocar antes de continuar.
- Se já for uma pasta dedicada (vazia ou com `Marcas/`), siga.

## Passo 2 — Estrutura de pastas

Crie, **só o que ainda não existir**:

```
Marcas/
  LEIA-ME.txt      ← explica cada pasta em 5 linhas, no idioma da pessoa
```

As pastas de cada marca são criadas pela skill `nova-marca`. Mostre a estrutura criada.

## Passo 3 — Conexões

Teste se as ferramentas estão disponíveis (procure ferramentas com "fal" e "Paper" no nome; use a busca de ferramentas se estiverem adiadas). Não gere nada, só verifique.

**fal.ai (cria as imagens)** — este plugin já traz a conexão `fal`.
- Se as ferramentas do fal responderem: ✅.
- Se pedir login: diga para clicar no aviso de conexão/autenticação do fal e entrar com a conta dela no navegador. No terminal do Claude Code, o caminho é o comando `/mcp` → `fal` → Authenticate.
- Sem conta: criar em https://fal.ai e adicionar créditos (US$ 5 rendem ~30 imagens). Explique que é pré-pago, sem assinatura.

**Paper (coloca o texto e exporta a arte)**
- Se as ferramentas do Paper responderem: ✅ (se disser "nenhum arquivo aberto", peça para abrir qualquer arquivo no Paper).
- Se não houver ferramentas do Paper: passo a passo
  1. Baixar e instalar o Paper Desktop em https://paper.design (Windows ou Mac).
  2. Abrir o Paper, criar conta grátis, abrir um arquivo.
  3. No Paper, abrir o painel **MCP** e clicar em **Add to Claude**.
  4. Fechar e abrir o Claude de novo.

## Passo 4 — Resumo

Termine com uma lista curta:
- ✅/⚠️ Pasta de trabalho
- ✅/⚠️ fal.ai conectado e com créditos (se souber)
- ✅/⚠️ Paper conectado
- Próximo passo: "Agora vamos cadastrar sua marca — é só escrever **nova marca**." (skill `nova-marca`)

Se algo ficou ⚠️, diga exatamente o que a pessoa precisa clicar, e pare.
