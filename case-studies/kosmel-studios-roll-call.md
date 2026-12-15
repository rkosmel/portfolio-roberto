# Kosmel Studios — ROLL CALL (jogo em desenvolvimento)

## Contexto
- A Kosmel Studios é um estúdio independente de jogos, de duas pessoas, no Brasil. Fundei o estúdio em julho de 2026.
- O ROLL CALL é o primeiro jogo do estúdio: terror psicológico em primeira pessoa, feito em Unity e C#, em desenvolvimento para PC.
- Premissa pública: "Um emprego temporário numa escola afastada. Você dá aula, corrige provas e faz a chamada. Mais um dia de aula. Ou pelo menos deveria ser."
- O desafio do processo é manter o escopo visível e mudar o jogo com segurança.
- O código é privado. Este case study cobre o contexto público e o processo.
- Site: https://kosmelstudios.com · Instagram: https://www.instagram.com/kosmelstudios/

## Meu papel
- Fundador do estúdio. Faço a programação, o design e a produção do ROLL CALL, usando IA como ferramenta no desenvolvimento.
- Decisões de processo: o backlog no Azure DevOps, o registro das decisões de design, os testes automatizados e as cenas montadas por código.
- Colaboração: estúdio de duas pessoas.

## Stack
- Engine e linguagem: Unity e C#
- Testes: NUnit, em EditMode, e uma ferramenta que joga o jogo sozinha, em Play Mode
- Áudio: scripts em Python, com ffmpeg
- Gestão: Azure DevOps (épicos, features, histórias e tarefas)
- Site do estúdio: Astro, em português e inglês

## Arquitetura (alto nível)
- Jogo para PC feito em Unity, com o código em C#.
- Uma janela de editor, também em C#, monta as cenas da escola.
- A verificação automática tem duas partes: os testes em EditMode, que rodam no editor da Unity sem entrar em Play Mode, e a ferramenta que joga o jogo em Play Mode.

## Desafios e decisões
- **Processo de time, mesmo num estúdio pequeno.** O escopo precisa ficar visível, e é preciso saber o que vem a seguir. Para isso, o backlog fica no Azure DevOps, em épicos, features, histórias e tarefas.
- **Decisões de design registradas com o porquê.** Quando algo precisa mudar, a mudança parte do que já foi decidido e do motivo. Já são mais de 170 decisões no registro.
- **Testes automatizados para mudar o jogo com segurança.** Sem eles, cada mudança dependeria só de testar jogando. São mais de 3.300 testes em EditMode, com NUnit.
- **Uma ferramenta que joga o jogo sozinha.** Os testes em EditMode rodam com o jogo parado. A ferramenta entra em Play Mode, joga sem ninguém no controle e mede as travadas.
- **Cenas montadas por código.** Cada ajuste precisa ser refeito com um clique, e não à mão. Uma janela de editor em C# constrói e liga a escola: salas, luzes, sons e eventos.
- **Som tratado por script.** Os sons são cortados, normalizados e conferidos com Python e ffmpeg, e a licença de cada um fica registrada.

## Resultados
- ROLL CALL em desenvolvimento para PC.
- Em dezembro de 2026: mais de 170 decisões registradas e mais de 3.300 testes automatizados.
- Site do estúdio em kosmelstudios.com, em português e inglês, e perfil no Instagram (@kosmelstudios).

## Lições / O que eu melhoraria
- Backlog, decisões documentadas e testes automatizados também funcionam num estúdio pequeno.
- Registrar o porquê de cada decisão evita discutir de novo o que já foi resolvido.
