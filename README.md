# SubsApp — Painel de Controle de Subscrição (Insurance Ops Dashboard)

Aplicação web interna para a operação de **subscrição de seguros patrimoniais**: centraliza
indicadores (KPIs), controle de prazos e fluxo de alçadas, gere vistorias e orquestra robôs de
automação (RPA) que executam tarefas nos sistemas da seguradora. Substitui um processo antes
feito em planilhas Excel e execução manual de scripts por uma única tela operacional.

> 🔒 **Código-fonte não publicado.** Este repositório contém apenas a documentação. O projeto
> manipula dados pessoais e corporativos sensíveis (propostas, CPFs, apólices) e roda em rede
> interna; por **conformidade com a LGPD**, o código não é disponibilizado publicamente. Este
> README existe para demonstrar **arquitetura, escopo e complexidade** do trabalho.

> ⚠️ **Em desenvolvimento.** Backend modularizado (Fase 1 ✅). Frontend SPA em React (Fase 2)
> planejado, ainda não iniciado.

---

## 🎯 Problema

A operação de subscrição patrimonial era conduzida em um emaranhado de **planilhas Excel
manuais** e **scripts avulsos rodados à mão**. Na prática isso significava:

- **Sem visão consolidada** — indicadores de produção (quantidade e prêmio por status, prazos,
  fila de vistorias) espalhados em abas e arquivos diferentes, exigindo consolidação manual.
- **Sem rastreabilidade do fluxo** — controle por nível hierárquico (alçadas) sem histórico de
  alterações nem visibilidade de em que etapa cada proposta estava.
- **Trabalho repetitivo e lento** — acesso a múltiplos sistemas legados, extração de dados,
  preenchimento de formulários e geração de relatórios consumiam até **~6 horas diárias** da
  equipe; os robôs dependiam de alguém abrir o terminal e disparar cada script na ordem certa.
- **Dados desencontrados** — o status de uma mesma vistoria divergia entre o banco e os
  relatórios (legado e cloud), sem uma regra única de verdade.

## ✅ Solução

Um **painel web interno único** que reúne, numa só tela operacional, tudo que antes estava
fragmentado:

- **Centraliza os KPIs** lendo direto das fontes (SQL Server + relatórios Excel) e apresentando
  indicadores prontos por status, etapa e prazo.
- **Acompanha o fluxo de alçadas** (Analista → Coordenador → Gerente → Diretor) com controle de
  status e propostas em tempo real.
- **Orquestra os robôs RPA** a partir da interface — disparo individual ou em lote paralelo, com
  log ao vivo, controle de estado e cancelamento — eliminando a execução manual de scripts.
- **Unifica a verdade dos dados** com cruzamento multi-fonte em tempo real e regra de precedência
  definida entre banco, relatório legado e relatório cloud.
- **Estrutura o trabalho humano** onde ele ainda é necessário (análise manual de exceções, gestão
  de vistorias), com fluxos guiados de decisão e aplicação automática do resultado.

---

## 📊 Resultados

| Métrica | Antes | Depois |
|---|---|---|
| Tempo operacional diário | ~12 horas | ~2 hora |
| Processos automatizados | 0 | 30+ |
| Intervenção manual | Alta | Mínima |
| Fonte de controle | Planilhas dispersas | Única tela operacional |

---

## 🛠️ Stack

| Camada | Tecnologias |
|---|---|
| Backend | Python 3 · Flask (app factory + Blueprints) · SQLAlchemy · pandas |
| Banco | SQL Server (ODBC, autenticação integrada) |
| Automação (RPA) | Playwright / Selenium — browser automation sobre ERP I4PRO e portais de seguradoras |
| Integrações | Relatórios Excel (openpyxl) · subprocessos de robôs RPA |
| Frontend | HTML + JavaScript (jQuery, DataTables, SheetJS), server-rendered — SPA React planejada |
| Concorrência | `threading` + `subprocess` com streaming de logs em tempo real |

---

## ⚙️ O que o sistema faz

- **Dashboard de KPIs** — quantidade e prêmio líquido por status da proposta, por etapa
  operacional (emitir, pedir vistoria, alçadas, recusar) e distribuição por prazo de análise.
- **Controle de propostas** — tabela das propostas pendentes por status e nível de alçada, com
  edição de anotações em modo *cache + sincronização em lote* (grava no banco só sob demanda).
- **Gestão de vistorias** — CRUD completo (inserir, editar inline, excluir, importar via Excel),
  com cálculo de custos e cruzamento de status em tempo real entre múltiplas fontes.
- **Análise manual de exceções** — fluxo de decisão humana (liberar/recusar) para casos de
  duplicidade de apólice e desconto comercial, com aplicação automática das decisões.
