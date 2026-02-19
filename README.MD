# 🚀 Desafio DIO + Accenture | Implementação de Serviços AWS
<p align="center">
  <img src="https://img.shields.io/badge/AWS-Cloud-orange?logo=amazonaws" />
  <img src="https://img.shields.io/badge/Bootcamp-DIO-blue" />
  <img src="https://img.shields.io/badge/Partner-Accenture-purple" />
  <img src="https://img.shields.io/badge/Status-Completed-success" />
</p>
## 📌 Sobre o Projeto

Este projeto foi desenvolvido como parte de um **desafio prático oferecido pela DIO (Digital Innovation One)** em um **Bootcamp em parceria com a Accenture**.

O objetivo do desafio foi aplicar conceitos de **Cloud Computing na AWS**, seguindo um modelo formal de relatório técnico, simulando a migração de uma **rede farmacêutica para a nuvem**, com foco em:

- 💰 Redução de custos
- 📈 Escalabilidade
- 🔐 Segurança
- 🛡️ Conformidade regulatória
- ⚙️ Modernização da infraestrutura

O projeto foi estruturado com base em um **modelo oficial de relatório de implementação de serviços AWS**, fornecido como template no desafio.

---

# 📄 RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 19/02/2026  
**Empresa:** BioPharma Cloud Solutions  
**Responsável:** Artur Lopes  

---

## 📖 Introdução

Este relatório apresenta o processo de implementação de ferramentas AWS na empresa **BioPharma Cloud Solutions**, realizado como parte do desafio técnico do Bootcamp DIO + Accenture.

O objetivo do projeto foi elencar **3 serviços AWS estratégicos**, com a finalidade de realizar **diminuição imediata de custos**, aumento de confiabilidade e modernização da infraestrutura durante a migração da rede farmacêutica para a nuvem.

---

## 🏗️ Descrição do Projeto

O projeto foi dividido em **3 etapas**, cada uma com objetivos específicos voltados à escalabilidade, armazenamento seguro e banco de dados gerenciado.

---

## 🔹 Etapa 1 – Compute Escalável

- **Ferramenta:** Amazon EC2 + Auto Scaling  
- **Foco:** Escalabilidade automática e otimização de recursos computacionais  
- **Caso de Uso:**  
  Servidores responsáveis por:
  - Simulações clínicas  
  - Processamento de dados laboratoriais  
  - ERP, CRM e rastreabilidade de medicamentos  

  Implementação de Auto Scaling para aumentar ou reduzir instâncias automaticamente conforme demanda.

---

## 🔹 Etapa 2 – Armazenamento Seguro e Econômico

- **Ferramenta:** Amazon S3 + Lifecycle  
- **Foco:** Armazenamento escalável, seguro e com redução inteligente de custos  
- **Caso de Uso:**  
  Armazenamento de:
  - Laudos clínicos  
  - Resultados laboratoriais  
  - Documentação regulatória (ANVISA / FDA)  
  - Backups históricos  

  Utilização de:
  - Intelligent-Tiering  
  - Políticas de Lifecycle  
  - Migração automática para Glacier  

---

## 🔹 Etapa 3 – Banco de Dados Gerenciado

- **Ferramenta:** Amazon RDS  
- **Foco:** Banco de dados relacional totalmente gerenciado  
- **Caso de Uso:**  
  Utilizado para:
  - Controle de estoque de medicamentos  
  - Rastreabilidade de lotes  
  - Dados clínicos  
  - Gestão financeira  

  Implementação de:
  - Multi-AZ  
  - Backups automáticos  
  - Snapshots  
  - Alta disponibilidade  

---

## 🎯 Objetivo Técnico do Desafio

Aplicar na prática:

- Arquitetura em nuvem
- Boas práticas de escalabilidade
- Otimização de custos na AWS
- Modelagem de relatório técnico corporativo
- Visão estratégica de negócio aplicada à tecnologia

---

## 📊 Arquitetura Simplificada (Visão Geral)

```mermaid
flowchart TB
    A[Usuários] --> B[Load Balancer]
    B --> C[EC2 Auto Scaling]
    C --> D[RDS Multi-AZ]
    C --> E[S3 Storage]
    E --> F[Lifecycle -> Glacier]
