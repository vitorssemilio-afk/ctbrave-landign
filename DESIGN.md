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

<!-- impeccable:design-map -->
Name: CT Brave
Colors: primary: accent #ff6b10; neutral: bg #0b0b0d; primary-hover: accent-2 #ffab40; neutral: surface #18181b; neutral: surface-2 #222226; neutral: fg #f4f3ef; neutral: muted #aaa9a6
Fonts: Anton (display, headline); Inter (body, label)
Spacing: sm 8px, md 16px, lg 20px, section 3.6rem
Radius: sm 4px, md 6px, pill 999px, media 16px
North Star: "O Touro na Garagem"
Rules:
- The Signal Rarity Rule. O laranja de sinalização nunca ocupa uma área contínua maior que um botão ou um número de estatística.
- The One Display Rule. Anton aparece só em `h1`, `h2`, `h3`, no logotipo e no número de estatística — nunca em corpo de texto, nunca em botão.
- The Flat Card Rule. Nenhum card de conteúdo (passo, benefício, horário, chip) leva sombra.
Elevation:
- Media Float: 0 30px 60px rgba(0,0,0,.55), 0 0 0 1px var(--line)
- Accent Float: 0 20px 40px rgba(0,0,0,.5)
Don't:
- Don't introduzir uma segunda cor de acento (azul, roxo, verde) — o sistema depende de ter só um acento pra ele significar "ação".
- Don't usar radius pill fora de chip de benefício e do botão fixo mobile; botão de conteúdo é sempre reto.
- Don't preencher uma lacuna de dado real (endereço, horário, condição de benefício, depoimento) com informação inventada — a página já tem um padrão visual pra "isso ainda não foi confirmado".
- Don't trocar o placeholder ilustrado por uma foto fotorrealista de pessoa fictícia posando como aluno do box.
Do:
- Do manter o laranja de sinalização restrito a CTA, números de destaque e bordas de atenção — nunca como cor de fundo de bloco.
- Do usar Anton/Oswald só em heading, logotipo e número de estatística; todo o resto do texto fica em Inter.
- Do marcar com clareza (borda tracejada, nota lateral em laranja, tag "Imagem ilustrativa") qualquer dado de negócio ou foto que ainda não foi confirmado/enviado pelo CT BRAVE.
- Do manter cards de conteúdo totalmente planos (sem sombra); reservar sombra pra mídia real (vídeo, foto) que precisa parecer um objeto flutuando sobre o fundo.
- Do manter o contorno de foco visível (`:focus-visible`) em todo elemento interativo.
Full: .impeccable/design-full.md (read a section when you need its detail)
