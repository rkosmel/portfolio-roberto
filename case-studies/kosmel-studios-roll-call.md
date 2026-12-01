# Kosmel Studios — ROLL CALL (jogo em desenvolvimento)

## Contexto
- A Kosmel Studios é um estúdio independente de jogos, de duas pessoas, no Brasil. Fundei o estúdio em julho de 2026.
- O ROLL CALL é o primeiro jogo do estúdio: terror psicológico em primeira pessoa, feito em Unity e C#, em desenvolvimento para PC.
- Premissa pública: "Um emprego temporário numa escola afastada. Você dá aula, corrige provas e faz a chamada. Mais um dia de aula. Ou pelo menos deveria ser."
- Site: https://kosmelstudios.com · Instagram: https://www.instagram.com/kosmelstudios/

## Meu papel
- Fundador do estúdio.
- Programação, design e produção do ROLL CALL.
- Colaboração: estúdio de duas pessoas.

## Stack
- Engine e linguagem: Unity e C#
- Testes: automatizados em EditMode, com NUnit
- Gestão: Azure DevOps (épicos, features, histórias e tarefas)
- Site do estúdio: Astro, em português e inglês

## Arquitetura (alto nível)
- Jogo para PC feito em Unity, com o código em C#.
- Testes automatizados em EditMode (NUnit), que rodam no editor da Unity sem entrar em Play Mode.
- O código do jogo é privado; este case study cobre o contexto público e o processo.

## Desafios e decisões
- Processo de time num estúdio de duas pessoas: backlog no Azure DevOps com épicos, features, histórias e tarefas, para manter o escopo visível e saber o que vem a seguir.
- Decisões de design documentadas, perto de 150 registradas até aqui, para que uma mudança parta do que já foi decidido e do porquê.
- Mais de 2 mil testes automatizados em EditMode (NUnit), para mudar o jogo com segurança sem depender só de testar jogando.
- Cenas montadas por código: uma janela de editor em C# constrói e liga a escola (salas, luzes, sons e eventos), para que cada ajuste seja refeito com um clique, e não à mão.
- Áudio tratado por script: os sons são cortados, normalizados e conferidos com Python e ffmpeg, e a licença de cada um fica registrada.

## Resultados
- ROLL CALL em desenvolvimento para PC.
- Site do estúdio em kosmelstudios.com, em português e inglês, e perfil no Instagram (@kosmelstudios).

## Lições / O que eu melhoraria
- Backlog, decisões documentadas e testes automatizados também funcionam num estúdio de duas pessoas.
- Registrar o porquê de cada decisão evita rediscutir o que já foi resolvido.
- Testes automatizados deixam mais seguro mudar o que já funciona.
