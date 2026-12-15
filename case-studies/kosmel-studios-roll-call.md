# Kosmel Studios — ROLL CALL (jogo em desenvolvimento)

## Contexto
- A Kosmel Studios é um estúdio independente de jogos, de duas pessoas, no Brasil. Fundei o estúdio em julho de 2026.
- O ROLL CALL é o primeiro jogo do estúdio: terror psicológico em primeira pessoa, feito em Unity e C#, em desenvolvimento para PC.
- Premissa pública: "Um emprego temporário numa escola afastada. Você dá aula, corrige provas e faz a chamada. Mais um dia de aula. Ou pelo menos deveria ser."
- O desafio é fazer um jogo inteiro em dupla: manter o escopo visível e mudar o que for preciso sem quebrar o que já funciona.
- O código é privado. Este case study cobre o contexto público e o processo.
- Site: https://kosmelstudios.com · Instagram: https://www.instagram.com/kosmelstudios/

## Meu papel
- Fundador do estúdio. Faço a programação, o design e a produção do ROLL CALL, usando IA como ferramenta no desenvolvimento.
- Decisões de processo: o backlog no Azure DevOps, o registro das decisões de design, os testes automatizados e as cenas montadas por código.
- Colaboração: estúdio de duas pessoas.

## Stack
- Engine e linguagem: Unity e C#
- Testes: NUnit, em EditMode, e uma ferramenta que joga o jogo em Play Mode
- Áudio: scripts em Python, com ffmpeg
- Gestão: Azure DevOps (épicos, features, histórias e tarefas)
- Site do estúdio: Astro, em português e inglês

## Arquitetura (alto nível)
- Jogo para PC na Unity, com o código em C#.
- Uma janela de editor, também em C#, monta as cenas da escola.
- A verificação tem duas partes: os testes em EditMode, que rodam no editor da Unity com o jogo parado, e a ferramenta que joga em Play Mode, com o jogo rodando.

## Desafios e decisões
- **Processo de time, mesmo num estúdio pequeno.** Um jogo inteiro é muito trabalho para duas pessoas, e o escopo precisa ficar visível. O backlog fica no Azure DevOps, em épicos, features, histórias e tarefas, e é dele que sai o que vem a seguir.
- **Decisões de design registradas com o porquê.** Quando algo precisa mudar, a mudança parte do que já foi decidido e do motivo. Já são mais de 170 decisões no registro.
- **Testes automatizados para mudar o jogo com segurança.** Testar só jogando não alcança tudo o que uma mudança pode quebrar. O jogo tem mais de 3.300 testes em EditMode, com NUnit.
- **Uma ferramenta que joga o jogo sozinha.** Os testes em EditMode não veem o jogo rodando. A ferramenta joga do começo ao fim, sem ninguém no controle, e mede as travadas. O objetivo é achar o defeito antes de alguém sentar para jogar.
- **Cenas montadas por código.** Montar a escola à mão obrigaria a refazer cada ajuste à mão. A janela de editor constrói e liga as salas, as luzes, os sons e os eventos, e um ajuste é refeito com um clique.
- **Som tratado por script.** Cada som é cortado, normalizado e conferido com Python e ffmpeg, e todos passam pelo mesmo tratamento. A licença de cada um fica registrada.

## Resultados
- ROLL CALL em desenvolvimento para PC.
- Em dezembro de 2026: mais de 170 decisões de design registradas e mais de 3.300 testes automatizados.
- Site do estúdio no ar em kosmelstudios.com, em português e inglês, e perfil no Instagram (@kosmelstudios).

## Lições / O que eu melhoraria
- Backlog, decisões documentadas e testes automatizados também funcionam num estúdio pequeno.
- Registrar o porquê de cada decisão evita discutir de novo o que já foi resolvido.
