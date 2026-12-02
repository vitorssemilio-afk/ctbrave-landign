# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Primary: pessoas que descobrem o CT BRAVE pelo Instagram (@ctbrave26) e nunca treinaram CrossFit, decidindo se marcam uma aula experimental. Precisam sentir que serão recebidas sem intimidação e que o treino se adapta ao nível delas.

Secundário: atletas com experiência em CrossFit avaliando trocar de box, atraídos pela comunidade, pelos eventos e pela estrutura.

## Product Purpose

Landing page de conversão: transformar visita (majoritariamente vinda do Instagram) em conversa no WhatsApp pra agendar a primeira aula experimental no CT BRAVE.

Status atual: protótipo preparado pra apresentar ao CT BRAVE — ainda não é um site aprovado pelo box.

## Positioning

Dois pilares que um concorrente genérico não copia com a mesma credibilidade:
1. Acolhimento real de iniciante — recepção, explicação do básico e adaptação do treino pro nível de quem chega, sem letreiro de "CrossFit é só pra atleta".
2. Comunidade viva, não decorativa — treino coletivo na praia e treinos temáticos (Halloween, Dia das Mulheres, Outubro Rosa, Novembro Azul), como o Treinão Meia Maluca (uma dinâmica pontual, não um tipo de treino nem um evento fixo) — não só o treino dentro do box.

## Operating Context

- Canal de descoberta: Instagram (@ctbrave26, ~2,3 mil seguidores — número confirmado por Vitor, aluno que treina no CT BRAVE).
- Conversão: WhatsApp oficial confirmado, número 5598985267366 — confirmado pela mesma fonte (Vitor), ainda não por um contato oficial da administração do box.
- Prazo de resposta no WhatsApp: até 1 hora, dentro do horário de funcionamento (confirmado).
- Fluxo de primeira aula: contato → equipe mostra horários disponíveis → aula confirmada → aluno aparece no box.
- Endereço confirmado: Rua Cem, 09 - Lot. Sitio Saramanta - Cohatrac, São José de Ribamar - MA, 65110-000. Link de mapa confirmado: https://maps.app.goo.gl/2nWqkN4T7LnbWPND9.
- Grade semanal de horários confirmada; vive na seção `#horarios` do `index.html` (fonte única — não duplicar os horários aqui).
- Tipos de treino oferecidos: CrossFit, LPO (levantamento de peso olímpico), Endurance, Performance, Maromba e Super WOD aos sábados às 16h.
- Aceita benefícios corporativos de academia: TotalPass, Gympass, Wellhub — quem já tem um desses pode fazer as aulas no CT BRAVE sem pagar mensalidade.

## Capabilities and Constraints

- Página estática de uma página só (`index.html` + `assets/`), sem backend. Hospedada/servida como Artifact.
- Botões de contato apontam pra `wa.me/5598985267366` (`CONFIG.whatsappNumber` no script do próprio `index.html`); se esse valor ficar vazio de novo, os CTAs caem no Instagram automaticamente e a página avisa isso ao visitante.
- Em aberto, não confirmado pela equipe ainda: confirmação com o dono do box das frases de descrição de cada tipo de treino (CrossFit, LPO, Endurance, Performance, Maromba, Super WOD), política de recepção/acompanhamento de iniciante, o que levar na primeira aula.
- Essas lacunas não devem ser inventadas: a página já trata isso com placeholders/CTAs provisórios em vez de dados fictícios.

## Brand Commitments

- Nome: CT BRAVE. Assinatura: "Valentia | Coragem | Bravura".
- Paleta: preto/grafite como base, laranja como cor de ação/destaque, branco pro texto.
- Mascote: touro musculoso laranja e preto vestindo uniforme "CT BRAVE", usado em renders de marca (kettlebell, barra fixa, salto na caixa, levantamento terra, pose sorrindo) e em dois vídeos curtos de ação (salto na caixa, levantamento terra), todos em `assets/`.
- Instagram oficial: @ctbrave26.
- Aceita TotalPass, Gympass e Wellhub: quem já tem um desses pode fazer as aulas no CT BRAVE sem pagar mensalidade (confirmado).

## Evidence on Hand

- Fotos reais do espaço (rack, cordas, anilhas) em `assets/box-rack-1.jpg`, `assets/box-rack-2.jpg`, `assets/box-weights.jpg`.
- Renders de marca do mascote e dois vídeos curtos de ação em `assets/mascot-*.webp` e `assets/video-*.mp4`.
- Sem fotos autorizadas por enquanto (confirmado): nenhuma foto real da turma treinando, do treino na praia ou dos treinos temáticos foi fornecida. A seção "A comunidade Brave" (`#comunidade`) segue só com texto e a lista dos tipos de treino, sem foto nem ilustração de pessoa nenhuma, enquanto isso não muda — isso não deve virar foto realista de gente fictícia fingindo ser aluno.
- Sem testemunho, caso de sucesso, número de resultado ou depoimento real fornecido; nenhum deve ser inventado.
- Descrição de uma frase por tipo de treino já redigida e publicada na seção `#comunidade` do `index.html`, a partir de definições gerais de Endurance, Performance e Maromba e do significado padrão de CrossFit e LPO — ainda não confirmada pelo dono do box; precisa de validação na apresentação do protótipo.

## Product Principles

1. Todo CTA leva a uma conversa real (WhatsApp primeiro, Instagram como provisório) — nunca a um beco sem saída ou a um canal que finge ser outro.
2. Fato de negócio não confirmado (hoje: confirmação das frases de descrição de cada tipo de treino com o dono do box, política de recepção de iniciante, o que levar na primeira aula) fica como placeholder transparente, nunca como dado inventado apresentado como real.
3. O design acolhe quem nunca treinou sem parecer amador pra quem já treina — precisão visual, não intimidação nem informalidade excessiva.
4. Prova social é evidência real (foto do espaço, registro de evento) — nunca decoração fabricada; onde falta prova real, o placeholder diz isso com clareza.
