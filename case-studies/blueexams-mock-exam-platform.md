# Blue Exams — Plataforma de simulados (assinatura)

## Contexto
- A Blue Exams precisava de uma plataforma web de simulados por assinatura. A premissa era replicar a experiência do Executive Assessment (EA) e dar feedback e acompanhamento a quem estuda.
- Foi um dos projetos do meu [estágio full stack na MBA No Brainer](./mba-no-brainer.md), de abril a dezembro de 2025. A plataforma começou do zero e foi até a produção.
- O código é da empresa e não é público. Este case study fica na arquitetura e nas decisões.

## Meu papel
- Modelei o domínio e o banco de dados, estruturei as questões e construí as telas e os fluxos principais: login, painel, prova, resultados e configurações.
- Integrei a autenticação (NextAuth) e a cobrança por assinatura (Stripe).
- Criei e mantive o banco de questões dos 11 simulados, com rotinas para inserir e atualizar o conteúdo.
- Fiz o deploy na AWS e cuidei da plataforma em produção, do diagnóstico à correção dos problemas.

## Stack
- Aplicação: Next.js (App Router), React e TypeScript
- Autenticação: NextAuth
- Pagamentos: Stripe
- Banco de dados: PostgreSQL, com Prisma
- Infra/Cloud: AWS (EC2, RDS e S3) e Nginx

## Arquitetura (alto nível)
- Uma aplicação full stack em Next.js, com as rotas de API dentro do próprio app.
- Os dados ficam no PostgreSQL (RDS), com acesso pelo Prisma.
- A cobrança e o status da assinatura ficam com o Stripe.
- As imagens ficam no S3, e a aplicação roda numa EC2, servida pelo Nginx.

## Desafios e decisões
- **Uma tela que se comporta como a prova.** A premissa do produto era replicar a experiência do EA. O simulado tem cronômetro, calculadora e a mesma navegação do começo ao fim, e dá para pausar e retomar.
- **Progresso salvo sozinho.** O risco era perder, no meio de um simulado, o que já tinha sido respondido. As respostas e o tempo de cada questão são salvos automaticamente, e a sessão volta de onde parou.
- **Um resultado que serve para estudar.** A nota sozinha não mostra o que revisar. A correção é questão a questão, com o tempo gasto em cada uma, filtros e marcação para rever depois. O painel mostra o percentil, o desempenho por seção, a comparação com as tentativas anteriores e um gráfico que cruza tempo e acerto. Uma calculadora própria dá a pontuação do EA na hora.
- **O acesso segue a assinatura.** Num produto por assinatura, login, cobrança e acesso precisam andar juntos. O NextAuth cuida do login e do controle de acesso, e o Stripe, da cobrança e do status da assinatura.
- **Em produção, primeiro o que afeta o usuário.** O produto precisava de entregas rápidas e de estabilidade ao mesmo tempo. Quando aparecia um problema no ar, eu começava pelo que mais atrapalhava quem estava usando.

## Resultados
- Plataforma em produção, com mais de 20 usuários ativos.
- R$ 1.000 de receita já no primeiro mês de operação.
- 11 simulados completos, com as seções IR, Verbal e Quant.

## Lições / O que eu melhoraria
- Criaria uma suíte de testes automatizados para os fluxos críticos: login, assinatura e simulado.
- Teria painéis e alertas de produção, para diagnosticar mais rápido.
- A parte de que mais gostei foi juntar produto e engenharia: entender o que precisava ser entregue e transformar num sistema funcionando.
