# 🗄️ Amazon RDS  
## RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS  

**Data:** 19/02/2026  
**Empresa:** BioPharma Cloud Solutions  
**Responsável:** Artur Lopes  

---

## 📌 Introdução

Este relatório apresenta a implementação de banco de dados relacional gerenciado na AWS, com foco em:

- 💰 Redução de custos operacionais  
- 🔐 Aumento da confiabilidade  
- 📈 Alta disponibilidade  
- 🛡️ Segurança e automação de backups  

---

## 🚀 Descrição do Projeto

### 🏗️ Etapa 3 – Banco de Dados Gerenciado

### 🔧 Serviço Utilizado

- 🗄️ [Amazon RDS](https://aws.amazon.com/rds/)

---

## 🎯 Foco da Ferramenta

Banco de dados relacional totalmente gerenciado, eliminando a necessidade de administração manual de infraestrutura.

---

## 💼 Caso de Uso

A empresa farmacêutica utiliza banco de dados para:

- 💊 Controle de estoque de medicamentos  
- 🔎 Rastreabilidade de lotes  
- 🧪 Armazenamento de dados clínicos  
- 💰 Gestão financeira  

O **Amazon RDS** elimina a necessidade de:

- Provisionamento manual de servidores  
- Atualizações manuais do sistema  
- Configuração complexa de backup  

---

## 💰 Como Reduz Custo

- Elimina equipe dedicada exclusivamente à manutenção de infraestrutura de banco  
- Backups automáticos reduzem risco de perda de dados  
- Uso de instâncias reservadas para economia a longo prazo  
- Redução de downtime e impactos financeiros  

---

## 📊 Principais Ganhos

- ✅ Alta disponibilidade (Multi-AZ)  
- ✅ Backup automático  
- ✅ Snapshots sob demanda  
- ✅ Atualizações gerenciadas  
- ✅ Monitoramento integrado com CloudWatch  

---

## ⚙️ Forma de Aplicação

- Migração do banco on-premise para **Amazon RDS**  
- Configuração **Multi-AZ** para alta disponibilidade  
- Implementação de snapshots automáticos  
- Definição de políticas de retenção de backup  
- Configuração de segurança via VPC e Security Groups  

---

## 📈 Arquitetura Multi-AZ (Mermaid)

```mermaid
flowchart LR
    A[Aplicação EC2] --> B[Primary RDS - AZ 1]
    B -->|Replicação Síncrona| C[Standby RDS - AZ 2]
    C -->|Failover Automático| B
