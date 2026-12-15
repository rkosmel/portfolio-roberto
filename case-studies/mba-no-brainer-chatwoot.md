# MBA No Brainer — Chatwoot em AWS com integração WhatsApp

## Contexto
- A MBA No Brainer queria melhorar a comunicação com alunos e professores, e precisava de um sistema de atendimento pelo WhatsApp.
- A empresa já usava a AWS, e a solução tinha de entrar nessa infraestrutura.
- Cuidei do projeto no meu [estágio full stack na empresa](./mba-no-brainer.md), de abril a dezembro de 2025, da escolha da ferramenta à operação.

## Meu papel
- Pesquisei ferramentas open source e escolhi o Chatwoot.
- Desenhei e montei a infraestrutura na AWS, com o Chatwoot em Docker.
- Integrei o WhatsApp Business pela Twilio.
- Configurei os acessos dos professores e cuidei do sistema em produção, com ajustes nos contêineres e no banco.
- Planejei a migração dos dados entre ambientes e escrevi o runbook.

## Stack
- Aplicação: Chatwoot (Rails, open source)
- Infra/Cloud: AWS EC2, com Docker Compose
- Banco de dados: PostgreSQL, no AWS RDS
- Arquivos: AWS S3
- WhatsApp: Twilio

## Arquitetura (alto nível)
- A EC2 roda os contêineres do Chatwoot: a aplicação, os workers e o Redis.
- O PostgreSQL fica no RDS, e os arquivos e mídias, no S3.
- A Twilio liga o WhatsApp Business ao Chatwoot.
- Os professores entram por um endereço único.

## Desafios e decisões
- **Uma ferramenta open source na AWS da empresa.** As alternativas pagas perdiam no custo-benefício. Comparei opções open source, escolhi o Chatwoot e instalei na AWS, que a empresa já usava.
- **Banco e arquivos fora da máquina da aplicação.** As conversas e os arquivos não podiam depender da EC2. O banco ficou no RDS e os arquivos, no S3: os dados duram mais que a máquina, e cada parte cuida de uma coisa só.
- **Uma migração com caminho de volta.** Trocar de ambiente trazia o risco de perder dados e de deixar o atendimento parado. O runbook previa `pg_dump` e `pg_restore` numa janela curta de manutenção, validação depois do restore, sincronização dos arquivos no S3 e uma estratégia de rollback. A rede entre os ambientes tinha limites, e eles definiram de onde rodar o dump e o restore.
- **Acesso restrito, e fácil para quem atende.** Quem atende são os professores. Configurei acessos restritos para eles, com um endereço único e as credenciais organizadas.

## Resultados
- Chatwoot em produção, com os professores atendendo pelo WhatsApp Business.
- Runbook da migração escrito, com os passos e as verificações.

## Lições / O que eu melhoraria
- Automatizaria o deploy, a manutenção e o runbook com scripts idempotentes, que podem rodar de novo sem estragar nada.
- Padronizaria logs e métricas, para diagnosticar mais rápido, e definiria uma estratégia de backup.
- Escrever esse runbook me deu muita base em cloud e DevOps.
