# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Primary: pessoas que descobrem o CT BRAVE pelo Instagram (@ctbrave26) e nunca treinaram CrossFit, decidindo se marcam uma aula experimental. Precisam sentir que serão recebidas sem intimidação e que o treino se adapta ao nível delas.

Secundário: atletas com experiência em CrossFit avaliando trocar de box, atraídos pela comunidade, pelos eventos e pela estrutura.

## Product Purpose

Landing page de conversão: transformar visita (majoritariamente vinda do Instagram) em conversa no WhatsApp (ou Instagram, enquanto o WhatsApp não está confirmado) pra agendar a primeira aula experimental no CT BRAVE.

## Positioning

Dois pilares que um concorrente genérico não copia com a mesma credibilidade:
1. Acolhimento real de iniciante — recepção, explicação do básico e adaptação do treino pro nível de quem chega, sem letreiro de "CrossFit é só pra atleta".
2. Comunidade viva, não decorativa — eventos recorrentes documentados (Treinão Meia Maluca, treino coletivo na praia), não só o treino dentro do box.

## Operating Context

- Canal de descoberta: Instagram (@ctbrave26, ~2,3 mil seguidores).
- Conversão: WhatsApp (preferencial) ou Instagram (enquanto o número de WhatsApp não é confirmado).
- Fluxo de primeira aula: contato → equipe mostra horários disponíveis → aula confirmada → aluno aparece no box.
- Aceita benefícios corporativos de academia: TotalPass, Gympass, Wellhub (condições vigentes ainda não confirmadas pela equipe).

## Capabilities and Constraints

- Página estática de uma página só (`index.html` + `assets/`), sem backend. Hospedada/servida como Artifact.
- Botões de contato apontam pra `wa.me` quando `CONFIG.whatsappNumber` (no script do próprio `index.html`) estiver preenchido; enquanto estiver vazio, caem no Instagram automaticamente e a página avisa isso ao visitante.
- Em aberto, não confirmado pela equipe ainda: número de WhatsApp, endereço físico, link de mapa, grade completa de horários, condições exatas de cada benefício (TotalPass/Gympass/Wellhub), política de recepção/acompanhamento de iniciante, o que levar na primeira aula.
- Essas lacunas não devem ser inventadas: a página já trata isso com placeholders/CTAs provisórios em vez de dados fictícios.

## Brand Commitments

- Nome: CT BRAVE. Assinatura: "Valentia | Coragem | Bravura".
- Paleta: preto/grafite como base, laranja como cor de ação/destaque, branco pro texto.
- Mascote: touro musculoso laranja e preto vestindo uniforme "CT BRAVE", usado em renders de marca (kettlebell, barra fixa, salto na caixa, levantamento terra, pose sorrindo) e em dois vídeos curtos de ação (salto na caixa, levantamento terra), todos em `assets/`.
- Instagram oficial: @ctbrave26.
- Aceita TotalPass, Gympass e Wellhub (nomes confirmados pela bio do Instagram; condições de uso ainda pendentes de confirmação).

## Evidence on Hand

- Fotos reais do espaço (rack, cordas, anilhas) em `assets/box-rack-1.jpg`, `assets/box-rack-2.jpg`, `assets/box-weights.jpg`.
- Renders de marca do mascote e dois vídeos curtos de ação em `assets/mascot-*.webp` e `assets/video-*.mp4`.
- Ausência confirmada: nenhuma foto real da turma treinando, do treino na praia ou do Treinão Meia Maluca foi fornecida ainda. A seção "A comunidade Brave" usa placeholders ilustrados (SVG de marca, não fotos de pessoas reais ou geradas) até o CT BRAVE enviar fotos autorizadas — isso não deve virar foto realista de gente fictícia fingindo ser aluno.
- Sem testemunho, caso de sucesso, número de resultado ou depoimento real fornecido; nenhum deve ser inventado.

## Product Principles

1. Todo CTA leva a uma conversa real (WhatsApp primeiro, Instagram como provisório) — nunca a um beco sem saída ou a um canal que finge ser outro.
2. Fato de negócio não confirmado (telefone, endereço, horário, condição de benefício) fica como placeholder transparente, nunca como dado inventado apresentado como real.
3. O design acolhe quem nunca treinou sem parecer amador pra quem já treina — precisão visual, não intimidação nem informalidade excessiva.
4. Prova social é evidência real (foto do espaço, registro de evento) — nunca decoração fabricada; onde falta prova real, o placeholder diz isso com clareza.
