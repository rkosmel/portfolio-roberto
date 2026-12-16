# Blue Exams — Landing page (site institucional)

## Contexto
- A Blue Exams precisava de uma landing page para apresentar o produto, explicar a proposta de valor e captar interessados.
- O foco era carregar rápido, deixar a proposta clara e ter o básico de SEO.
- Foi um dos projetos do meu [estágio full stack na MBA No Brainer](./mba-no-brainer.md), de abril a dezembro de 2025.

## Meu papel
- Concebi e implementei a página, com os ajustes de UX/UI, performance e SEO básico.
- Fiz o deploy e cuidei do site em produção.

## Stack
- Front-end: HTML, CSS e JavaScript, sem framework
- Infra/Cloud: AWS EC2, Nginx e TLS com Let's Encrypt

## Arquitetura (alto nível)
- Site estático, servido pelo Nginx numa EC2.
- HTTPS com certificados do Let's Encrypt.

## Desafios e decisões
- **Site estático, sem framework.** O objetivo era uma página leve e rápida, com menos complexidade e um deploy mais fácil. Ela usa HTML, CSS e JavaScript puros, e o deploy ficou simples e previsível.
- **O básico de SEO na estrutura da página.** Ele fazia parte do foco do projeto. Configurei o sitemap e o robots.txt, e organizei os assets e os favicons para compatibilidade.

## Resultados
- Site publicado em produção e mantido com um deploy simples.
- Como não há back-end, dá para mudar o conteúdo e fazer campanhas mexendo só na página.

## Lições / O que eu melhoraria
- Automatizaria o deploy (CI/CD), com validações e rollback.
- Mediria melhor a performance (Core Web Vitals) e o funil (analytics), com rastreamento padronizado.
