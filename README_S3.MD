# 📦 Amazon S3 + Lifecycle  
## RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS  

**Data:** 19/02/2026  
**Empresa:** BioPharma Cloud Solutions  
**Responsável:** Artur Lopes  

---

## 📌 Introdução

Este relatório apresenta a implementação de serviços AWS focados na:

- 💰 Redução de custos com armazenamento  
- 🔐 Aumento da segurança de dados clínicos e regulatórios  
- 📑 Conformidade com normas do setor farmacêutico  

---

## 🚀 Descrição do Projeto

### 🏗️ Etapa 2 – Armazenamento Inteligente na Nuvem

### 🔧 Serviço Utilizado

- 🗂️ [Amazon S3](https://aws.amazon.com/s3/)

---

### 🎯 Foco da Ferramenta

Armazenamento escalável, seguro e altamente durável para grandes volumes de dados.

---

## 💼 Caso de Uso

A empresa armazena:

- 📄 Laudos clínicos  
- 🧪 Resultados laboratoriais  
- 📚 Documentação regulatória (ANVISA / FDA)  
- 💾 Backups históricos  

O **Amazon S3** permite armazenar grandes volumes de dados com:

- Alta disponibilidade  
- Escalabilidade sob demanda  
- Durabilidade de **11 9’s (99,999999999%)**

---

## 💰 Como Reduz Custo

- Uso de **S3 Intelligent-Tiering** para ajuste automático de classe de armazenamento  
- Políticas de **Lifecycle** movendo arquivos antigos para o **S3 Glacier**  
- Pagamento apenas pelo armazenamento efetivamente utilizado  
- Eliminação de infraestrutura física local  

---

## 📊 Principais Ganhos

- ✅ Alta durabilidade (11 9’s)  
- ✅ Criptografia em repouso e em trânsito  
- ✅ Controle de acesso com IAM  
- ✅ Versionamento para auditoria  
- ✅ Conformidade regulatória  

---

## ⚙️ Forma de Aplicação

- Migração dos servidores de arquivos locais para **Buckets S3**  
- Implementação de políticas de **Lifecycle**  
- Configuração de **S3 Intelligent-Tiering**  
- Versionamento habilitado para auditoria e compliance  
- Criptografia habilitada por padrão  

---

## 📈 Estratégia de Lifecycle (Mermaid)

```mermaid
flowchart LR
    A[Upload Arquivo] --> B[S3 Standard]
    B -->|30 dias| C[S3 Intelligent-Tiering]
    C -->|90 dias sem acesso| D[S3 Glacier]
    D -->|Longo prazo| E[Glacier Deep Archive]
