# MBA No Brainer — Chatwoot na AWS, integrado ao WhatsApp

## Contexto
- A MBA No Brainer queria melhorar a comunicação com alunos e professores, e precisava de um sistema de atendimento pelo WhatsApp.
- A empresa já usava a AWS, e a solução tinha de entrar nessa infraestrutura.
- Cuidei do projeto da escolha da ferramenta à operação, no meu [estágio full stack na empresa](./mba-no-brainer.md), de abril a dezembro de 2025.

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
- **Uma ferramenta open source, na AWS da empresa.** O motivo foi o custo-benefício em relação às alternativas pagas. Comparei ferramentas open source, escolhi o Chatwoot e instalei na AWS, que a empresa já usava.
- **Banco e arquivos fora da máquina da aplicação.** Os motivos foram a durabilidade dos dados e a separação de responsabilidades. O banco ficou no RDS e os arquivos, no S3, e nenhum dos dois depende da EC2.
- **Uma migração com plano de rollback.** Trocar de ambiente trazia o risco de perder dados. O runbook previa `pg_dump` e `pg_restore` numa janela curta de manutenção, validação depois do restore, sincronização dos arquivos no S3 e uma estratégia de rollback. Os limites de rede entre os ambientes entraram na escolha de onde rodar o dump e o restore.
- **Acesso restrito para quem atende.** Quem atende são os professores. Configurei acessos restritos para eles, com um endereço único.

## Resultados
- Chatwoot em produção, com os professores atendendo pelo WhatsApp Business.
- Runbook da migração escrito, com os passos e as verificações.

## Lições / O que eu melhoraria
- Automatizaria o deploy, a manutenção e o runbook com scripts idempotentes, que dão o mesmo resultado quando rodam de novo.
- Padronizaria logs e métricas, para diagnosticar mais rápido, e reforçaria a estratégia de backup e recuperação.
- Escrever esse runbook me deu muita base em cloud e DevOps.
