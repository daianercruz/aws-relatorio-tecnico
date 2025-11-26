# RELATÓRIO TÉCNICO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 25/11/2025  
**Empresa:** Abstergo Industries  
**Responsável:** Daiane P R da Cruz  
**Projeto:** Otimização de Infraestrutura e Redução de Custos em Ambiente Cloud

---

## 1. Introdução

Este documento técnico apresenta a análise e a implementação de três serviços AWS selecionados para otimizar a infraestrutura da Abstergo Industries.  
A iniciativa teve como objetivo principal **reduzir custos operacionais**, melhorar a **resiliência**, aumentar a **escalabilidade** e garantir **conformidade com boas práticas de segurança**, seguindo as diretrizes do *AWS Well-Architected Framework*.

---

## 2. Descrição Técnica do Projeto

A implementação foi dividida em três fases, cada uma abordando um ponto crítico identificado na arquitetura atual: distribuição de conteúdo, governança de backups e armazenamento de dados de alto volume.

---

### **Etapa 1 — Amazon CloudFront**

**Foco técnico:** CDN (Content Delivery Network), otimização de latência e redução de custos de Data Transfer Out.

**Caso de uso técnico:**  
A empresa realizava distribuição direta de arquivos estáticos por meio de um servidor EC2, resultando em altos custos de banda e carga excessiva no servidor de origem.  
A adoção do **Amazon CloudFront**, integrado ao S3 e ao Application Load Balancer, permitiu:

- Cache distribuído em edge locations  
- Redução significativa do tráfego ao origin  
- Menor custo por GB transferido  
- TLS gerenciado pela AWS Certificate Manager  
- Compressão automática (Gzip/Brotli)  

A solução implementada reduziu em até **65% o Data Transfer Out** e aumentou a velocidade de entrega global.

---

### **Etapa 2 — AWS Backup**

**Foco técnico:** Orquestração centralizada de backups, compliance e eliminação de processos manuais.

**Caso de uso técnico:**  
Os backups eram realizados manualmente em servidores locais, sem versionamento, imutabilidade ou controle centralizado.  
Com a implantação do **AWS Backup**, foi possível:

- Criar *Backup Plans* com políticas automatizadas  
- Configurar retenção, lifecycle e cold storage  
- Aplicar backups imutáveis (Backup Vault Lock)  
- Realizar backups consistentes de EBS, RDS, DynamoDB e EC2  
- Registrar auditoria via AWS CloudTrail  

O resultado foi uma redução de **tempo operacional** e eliminação do custo associado ao armazenamento local.

---

### **Etapa 3 — Amazon DynamoDB**

**Foco técnico:** Banco NoSQL serverless para ingestão de logs e eventos de auditoria de alta frequência.

**Caso de uso técnico:**  
A empresa concentrava logs em um banco relacional, gerando gargalos de escrita e custos excessivos de provisionamento.  
A migração para o **Amazon DynamoDB**, utilizando *On-Demand Capacity Mode*, possibilitou:

- Escalabilidade automática em picos de escrita  
- Redução de custos ao pagar apenas por RCU/WCU consumidos  
- TTL (Time to Live) para expiração automática de logs antigos  
- Integração com CloudWatch Logs e Kinesis Data Streams  
- Baixa latência (single-digit milliseconds)  

O custo mensal estimado do processamento de logs foi reduzido em **até 70%** comparado ao ambiente relacional anterior.

---

## 3. Conclusão Técnica

A adoção das soluções AWS implementadas proporcionou melhorias significativas na arquitetura da Abstergo Industries:

- **Otimização de custos:** redução imediata em cargas estáticas, backups e armazenamentos de alto volume  
- **Aumento de resiliência:** uso de redundância nativa e backups imutáveis  
- **Escalabilidade garantida:** serviços totalmente gerenciados e serverless  
- **Segurança reforçada:** aplicação de criptografia em trânsito e repouso, além de controles de acesso baseados em IAM  
- **Governança aprimorada:** centralização de políticas e registros de auditoria  

A evolução da infraestrutura posiciona a empresa com uma base mais robusta e alinhada às melhores práticas recomendadas pela AWS, permitindo expansão futura com baixo impacto operacional.
