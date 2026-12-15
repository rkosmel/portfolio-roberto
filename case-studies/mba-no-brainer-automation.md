# MBA No Brainer — Automação do ranking (Zapier + AWS)

## Contexto
- O ranking dos alunos da MBA No Brainer somava pontos de várias fontes: desafios diários, tarefas entregues no prazo, estudos em grupo, interações com a plataforma e conquistas.
- O cálculo era manual: demorava, dava margem a erro e não acompanhava o crescimento da base de alunos.
- No meu [estágio full stack na empresa](./mba-no-brainer.md), de abril a dezembro de 2025, fui responsável por automatizar esse cálculo e por manter a automação.

## Meu papel
- Desenvolvi e mantive os fluxos no Zapier que calculam os pontos.
- Implementei na AWS um sistema complementar, com filas e funções em Python.
- Montei o acompanhamento: registro das execuções, avisos de falha e verificação dos pontos.

## Stack
- Automação: Zapier, com webhooks e APIs REST
- IA nos fluxos: OpenAI e Claude, para analisar o conteúdo das participações
- Processamento: AWS SQS e AWS Lambda (Python)
- Banco de dados: PostgreSQL, no AWS RDS
- Monitoramento: AWS CloudWatch

## Arquitetura (alto nível)
- No Zapier ficam os fluxos com condições e ramificações, como o dos desafios diários e o dos estudos em grupo.
- Na AWS, os eventos da plataforma entram em filas no SQS. Funções Lambda processam os eventos em paralelo e aplicam as regras de pontos.
- O resultado é gravado no PostgreSQL (RDS), e o painel do ranking se atualiza.

## Desafios e decisões
- **Uma regra para cada atividade.** Um desafio diário e um estudo em grupo não valem pontos do mesmo jeito. Os fluxos se dividem pelo tipo de atividade e pelo perfil do aluno. No desafio contam a dificuldade e o tipo; no estudo em grupo, o tamanho do grupo e o engajamento.
- **IA para analisar as participações.** Dá para contar quem participou, mas não como foi a participação. Nessa etapa o fluxo usa a OpenAI e o Claude para analisar o conteúdo.
- **Fluxos que já esperam a falha.** Alguns têm mais de dez passos e dependem de APIs externas, e qualquer passo pode falhar. O fluxo tenta de novo sozinho ou segue por um caminho alternativo, controla o volume de chamadas para não sobrecarregar as APIs e avisa quando algo dá errado. Cada execução fica registrada, e os pontos passam por uma verificação de consistência.
- **Parte do cálculo na AWS.** O objetivo era aguentar mais volume e ter mais controle. O SQS recebe os eventos, o Lambda calcula em paralelo e o CloudWatch guarda os registros.

## Resultados
- O ranking passou a se atualizar sozinho, com pontos de vários tipos de atividade.
- O tempo de trabalho manual no ranking caiu.

## Lições / O que eu melhoraria
- Criaria testes automatizados para todas as regras de pontos.
- Faria um painel só para acompanhar as automações.
- Documentaria os fluxos com mais detalhe, para facilitar a manutenção.