- **Central de robôs** — extração de dados de apólices no ERP I4PRO, preenchimento de formulários
  em portais, geração de relatórios de renovação com scoring de risco; disparo individual ou em
  lote paralelo, com log ao vivo (stdout em streaming), controle de estado e cancelamento.

---

## 🏗️ Arquitetura

```
┌─────────────────────────────────────────────┐
│  Navegador  (dashboard SPA-like / fetch API) │
└───────────────────┬─────────────────────────┘
                    │  REST/JSON (24 endpoints)
┌───────────────────▼─────────────────────────┐
│  Flask  —  app factory + Blueprints          │
│                                              │
│  routes ─▶ controllers ─▶ services/lógica    │
│                  │                           │
│   ┌──────────────┼───────────────┐           │
│   ▼              ▼               ▼           │
│ providers     database        utils          │
│ (SQL engine)  (DDL/queries)  (helpers)       │
└───────┬───────────────┬─────────────┬────────┘
        ▼               ▼             ▼
   SQL Server      Relatórios     Robôs RPA
   (mestre)        Excel (rede)   (subprocess)
```

Organização em camadas inspirada na separação clássica **routes / controllers / services /
providers** — cada domínio de negócio (dashboard, controle, vistorias, robôs, análise manual)
tem seu próprio controller e conjunto de rotas. Estado e cache vivem em memória do processo,
como *singletons* compartilhados entre os domínios.

---

## 📁 Estrutura do projeto

```
SubsApp/
├── app_web.py                  # Entry point (instancia o app via factory)
├── templates/
│   └── dashboard.html          # Frontend completo (~1.860 linhas)
└── backend/
    └── src/
        ├── __init__.py         # create_app() — application factory
        ├── configs/            # caminhos, mapa de robôs, estado/cache global
        ├── providers/          # conexão com o banco (engine SQL)
        ├── database/           # DDL e garantia de schema
        ├── middlewares/        # política de cache HTTP (after_request)
        ├── utils/              # formatação, logging em memória
        ├── controllers/        # lógica de negócio + handlers (5 domínios)
        └── routes/             # Blueprints (URL → controller)
```

---

## 📐 Decisões de engenharia notáveis

- **Cache + sincronização em lote:** edições do usuário ficam em memória e só são gravadas no
  banco sob comando explícito — reduz drasticamente o tráfego ao SQL Server em telas com edição
  intensiva.
- **Cruzamento multi-fonte:** o status de uma vistoria é resolvido em tempo real combinando a
  view do banco com dois relatórios Excel distintos (um legado, um "cloud"), com regra de
  precedência definida.
- **Orquestração de RPA com isolamento por categoria:** automações "legado" e "cloud" rodam em
  paralelo entre si, mas o sistema impede misturá-las num mesmo lote, evitando condições de
  corrida sobre os mesmos arquivos-fonte.
- **Streaming de logs:** o stdout de cada robô é capturado linha a linha e exposto ao painel via
  buffer circular, dando observabilidade sem persistência pesada.
- **Refatoração incremental:** evolução de um monolito de arquivo único para uma arquitetura em
  camadas, preservando 100% das URLs públicas para não quebrar o frontend existente.

---

## 📈 Métricas do projeto

| Métrica | Valor |
|---|---|
| Endpoints REST | 24 |
| Domínios de negócio | 5 (dashboard, controle, vistorias, robôs, análise manual) |
| Robôs RPA orquestrados | 15 (em 2 categorias independentes) |
| Fontes de dados integradas | SQL Server (6 tabelas/views) + 6 tipos de relatório Excel |
| Backend | ~1.100 linhas, modularizado em ~28 arquivos / 7 camadas |
| Frontend | ~1.860 linhas (HTML + CSS + JS em página única) |
| Padrões | App Factory, Blueprints, cache em memória, sincronização em lote, RPA assíncrono |

---

## 🗺️ Roadmap

- [x] **Fase 1** — modularização do backend em camadas (routes/controllers/services/...).
- [ ] **Fase 2** — migração do frontend para SPA (Vite/React: components, hooks, pages, services).
- [ ] Camada de testes automatizados.
- [ ] Refino de lógica de negócio e novas funcionalidades operacionais.

---

## 🏢 Contexto

Desenvolvido internamente para a equipe de subscrição patrimonial de uma seguradora de médio
porte, cobrindo os produtos **Residencial, Empresarial e Condomínio**. Nasceu de uma necessidade
real do dia a dia da área e substituiu um arquivo Excel compartilhado, usado por toda a equipe
como controle central, por uma única ferramenta operacional coesa.

---

## 📫 Contato

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/lucasraphaelmuniz)

---

*Projeto desenvolvido para uso interno. Documentação pública sanitizada — sem dados,
credenciais, hostnames ou identificadores reais.*
