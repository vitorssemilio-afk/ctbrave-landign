---
name: CT Brave
description: Landing page de conversão para um box de CrossFit, acolhedora pra quem nunca treinou e crível pra quem já treina
colors:
  bg: "#0b0b0d"
  surface: "#18181b"
  surface-2: "#222226"
  fg: "#f4f3ef"
  muted: "#aaa9a6"
  accent: "#ff6b10"
  accent-2: "#ffab40"
  line: "rgba(244,243,239,.1)"
typography:
  display:
    fontFamily: "Anton, Oswald, Inter, system-ui, sans-serif"
    fontSize: "clamp(2.1rem, 7vw, 3.4rem)"
    fontWeight: 400
    lineHeight: 1.03
    letterSpacing: "0.01em"
  headline:
    fontFamily: "Anton, Oswald, Inter, system-ui, sans-serif"
    fontSize: "clamp(1.6rem, 4.5vw, 2.3rem)"
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: "0.01em"
  body:
    fontFamily: "Inter, system-ui, -apple-system, sans-serif"
    fontSize: "1.08rem"
    fontWeight: 400
    lineHeight: 1.55
  label:
    fontFamily: "Inter, system-ui, sans-serif"
    fontSize: "0.72rem"
    fontWeight: 600
    letterSpacing: "0.18em"
rounded:
  sm: "4px"
  md: "6px"
  pill: "999px"
  media: "16px"
spacing:
  sm: "8px"
  md: "16px"
  lg: "20px"
  section: "3.6rem"
components:
  button-primary:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.bg}"
    rounded: "{rounded.sm}"
    padding: ".95rem 1.6rem"
  button-primary-hover:
    backgroundColor: "{colors.accent-2}"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.fg}"
    rounded: "{rounded.sm}"
    padding: ".95rem 1.6rem"
  button-ghost-hover:
    backgroundColor: "transparent"
  card-surface:
    backgroundColor: "{colors.surface-2}"
    rounded: "{rounded.md}"
    padding: "1.7rem"
  chip-benefit:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.fg}"
    rounded: "{rounded.pill}"
    padding: ".5rem 1rem"
---

# Design System: CT Brave

## Overview

**Creative North Star: "O Touro na Garagem"**

CT BRAVE é construído como uma garagem de treino, não uma vitrine fitness polida: fundo quase preto, superfícies planas em grafite, tipografia condensada em caixa alta gritando como placar de ginásio, e um único laranja de sinalização que aparece só onde existe uma decisão a tomar. Não é um sistema decorado — é um sistema que deixa o conteúdo real (rack, anilhas, vídeo do mascote treinando) fazer o trabalho visual, e usa a estrutura só para dar ritmo e deixar aquele conteúdo respirar.

A superfície é honesta sobre o que ainda não tem: onde falta informação confirmada pela equipe (endereço, horários, condições de benefício), o design não finge — usa caixas com borda tracejada ou nota lateral com borda viva em laranja, nunca texto solto se passando por dado real. O mesmo raciocínio vale pros espaços de "comunidade" sem fotos reais ainda: ilustração de marca com tag explícita "Imagem ilustrativa", nunca uma foto tentando parecer real.

Rejeição visual confirmada: nada de gradientes decorativos "fitness genérico" (roxo/azul neon, holofotes de academia de rede), nada de ícone de estoque, nada de foto de pessoa fabricada posando como aluno.

