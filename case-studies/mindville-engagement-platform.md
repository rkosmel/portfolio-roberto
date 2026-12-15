# The Mindville — Plataforma de engajamento (B2B)

## Contexto
- A The Mindville desenvolve uma plataforma B2B em que empresas acompanham o engajamento de usuários e alunos, com um painel e um back-end voltado a métricas.
- O produto já existia. Contribuí com ele no meu [estágio full stack na MBA No Brainer](./mba-no-brainer.md), de abril a dezembro de 2025.
- O desafio era evoluir a plataforma sem quebrar os fluxos críticos.

## Meu papel
- Trabalhei no painel e no back-end, em funcionalidades novas e em manutenção, incluindo o login e a integração entre os dois.
- No banco de dados (PostgreSQL), ajudei a melhorar a performance das consultas e a diagnosticar problemas.

## Stack
- Front-end: Next.js, em monorepo com npm workspaces
- Back-end: Node.js, com API REST
- Banco de dados: PostgreSQL, com Prisma

## Arquitetura (alto nível)
- O front-end é um monorepo com dois apps, o de produção e o de demonstração, que compartilham os pacotes de core e de UI.
- A API REST é documentada com Swagger.
- O pipeline de métricas e snapshots passa por três camadas de dados: Bronze, Silver e Gold.

## Desafios e decisões
- **Mudanças pequenas num produto que já existia.** Havia fluxos críticos que não podiam quebrar. Eu lia o código que já estava lá antes de mexer, entregava em partes e refatorava aos poucos.
- **Dados de cada empresa separados.** A plataforma é multi-tenant: várias empresas usam o mesmo sistema, e uma não pode ver os dados da outra. Os endpoints são protegidos com chave por tenant e JWT, e o trabalho no login e nas integrações precisava respeitar isso.
- **Diagnóstico pela ordem do impacto.** Parte do trabalho era investigar problemas, no código e no banco. Eu começava pelos que mais afetavam o uso.

## Resultados
- Funcionalidades entregues aos poucos, no painel e no back-end, com a plataforma estável.
- Melhoria de performance nas consultas ao banco.

## Lições / O que eu melhoraria
- Saí mais consistente em ler uma base de código que eu não escrevi e em mudá-la por partes.
- Criaria mais documentação de arquitetura, para quem chega ao projeto.
- Aumentaria a cobertura de testes nos fluxos mais sensíveis: login e regras de acesso.
