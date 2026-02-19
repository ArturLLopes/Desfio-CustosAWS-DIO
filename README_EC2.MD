# 📊 Amazon EC2 + Auto Scaling  
## RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS  

**Data:** 19/02/2026  
**Empresa:** BioPharma Cloud Solutions  
**Responsável:** Artur Lopes  

---

## 📌 Introdução

Este relatório apresenta o processo de implementação de serviços na AWS na empresa **BioPharma Cloud Solutions**.  

O objetivo do projeto foi selecionar serviços estratégicos da AWS para:

- ✅ Redução imediata de custos  
- ✅ Modernização da infraestrutura  
- ✅ Aumento de escalabilidade e disponibilidade  
- ✅ Migração estruturada para a nuvem  

---

## 🚀 Descrição do Projeto

O projeto foi dividido em **3 etapas estratégicas**, focando em:

- Otimização de processamento  
- Alta disponibilidade  
- Controle inteligente de custos  

---

## 🏗️ Etapa 1 – EC2 + Auto Scaling

### 🔧 Serviços Utilizados
- 🌐 [Amazon EC2](https://aws.amazon.com/ec2/)
- 📈 [Amazon EC2 Auto Scaling](https://aws.amazon.com/ec2/autoscaling/)

---

### 🎯 Foco da Ferramenta

Escalabilidade automática e otimização de recursos computacionais.

---

### 💼 Caso de Uso

A empresa farmacêutica utiliza servidores para:

- Simulações clínicas  
- Processamento de dados laboratoriais  
- Sistemas internos (ERP, CRM e rastreabilidade de medicamentos)  

Com o **Auto Scaling**, os servidores:

- 🔼 Aumentam automaticamente durante picos de processamento (ex: análise de lotes)
- 🔽 Reduzem automaticamente em períodos de baixa demanda

---

### 💰 Como Reduz Custo

- Eliminação de servidores ociosos  
- Uso estratégico de instâncias sob demanda e reservadas  
- Escalabilidade automática evitando superdimensionamento  

---

### 📊 Principais Ganhos

- ✅ Alta disponibilidade  
- ✅ Escalabilidade automática  
- ✅ Melhor performance para aplicações críticas  
- ✅ Infraestrutura resiliente  

---

### ⚙️ Forma de Aplicação

- Migração dos servidores on-premise para EC2  
- Configuração de políticas de Auto Scaling baseadas em CPU e memória  
- Integração com Load Balancer para balanceamento de carga  

---

## 📈 Escalabilidade do Projeto (Mermaid)

```mermaid
graph LR
    A[Baixa Demanda] -->|1 Instância| B[EC2]
    B --> C[Load Balancer]
    
    D[Média Demanda] -->|2-3 Instâncias| E[Auto Scaling Group]
    E --> C
    
    F[Alta Demanda] -->|4-8 Instâncias| G[Auto Scaling Expansão Automática]
    G --> C
    
    C --> H[Usuários / Sistemas Internos]