**Key Characteristics:**
- Fundo quase-preto (#0b0b0d) com superfícies em dois tons de grafite, sem camadas de branco
- Laranja de sinalização usado com raridade deliberada: CTA, números de destaque, bordas de atenção
- Tipografia display condensada e em caixa alta (Anton/Oswald) só em headings; corpo de texto em Inter, humano e legível
- Cantos retos a quase-retos (4–6px), nunca pill exceto em chips e botão mobile fixo
- Cards planos sem sombra; a única sombra real do sistema carrega mídia (vídeo/imagem) flutuante, nunca um cartão de texto
- Placeholder é honesto: toda lacuna de dado real (endereço, horário, foto de evento) é marcada como tal, nunca preenchida com invenção

## Colors

A paleta é deliberadamente curta: um preto quase puro, dois tons de grafite pra superfície, um branco quebrado pra texto, e um único acento que funciona como luz de sinalização, não como decoração.

### Primary
- **Laranja Sinalizador** (`#ff6b10`): a única cor que convida à ação. Aparece em botões primários, no "CT" do logotipo, nos números de destaque do hero, na barra do eyebrow e nas bordas de atenção (nota de primeira aula, dot dos cards de horário). Nunca cobre uma área grande — é ponto, não bloco.
- **Laranja Sinalizador — Hover** (`#ffab40`, token `accent-2`): usado em hover/active do botão primário e em texto secundário com destaque (eyebrow, link do Instagram no rodapé, stat secundário). Funciona como a versão "mais clara, mais quente" do sinalizador, nunca como uma segunda cor independente.

### Neutral
- **Preto Garagem** (`#0b0b0d`, token `bg`): fundo base de toda a página e do header fixo.
- **Grafite Superfície** (`#18181b`, token `surface`): faixa de seção alternada (`section.alt`) e fundo do CTA final, pra criar ritmo entre blocos sem introduzir uma segunda cor de fundo.
- **Grafite Cartão** (`#222226`, token `surface-2`): fundo de todo componente em caixa — card de passo, card de benefício, card de horário, chip, placeholder de mídia antes de carregar.
- **Branco Quebrado** (`#f4f3ef`, token `fg`): toda a tipografia principal, nunca um branco puro.
- **Cinza Neutro** (`#aaa9a6`, token `muted`): texto de apoio — parágrafos de corpo, legendas, labels de estatística.
- **Linha Fantasma** (`rgba(244,243,239,.1)`, token `line`): todo divisor, borda de card e borda do header — nunca uma borda sólida opaca.

### Named Rules
**The Signal Rarity Rule.** O laranja de sinalização nunca ocupa uma área contínua maior que um botão ou um número de estatística. Se o olho encontra laranja em mais de ~10% de uma tela, é motivo pra revisar, não pra celebrar "mais marca".

## Typography

**Display Font:** Anton (com fallback Oswald, Inter, system-ui, sans-serif)
**Body Font:** Inter (com fallback system-ui, -apple-system, sans-serif)

**Character:** Anton grita em caixa alta, condensado, peso único — é a voz do placar e do grito de "vamos!". Inter carrega toda a explicação de verdade, sem drama, pra quem está decidindo se manda mensagem.

### Hierarchy
- **Display** (peso 400, `clamp(2.1rem, 7vw, 3.4rem)`, line-height 1.03): título do hero, a única vez que o texto domina a tela.
- **Headline** (peso 400, `clamp(1.6rem, 4.5vw, 2.3rem)`, line-height ~1.1): `h2` de cada seção — sempre caixa alta, sempre curto.
- **Title** (peso 400, `1.05–1.1rem`, caixa normal): `h3` de card (passo, horário) — único heading que não grita, porque está dentro de um bloco de conteúdo denso.
- **Body** (peso 400, `1rem–1.08rem`, line-height 1.55, máx. ~46–60ch): parágrafo de lead e de seção.
- **Label** (peso 600–700, `0.72–0.85rem`, letter-spacing 0.04–0.18em, caixa alta no eyebrow): eyebrow, stat-label, chip de benefício, tag "Imagem ilustrativa".

### Named Rules
**The One Display Rule.** Anton aparece só em `h1`, `h2`, `h3`, no logotipo e no número de estatística — nunca em corpo de texto, nunca em botão. Botão usa Inter em peso 700, pra não competir com o grito do heading.

## Layout

A página é um empilhamento vertical de seções de largura total (`max-width:1120px`, padding lateral de 20px com `env(safe-area-inset)`), alternando fundo preto e grafite (`section` / `section.alt`) pra marcar onde um bloco de conteúdo termina. Ritmo vertical constante de `padding-block:3.6rem` por seção.

O hero e a seção "Primeira vez no box" usam um padrão de cabeçalho flexível: texto + elemento visual lado a lado a partir de 860px, empilhados abaixo disso — texto sempre vem primeiro no DOM e na leitura mobile. Grids de conteúdo (steps, benefícios, horários, espaço, comunidade) vão de 2–3 colunas no desktop pra 1–2 no mobile, sempre no breakpoint 620–860px.

O botão de agendamento fica fixo no rodapé só em telas até 859px (`sticky-cta`), com gradiente de recorte pra não cortar o conteúdo abaixo dele — `body` ganha `padding-bottom:72px` só nessa faixa pra o conteúdo nunca ficar embaixo do botão.

## Elevation & Depth

O sistema é essencialmente plano: cards, chips e seções não usam sombra — a separação vem de mudança de tom de fundo (`bg` → `surface` → `surface-2`) e de bordas finas e translúcidas (`var(--line)`), nunca de `box-shadow`. A única exceção é mídia que "flutua" sobre o fundo: o frame de vídeo do hero e a imagem do mascote sorridente levam uma sombra de contato pesada e difusa, porque ali a intenção é destacar o objeto físico (vídeo, foto), não um cartão de UI.

### Shadow Vocabulary
- **Media Float** (`box-shadow: 0 30px 60px rgba(0,0,0,.55), 0 0 0 1px var(--line)`): usada só no frame de vídeo do hero, pra separá-lo do fundo gradiente como se fosse um objeto físico apoiado na cena.
- **Accent Float** (`box-shadow: 0 20px 40px rgba(0,0,0,.5)`): usada só na imagem do mascote sorrindo na seção "Primeira vez no box" — mesma lógica, peso menor porque a imagem é menor.

### Named Rules
**The Flat Card Rule.** Nenhum card de conteúdo (passo, benefício, horário, chip) leva sombra. Profundidade é reservada pra mídia real (foto, vídeo) que a página está exibindo, nunca pra um invólucro de informação.

## Shapes

Cantos quase retos: 4px nos botões e no grid de "nosso espaço", 6px nos cards e nas seções com conteúdo (passo, benefício, horário, card de comunidade), 10px nas imagens/vídeos do mascote e 16px no frame de vídeo do hero — o raio cresce levemente conforme o elemento é mais "objeto de mídia" e menos "bloco de UI". Pill (999px) é reservado estritamente para chips de benefício e para o botão de CTA fixo mobile, nunca para um botão de conteúdo normal. Bordas são sempre de 1px e translúcidas (`var(--line)`), exceto a borda esquerda de 3px sólida em laranja que marca uma nota de atenção/pendência.

## Components

### Buttons
- **Shape:** reto (radius 4px — `--radius-sm`), nunca pill.
- **Primary:** fundo laranja sinalizador (`#ff6b10`), texto quase-preto (`#0b0b0d`), peso 700, padding `.95rem 1.6rem`. É o único botão com fundo sólido — reservado pra ação de conversão (agendar, consultar benefício/horário).
- **Ghost:** fundo transparente, texto branco-quebrado, borda de 2px na cor `--line`; usado pra ação secundária ("Conhecer o box", "Traçar rota") — nunca disputa atenção com o primário.
- **Hover / Focus:** primário clareia pra `accent-2` no hover; todo botão sobe 1px (`translateY(-1px)`) no hover e encolhe levemente (`scale(.97)`) no active. Foco visível é obrigatório: contorno de 2px em `accent-2` com 2px de offset — nunca removido.
- **Small variant:** `.btn-sm` reduz padding e fonte pro header e pros cards de horário, mantendo a mesma hierarquia primary/ghost.

### Chips
- **Style:** fundo `surface`, texto branco-quebrado, peso 700, borda de 1px em `--line`, radius pill — usado só pra nomear benefícios corporativos (TotalPass, Gympass, Wellhub) lado a lado.

### Cards / Containers
- **Corner Style:** 6px (radius md).
- **Background:** `surface-2`, sempre sobre fundo `bg` ou `surface` — nunca `surface-2` sobre `surface-2`.
- **Shadow Strategy:** nenhuma (ver Elevation & Depth — Flat Card Rule).
- **Border:** 1px, `var(--line)`.
- **Internal Padding:** 1.6–1.8rem.

### Navigation
- Header fixo (`position:sticky`) com fundo preto semitransparente e `backdrop-filter:blur(8px)`, borda inferior de 1px em `--line`. Logotipo bicolor (CT em laranja, Brave em branco). CTA ghost de navegação desaparece abaixo de 640px, deixando só o CTA primário — nunca os dois brigando por espaço numa tela estreita.

### Placeholder Ilustrado (componente de marca)
Gradiente radial em tons de laranja sobre grafite escuro, com um ícone SVG simples em laranja/âmbar, tag "Imagem ilustrativa" em caixa alta e uma frase explicando o que falta. Usado exclusivamente onde uma foto real de evento/comunidade ainda não foi enviada pelo CT BRAVE — nunca como estilo decorativo geral, e nunca substituído por uma foto de pessoa fabricada.

## Do's and Don'ts

### Do:
- **Do** manter o laranja de sinalização restrito a CTA, números de destaque e bordas de atenção — nunca como cor de fundo de bloco.
- **Do** usar Anton/Oswald só em heading, logotipo e número de estatística; todo o resto do texto fica em Inter.
- **Do** marcar com clareza (borda tracejada, nota lateral em laranja, tag "Imagem ilustrativa") qualquer dado de negócio ou foto que ainda não foi confirmado/enviado pelo CT BRAVE.
- **Do** manter cards de conteúdo totalmente planos (sem sombra); reservar sombra pra mídia real (vídeo, foto) que precisa parecer um objeto flutuando sobre o fundo.
- **Do** manter o contorno de foco visível (`:focus-visible`) em todo elemento interativo.

### Don't:
- **Don't** introduzir uma segunda cor de acento (azul, roxo, verde) — o sistema depende de ter só um acento pra ele significar "ação".
- **Don't** usar radius pill fora de chip de benefício e do botão fixo mobile; botão de conteúdo é sempre reto.
- **Don't** preencher uma lacuna de dado real (endereço, horário, condição de benefício, depoimento) com informação inventada — a página já tem um padrão visual pra "isso ainda não foi confirmado".
- **Don't** trocar o placeholder ilustrado por uma foto fotorrealista de pessoa fictícia posando como aluno do box.
