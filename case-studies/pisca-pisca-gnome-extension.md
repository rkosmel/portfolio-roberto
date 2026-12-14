# Pisca-Pisca — extensão do GNOME Shell (projeto pessoal)

![Luzinhas de Natal sob a barra superior e enroladas na Ubuntu Dock: lâmpadas, fio de fada, cascata e chuva de meteoros, as luzes mudando de tamanho, curva, espaço e cores pela janela de configurações, depois as piscadas de uma notificação e a contagem do Ano-Novo](https://raw.githubusercontent.com/rkosmel/pisca-pisca/main/docs/pisca-pisca.pt-BR.gif)

*Papel de parede: Winter Grand Triangle, de Hajime Mizuno ([CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.pt-br)), com as luzes e as legendas por cima.*

## Contexto
- O Pisca-Pisca é uma extensão do GNOME Shell com pisca-piscas de Natal sob a barra superior e enrolados na dock (a Ubuntu Dock ou a Dash to Dock).
- Tem quatro modelos (lâmpadas, fio de fada, cascata e chuva de meteoros), efeitos como os de um controlador de verdade, contagem à meia-noite e piscadas nas notificações.
- O objetivo, nas palavras do post no LinkedIn: "trazer o clima natalino para o sistema de forma integrada, sem comprometer a experiência de uso. As luzes acompanham a barra superior e se enrolam entre os ícones da dock, simulando um pisca-pisca de verdade."
- Código aberto: https://github.com/rkosmel/pisca-pisca · versão 1.0.1: https://github.com/rkosmel/pisca-pisca/releases/tag/v1.0.1

## Meu papel
- Projeto pessoal, feito com o Claude Code. No post do LinkedIn: "Durante o desenvolvimento, utilizei o Claude Code para a geração do código, conduzindo a concepção, as decisões de design, os testes e os refinamentos da extensão."
- Como o README diz: "as ideias e as decisões são minhas, e o código foi gerado por IA."
- Decisões de produto e de design: a dock enrolada pelo fio, o visual discreto (sem neve nem Papai Noel), uma janela com todos os ajustes, as opções de uma cor só, o modelo que parece chuva e a opção de escolher quantas piscadas cada notificação dá.
- Testes no uso do dia a dia: foi assim que apareceu, antes do lançamento, a janela de configurações abrindo sem foco (corrigido).

## Stack
- Linguagem: JavaScript no GJS, em módulos ES (cerca de 3.000 linhas em 15 arquivos, contando os comentários)
- Na tela: Clutter e St (as camadas do Shell) e Cairo (o desenho das luzes)
- Configurações: GTK 4 e libadwaita, com GSettings
- Sistema: GLib e Gio (timers e o UPower via D-Bus), as configurações rápidas e as notificações do GNOME Shell
- Línguas: gettext (inglês e português do Brasil)
- Licença: GPL-2.0-or-later

## Arquitetura (alto nível)
- A extensão roda dentro do GNOME Shell 50 ou 51 (por exemplo, no Ubuntu 26.04 LTS ou 26.10, ou no Fedora 44 ou 45). Foi testada no GNOME 50.1, no Ubuntu 26.04 LTS, em Wayland, com a Ubuntu Dock; na 1.0.1, também no GNOME 51.0, num contêiner Docker com o Ubuntu 26.10, e com a Dash to Dock nos dois. Sem dock, só a barra superior ganha luzes.
- As luzes são camadas do próprio Shell, desenhadas em Cairo só quando algo muda (um ajuste, o efeito, o tamanho da dock). A animação não redesenha nada: altera a opacidade das camadas e, na chuva de meteoros, também a posição e o tamanho do pingo.
- A dock enrolada usa duas camadas, uma acima e outra abaixo da dock, para o fio passar na frente e voltar por trás.
- Um botão nas configurações rápidas liga e desliga as luzes; a janela de configurações, em GTK 4 e libadwaita, guarda os ajustes no GSettings.
- O desenvolvimento usa um GNOME de teste isolado (a pasta `dev/` do repositório).

## Desafios e decisões
- **Desenhar uma vez e animar sem redesenhar.** As luzes ficam na tela o tempo todo, e redesenhar vidro e brilho a cada quadro gastaria CPU sem parar. O fio e as lâmpadas apagadas viram uma textura só, e as lâmpadas que acendem juntas dividem uma camada, como os circuitos da caixinha de um pisca-pisca de verdade. No efeito padrão são 2 camadas por cordão, e não uma por lâmpada (só a barra tem 72 lâmpadas numa tela de 1920 × 1080, em escala de 100%). Na 1.0.0: nenhum redesenho em 10 s de animação, nos quatro modelos; no efeito padrão, cerca de 3% de um núcleo em média (de 2% a 4%), contra cerca de 1% com as luzes apagadas (seis medições de 15 s, num GNOME de teste sem tela, numa máquina só). No modo Fixo, o timer nem roda.
- **A dock enrolada.** Um pisca-pisca de verdade dá a volta nas coisas, e não fica só na borda. A dock é de outra extensão e muda sozinha: é recriada, desliza, ganha e perde ícones. O código acha os vãos pela posição real dos ícones. Quando a dock apenas se move, reposiciona as luzes sem redesenhar; quando o formato dela muda, espera 300 ms sem mudanças antes de redesenhar.
- **A chuva de meteoros sem recorte.** Na primeira versão, o pingo de luz era cortado na borda do tubo, e o modelo gastava umas 4 vezes o que as lâmpadas gastam. O pingo passou a encolher ao entrar e ao sair, e a animação, a rodar com menos quadros por segundo: caiu para umas 2 vezes, medindo os dois modelos lado a lado.
- **Nada para trás ao desligar.** O GNOME desliga a extensão a cada bloqueio de tela, então qualquer sobra se acumula. A revisão antes do lançamento, também feita com o Claude Code, mostrou que o GNOME nunca destrói o menu de um botão das configurações rápidas: cada bloqueio deixava um menu escondido. Reproduzido no GNOME de teste (14 elementos viravam 19 depois de 5 ciclos) e corrigido (continua em 14).
- **Um GNOME de teste isolado.** No Wayland, código novo de extensão só carrega no login, e um bug pode derrubar a área de trabalho. Os scripts abrem um GNOME separado, em janela ou sem tela, com configurações, D-Bus e pasta de execução próprios. Foi nele que saíram as medições, a reprodução dos bugs e os GIFs.

## Resultados
- Versão 1.0.0 pública desde 07/12/2026, instalável pelo zip da versão, com README em português e em inglês.
- Versão 1.0.1 em 14/12/2026, com o mesmo código: só a lista de versões do GNOME mudou, para incluir o 51.
- A extensão não está no catálogo oficial (extensions.gnome.org): as regras de revisão de lá não aceitam extensão gerada por IA, e o README diz isso abertamente.

## Lições / O que eu melhoraria
- No post do LinkedIn: "Além de ser um projeto divertido, tem sido uma oportunidade de aprofundar meus conhecimentos sobre o GNOME Shell, suas APIs e as possibilidades de personalização do Linux."
- O próximo passo, público no README: estudar o código linha por linha e reescrever o que for preciso, para enviar ao catálogo oficial do GNOME até o Natal de 2027. No post do LinkedIn: "Pretendo continuar evoluindo o projeto, revisando e reimplementando o código necessário para uma futura publicação no catálogo oficial de extensões do GNOME."
