# NovaPay — Auditoria de Conta Cloud e Mapa de Custos na AWS conduzidos com Agentes de IA

**Função:** Cloud & DevOps Engineer · **Tipo:** projeto prático baseado num cenário real de fintech

Uma plataforma de pagamentos de um cenário real de fintech, implantada na minha própria conta AWS. Eu auditei o
que existe de verdade na conta, o que está gerenciado como código e quanto custa, dirigindo um time de agentes de IA
(Claude Code), em modo somente leitura.

![Arquitetura da solução](architecture.png)

## O problema
A regra do líder de engenharia: "Se não está em código, não existe." A pergunta: o que existe de verdade nessa conta, o
que está em código e quanto custa? O núcleo serverless foi criado por uma stack do CloudFormation; um servidor legado de
pagamentos em EC2, o security group dele e os discos foram criados à mão no console.

## O que eu fiz (dirigindo agentes de IA)
- Montei um time de agentes de função no Claude Code, cada um definido num arquivo em `.claude/agents/`, com um agente
  `cloud-engineer` somente leitura e uma identidade IAM própria e limitada.
- Pedi para o agente listar cada recurso com a tag `project=novapay` e comparar com os recursos da stack do
  CloudFormation, para separar a infraestrutura como código dos recursos criados à mão (o que ficou fora da stack).
- Pedi para ele desenhar o mapa da conta, calcular o preço de cada recurso com os preços públicos da AWS e escrever o
  inventário com o total por mês.
- Revisei cada plano antes de aprovar, conferi as evidências eu mesmo e decidi a ordem das correções.

## Resultados
- **Inventário:** cerca de 30 recursos criados pela stack, e **4 criados à mão, sem código**: o servidor legado, o
  security group dele, o disco raiz de 8 GB e um disco de 30 GB.
- **Custo:** $4.45 por mês, dos quais $2.40 é um disco
  ligado a nada.
- **3 riscos provados com evidência**, cada um com uma recomendação:
  1. Um **bucket S3 de recibos público** (Block Public Access desligado, uma bucket policy aberta para qualquer um):
     recibos de clientes que qualquer pessoa com o link consegue ler.
  2. **Parte da plataforma sem código do time:** não dá para revisar nem recriar do mesmo jeito.
  3. Um **disco EBS de 30 GB esquecido**, ligado a nada e cobrado todo mês.
- **Decisão:** corrigir primeiro o bucket de recibos público, depois trazer toda a NovaPay para o nosso próprio Terraform, depois
  ▎ remover o disco esquecido, tudo por código no Módulo 2.
  ▎ Decided by André Sturião, 2026-12-14..

## O mapa da conta
![Mapa da conta: na stack (verde) vs criado à mão (laranja)](architecture.png)

## Evidências
| O que mostra | Print |
|---|---|
| O plano do agente e a minha aprovação | ![plano](01-plan-and-go.png) |
| Os agentes e o CLAUDE.md no repositório | ![agentes](02-agents-and-claude-md.png) |
| O inventário com o custo por mês e o total | ![inventário](03-inventory-costs.png) |


## Como funciona
1. A NovaPay roda numa conta AWS, criada por uma stack do CloudFormation, mais recursos criados à mão.
2. O agente trabalha com uma identidade IAM própria, limitada e somente leitura.
3. O agente `cloud-engineer` lista a conta e compara com a stack; eu reviso o plano dele e aprovo.
4. Eu reviso o mapa, o inventário e os riscos, decido o que corrigir primeiro e faço o commit de tudo.

## O que eu aprendi
- Você precisa saber onde quer chegar e o resultado que precisa alcançar para poder delegar aos agentes.
- Se você não sabe, o agente também não vai saber.
- Em um ambiente serio, nao existe tentativa erro. Existe planejamento e condução das atividades.

## Tecnologias
AWS (CloudFormation, S3, IAM, CloudFront, API Gateway, Lambda, DynamoDB, EventBridge, CloudWatch, EC2, EBS) · Claude
Code · agentes de IA · Mermaid · Git/GitHub

---
Andre T. Sturiao] · [www.linkedin.com/in/andre-sturiao]

Construído na prática durante o AI Agents Bootcamp (The Cloud Bootcamp).
