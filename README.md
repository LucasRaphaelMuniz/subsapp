# SubsApp

Aplicação interna para gestão do fluxo de propostas de subscrição patrimonial,
desenvolvida para substituir controles manuais em planilhas Excel e centralizar
o acompanhamento por hierarquia de aprovação.

---

## 🎯 Problema

O controle de propostas de subscrição era feito manualmente em Excel, sem visibilidade
do status por nível hierárquico, sem histórico de alterações e sem rastreabilidade
do fluxo de aprovação — gerando retrabalho e perda de informação.

## ✅ Solução

Aplicação web interna com interface React e backend Flask, integrando SQL Server como
base de dados central. Permite acompanhar propostas em tempo real por nível de alçada
(Analista → Coordenador → Gerente → Diretor), com histórico e controle de status.

---

## 🏗️ Arquitetura
├── frontend/          # React — interface de gestão de propostas
│   ├── components/    # Tabelas, filtros, modais por aba
│   ├── pages/         # Propostas, Vistorias, Dashboard
│   └── services/      # Integração com API Flask
├── backend/           # Flask — API REST
│   ├── routes/        # Endpoints por módulo
│   ├── models/        # Mapeamento SQL Server
│   └── services/      # Regras de negócio
└── database/          # SQL Server — esquema e migrations

---

## 🛠️ Stack

| Camada | Tecnologia |
|---|---|
| Frontend | React |
| Backend | Flask (Python) |
| Banco de dados | SQL Server |
| Origem dos dados | Excel legado (migrado) |

---

## 📋 Funcionalidades

- **Gestão de propostas** por status e nível de alçada
- **Fluxo de aprovação** hierárquico — Analista, Coordenador, Gerente, Diretor
- **Aba Vistorias** — acompanhamento de laudos de inspeção pendentes e concluídos
- **Migração de dados** do controle legado em Excel para SQL Server
- **Filtros e busca** por apólice, cliente, status e responsável

---

## 🏢 Contexto

Desenvolvido para equipe de subscrição patrimonial de seguradora de médio porte,
cobrindo produtos Residencial, Empresarial e Condomínio. A aplicação substituiu
um arquivo Excel compartilhado usado por toda a equipe como controle central.

---

## 📫 Contato

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/lucasraphaelmuniz)
