# Documentação Técnica

Responsável: Jonathan Rodrigues

## 📝 Introdução

---

## 🎯 Objetivo do Projeto

---

## 🔗 Links

GIt:

Cloud:
Url Prod:

---

## 🏗 Arquitetura do Sistema

---

## 🚀 Tecnologias Utilizadas

---

## 🛠 Instalação e Configuração

### ✅ Pré-requisitos:

### 📦 Instalação:

### ⚙️ Configuração do `.env`:

### 🏗 Rodando o projeto:

---

## 🗄 Banco de Dados

📌 **Diagrama de Entidades e Relacionamentos (ER)**

📌 **Exemplo de Tabela (SQL):**

---

## 🔌 Endpoints da API

---

## 🔒 Autenticação e Segurança

- **Método:**
- **Esquema:**
- **Exemplo de uso:**

---

## 📏 Padrões e Convenções

- **Padrão de código:**
- **Linting:**
- **Commits:**
- **Branches:**

---

## ✅ Testes

Detalhe como testar o projeto.

- **Testes unitários:** Jest
- **Testes de integração:** Supertest
- **Rodar todos os testes:**

---

## 🚀 Deployment

Explique como fazer o deploy do projeto.

### **📦 Build da aplicação**

```bash

```

### **🚀 Deploy no Docker**

```bash

```

📌 **Hospedagem recomendada:** 

---

## 🛠 Manutenção e Suporte

---

## 📚 Referências

Inclua links úteis e documentação relevante.

- Documentação NestJS
- [TypeORM](https://typeorm.io/)
- [JWT](https://jwt.io/)

---

### 🎯 Conclusão

Seguir essa estrutura garante que sua documentação seja **completa, clara e útil para qualquer desenvolvedor** que precise entender ou contribuir com o projeto.

---

# **Documentação Técnica - ERP Financeiro Backend**

## **Sumário Executivo**

Sistema ERP financeiro desenvolvido em NestJS para gerenciamento completo de operações financeiras incluindo contas a pagar/receber, contratos, planejamento orçamentário, conciliação bancária e processamento de arquivos CNAB 240. Integração nativa com API do Bradesco para operações bancárias em tempo real.

**Stack Tecnológica Principal:**

- Framework: NestJS 9.x
- ORM: TypeORM com MySQL
- Autenticação: JWT + Basic Auth
- Event System: @nestjs/event-emitter
- Task Scheduling: @nestjs/schedule
- File Processing: Multer, XLSX, jsPDF

---

## **1. Arquitetura de Módulos**

### **1.1 Visão Geral dos Módulos (28 módulos)**

O sistema é organizado em domínios funcionais claramente separados:

### **Módulos Financeiros Core**

**Payables (Contas a Pagar)**

- **Responsabilidade:** Gestão completa de contas a pagar com workflow de aprovação multi-nível
- **Entidades:** `Payables`, `Approvals`
- **Status:** `APPROVING` → `APPROVED` → `PAID` → `CONCLUDED`
- **Características Críticas:**
    - Sistema de aprovação com múltiplos aprovadores
    - Geração de senhas únicas por aprovação
    - Aprovação em massa para usuários com permissão especial
    - Integração com CNAB para pagamentos
    - Suporte a PIX, DOC, TED, boleto
- **Localização:** [src/modules/payables](https://markdownlivepreview.com/src/modules/payables)

**Receivables (Contas a Receber)**

- **Responsabilidade:** Controle de recebimentos de financiadores
- **Entidades:** `Receivables`
- **Status:** `PENDING` → `OVERDUE` / `RECEIVED` → `CONCLUDED`
- **Características:**
    - Parcelamento automático via Installments
    - Conciliação bancária automática
    - Relatórios de aging
- **Localização:** [src/modules/receivables](https://markdownlivepreview.com/src/modules/receivables)

**Contracts (Contratos)**

- **Responsabilidade:** Gestão do ciclo de vida de contratos (fornecedores, colaboradores, financiadores)
- **Entidades:** `Contracts`
- **Tipos:** `SUPPLIER`, `COLLABORATOR`, `FINANCIER`
- **Status:** `PENDING` → `SIGNED` → `ONGOING` → `FINISHED`
- **Características Críticas:**
    - Sistema de aditivos contratuais (parent/child relationship)
    - Histórico completo de mudanças
    - Cron job diário (3h) para gestão automática de vigência
    - Upload de documentos (assinados, anexos, distratos, termos)
    - Geração de PDF com dados contratuais
- **Localização:** [src/modules/contracts](https://markdownlivepreview.com/src/modules/contracts)

**Installments (Parcelas)**

- **Responsabilidade:** Parcelamento e rastreamento de pagamentos/recebimentos
- **Entidades:** `Installments`
- **Tipos:** `PAYABLE`, `RECEIVABLE`, `CARD_MOVEMENT`
- **Status:** `PENDING`, `OVERDUE`, `PAID`, `RECEIVED`, `CONCLUDED`
- **Relacionamentos:** N:1 com Payables/Receivables/CardMovements
- **Localização:** [src/modules/installments](https://markdownlivepreview.com/src/modules/installments)

**Approvals (Aprovações)**

- **Responsabilidade:** Sistema de aprovação multi-nível para payables
- **Entidades:** `Approvals`
- **Características:**
    - Vinculação com Collaborators (aprovadores manuais)
    - Vinculação com Users (aprovadores de massa)
    - Senha única gerada por aprovação
    - Email automático para todos aprovadores
    - Validação de credenciais via Basic Auth
    - Aprovação/rejeição individual ou em massa
- **Fluxo Crítico:**
    1. Payable criado → gera N aprovações
    2. Emails enviados com senha única
    3. Cada aprovador aprova/rejeita com sua senha
    4. Quando 100% aprovado → Payable muda para APPROVED
- **Localização:** [src/modules/payables/services/approval.service.ts](https://markdownlivepreview.com/src/modules/payables/services/approval.service.ts)

### **Módulos de Orçamento e Planejamento**

**Budget Plans (Planos Orçamentários)**

- **Responsabilidade:** Planejamento orçamentário anual com suporte a múltiplos cenários
- **Entidades:** `BudgetPlan`, `ShareBudgetPlan`
- **Características:**
    - Compartilhamento seletivo com usuários
    - Duplicação de planos (ano anterior → ano corrente)
    - Cópia de cost centers automaticamente
    - Status: `PLANNING`, `EXECUTING`, `FINISHED`
- **Localização:** [src/modules/budget-plans](https://markdownlivepreview.com/src/modules/budget-plans)

**Budgets (Orçamentos)**

- **Responsabilidade:** Execução orçamentária por município/estado
- **Entidades:** `Budget`, `BudgetResult`
- **Relacionamentos:** N:1 com BudgetPlan, N:1 com PartnerState/Municipality
- **Budget Results:** Detalhamento mensal de valores planejados vs realizados
- **Localização:** [src/modules/budgets](https://markdownlivepreview.com/src/modules/budgets)

**Cost Centers (Centros de Custo)**

- **Responsabilidade:** Hierarquia de categorização financeira
- **Entidades:** `CostCenter`, `CostCenterCategory`, `CostCenterSubCategory`
- **Hierarquia:** Category → SubCategory → CostCenter
- **Características:**
    - Vinculação com BudgetPlan
    - Duplicação automática em cascade
- **Localização:** [src/modules/cost-centers](https://markdownlivepreview.com/src/modules/cost-centers)

**Programs (Programas)**

- **Responsabilidade:** Master data de programas orçamentários
- **Entidades:** `Program`
- **Localização:** [src/modules/programs](https://markdownlivepreview.com/src/modules/programs)

### **Módulos de Operações Bancárias**

**Bank Reconciliation (Conciliação Bancária)**

- **Responsabilidade:** Conciliação entre transações bancárias e registros internos
- **Entidades:** `BankReconciliation`, `BankRecordApi`
- **Fluxo:**
    1. Busca extrato via API Bradesco
    2. Tenta match automático com installments pendentes
    3. Se match → cria reconciliação
    4. Atualiza saldo da conta
    5. Emite evento para atualizar status (PAID/RECEIVED)
    6. Se não match → categorização manual
- **Eventos Emitidos:**
    - `CHECK_PAYABLE` / `CHECK_RECEIVABLE`
    - `RESTORE_PAYABLE_STATUS` / `RESTORE_RECEIVABLE_STATUS`
- **Localização:** [src/modules/bank-reconciliation](https://markdownlivepreview.com/src/modules/bank-reconciliation)

**Accounts (Contas Bancárias)**

- **Responsabilidade:** Gestão de contas bancárias e saldos
- **Entidades:** `Accounts`
- **Características:**
    - Saldo em tempo real via API Bradesco
    - Processamento de extratos CNAB
    - Atualização automática de saldo na conciliação
- **Localização:** [src/modules/accounts](https://markdownlivepreview.com/src/modules/accounts)

**ApiBradesco (Integração Bradesco)**

- **Responsabilidade:** Comunicação com API REST do Bradesco
- **Características Técnicas:**
    - OAuth token management via TokenModule
    - HMAC-SHA256 para assinatura de requisições
    - Endpoints: saldos, extratos
    - Retry automático em caso de falha
- **Arquivos Principais:**
    - [apiBradesco.service.ts](https://markdownlivepreview.com/src/modules/apiBradesco/apiBradesco.service.ts) - Lógica de negócio
    - [http.service.ts](https://markdownlivepreview.com/src/modules/apiBradesco/http.service.ts) - Cliente HTTP
    - [header.service.ts](https://markdownlivepreview.com/src/modules/apiBradesco/header.service.ts) - Geração HMAC
- **Localização:** [src/modules/apiBradesco](https://markdownlivepreview.com/src/modules/apiBradesco)

**Token (Gerenciamento de Tokens OAuth)**

- **Responsabilidade:** Gestão de tokens OAuth para API Bradesco
- **Entidades:** `Token`
- **Características:**
    - Cache de tokens em banco
    - Renovação automática quando expirado
    - Geração JWS (JSON Web Signature)
- **Localização:** [src/modules/token](https://markdownlivepreview.com/src/modules/token)

### **Módulos de Parceiros**

**Suppliers (Fornecedores)**

- **Entidades:** `Supplier`
- **Validações:** CPF/CNPJ, dados bancários ou PIX obrigatórios
- **Localização:** [src/modules/suppliers](https://markdownlivepreview.com/src/modules/suppliers)

**Collaborators (Colaboradores)**

- **Entidades:** `Collaborator`
- **Características:**
    - Cadastro de funcionários/prestadores
    - Aprovadores de payables
    - Dados bancários para pagamento
- **Localização:** [src/modules/collaborators](https://markdownlivepreview.com/src/modules/collaborators)

**Financiers (Financiadores)**

- **Entidades:** `Financier`
- **Relacionamento:** 1:N com Receivables
- **Localização:** [src/modules/financiers](https://markdownlivepreview.com/src/modules/financiers)

**Partner States / Municipalities (Estados/Municípios Parceiros)**

- **Entidades:** `PartnerState`, `PartnerMunicipality`
- **Uso:** Vinculação com Budgets
- **Localização:** [src/modules/partner-states](https://markdownlivepreview.com/src/modules/partner-states), [src/modules/partner-municipalities](https://markdownlivepreview.com/src/modules/partner-municipalities)

### **Módulos de Cartão de Crédito**

**CreditCard (Cartões de Crédito)**

- **Responsabilidade:** Gestão de cartões corporativos
- **Entidades:** `CreditCard`, `CardMovimentation`
- **Características:**
    - Movimentações vinculadas a installments
    - Geração de PDF de movimentações
    - Controle de limite e saldo
- **Localização:** [src/modules/creditCard](https://markdownlivepreview.com/src/modules/creditCard)

### **Módulos de Relatórios**

**Reports (Relatórios)**

- **Responsabilidade:** Geração de relatórios financeiros complexos
- **Tipos de Relatórios:**
    - **Position (Posição):** Snapshot financeiro em data específica
    - **Cashflow (Fluxo de Caixa):** Projeção de entradas/saídas
    - **Analysis (Análise):** Comparativo realizado vs planejado
    - **Realized (Realizado):** Execução orçamentária
    - **General (Geral):** Visão consolidada
    - **NoContract (Sem Contrato):** Payables/receivables sem contrato
- **Formatos:** PDF, CSV
- **Localização:** [src/modules/reports](https://markdownlivepreview.com/src/modules/reports)

**Statistics (Estatísticas)**

- **Responsabilidade:** KPIs e métricas para dashboard
- **Métricas:**
    - Total a pagar/receber por período
    - Status de contratos
    - Aprovações pendentes
    - Saldos bancários consolidados
- **Localização:** [src/modules/statistics](https://markdownlivepreview.com/src/modules/statistics)

### **Módulos Administrativos**

**Users (Usuários)**

- **Entidades:** `User`
- **Características:**
    - Autenticação JWT
    - Flag `massApprovalPermission` para aprovação em massa
    - Vinculação com BudgetPlan via ShareBudgetPlan
- **Localização:** [src/modules/users](https://markdownlivepreview.com/src/modules/users)

**Auth (Autenticação)**

- **Estratégias:**
    - **JWT:** Principal para API
    - **Basic (Share):** Compartilhamento de orçamentos
    - **Basic (Options):** Endpoints de configuração
- **Entidades:** `ForgotPassword`
- **Localização:** [src/modules/auth](https://markdownlivepreview.com/src/modules/auth)

**History (Histórico)**

- **Responsabilidade:** Audit trail de contratos
- **Entidades:** `History`
- **Tipos de Ação:** `INSERT`, `UPDATE`, `DELETE`
- **Localização:** [src/modules/history](https://markdownlivepreview.com/src/modules/history)

**Files (Arquivos)**

- **Responsabilidade:** Gerenciamento de uploads
- **Entidades:** `Files`
- **Tipos:** Contratos, payables, receivables, modelos
- **Storage:** File system local
- **Localização:** [src/modules/files](https://markdownlivepreview.com/src/modules/files)

**Categorization (Categorização)**

- **Responsabilidade:** Categorização de transações bancárias
- **Entidades:** `Categorization`
- **Tipos:** `PAYABLE`, `RECEIVABLE`
- **Uso:** Mapeamento automático em bank reconciliation
- **Localização:** [src/modules/categorization](https://markdownlivepreview.com/src/modules/categorization)

**Financial Manager (Gestor Financeiro)**

- **Responsabilidade:** Cron jobs para gestão automática
- **Tarefas:**
    - **1h AM:** Marca contas vencidas (overdue)
    - **3h AM:** Gerencia vigência de contratos
- **Localização:** [src/modules/financialManager](https://markdownlivepreview.com/src/modules/financialManager)

**Import Excel (Importação de Planilhas)**

- **Responsabilidade:** Importação em massa via XLSX
- **Suporte:** Payables, receivables, contracts
- **Localização:** [src/modules/import-excel](https://markdownlivepreview.com/src/modules/import-excel)

**Seeding (Dados Iniciais)**

- **Responsabilidade:** População inicial do banco
- **Execução:** Automática no bootstrap da aplicação
- **Localização:** [src/modules/seed](https://markdownlivepreview.com/src/modules/seed)

---

## **2. Arquitetura de Comunicação Entre Módulos**

### **2.1 Event-Driven Architecture**

O sistema utiliza `@nestjs/event-emitter` para comunicação assíncrona desacoplada entre módulos.

### **Mapa de Eventos**

| **Evento** | **Emissor** | **Listener** | **Payload** | **Propósito** |
| --- | --- | --- | --- | --- |
| `budgetPlan.duplicated` | BudgetPlansService | BudgetsService | `{budgetPlanId, oldBudgetPlanId}` | Duplicar budgets ao copiar plano |
| `budgetPlan.duplicated-budgets` | CostCentersService | BudgetsService | `{budgetPlanId, oldBudgetPlanId}` | Atualizar cost centers após duplicação |
| `budgetPlans.update` | BudgetsService | BudgetPlansService | `{budgetPlanId, userId}` | Recalcular totais do plano |
| `budgetPlans.process-value` | BudgetsService | BudgetPlansService | `{budgetPlanId}` | Processar valores agregados |
| `budget.duplicated` | BudgetsService | BudgetResultsService | `{budgetId, oldBudgetId}` | Copiar resultados mensais |
| `budgets.process-value` | BudgetResultsService | BudgetsService | `{budgetId}` | Atualizar totais do orçamento |
| `CHECK_PAYABLE` | BankReconciliationService | PayableService | `{itemId, installmentId}` | Verificar se payable deve ir para PAID |
| `CHECK_RECEIVABLE` | BankReconciliationService | ReceivablesService | `{itemId, installmentId}` | Verificar se receivable deve ir para RECEIVED |
| `RESTORE_PAYABLE_STATUS` | BankReconciliationService | PayableService | `{itemId, isOverdue}` | Reverter status ao deletar conciliação |
| `RESTORE_RECEIVABLE_STATUS` | BankReconciliationService | ReceivablesService | `{itemId, isOverdue}` | Reverter status ao deletar conciliação |

### **Padrões de Eventos**

**Evento de Duplicação em Cascade:**

```tsx
// BudgetPlansService emite
await this.eventEmitter.emit("budgetPlan.duplicated", {
  budgetPlanId: newPlanId,
  oldBudgetPlanId: originalPlanId
});

// BudgetsService escuta e duplica budgets
@OnEvent('budgetPlan.duplicated')
async handleDuplication(payload: DuplicateBudgetPlanPayload) {
  // Lógica de duplicação
}

```

**Evento de Recalculo de Valores:**

```tsx
// BudgetResultsService emite após mudança
this.eventEmitter.emit("budgets.process-value", {
  budgetId: result.budgetId
});

// BudgetsService escuta e recalcula totais
@OnEvent('budgets.process-value')
async handleProcessValue(payload: {budgetId: number}) {
  // Recalcula valores agregados
}

```

**Evento de Conciliação Bancária:**

```tsx
// BankReconciliationService emite após match
await this.eventEmitter.emit("CHECK_PAYABLE", {
  itemId: payableId,
  installmentId: installmentId
});

// PayableService verifica se todas installments foram pagas
@OnEvent('CHECK_PAYABLE')
async checkPayableStatus(payload: {itemId, installmentId}) {
  // Se todas pagas → PAID
  // Se alguma concluded → CONCLUDED
}

```

### **2.2 Dependências Diretas (Injeção de Serviços)**

### **Dependências Circulares (Resolvidas com forwardRef)**

| **Módulo A** | **Módulo B** | **Razão** |
| --- | --- | --- |
| PayableService | ApprovalsService | Payables cria aprovações; Aprovações atualizam status do payable |
| BudgetPlansService | BudgetsService | Planos criam budgets; Budgets atualizam totais do plano |
| BudgetPlansService | CostCentersService | CostCenters vinculados a plano; Plano duplica centros de custo |
| BudgetsService | BudgetResultsService | Budgets criam results; Results atualizam budget |

**Exemplo de Resolução:**

```tsx
// PayableService
constructor(
  @Inject(forwardRef(() => ApprovalsService))
  private approvalService: ApprovalsService,
) {}

// ApprovalsService
constructor(
  @Inject(forwardRef(() => PayableService))
  private payableService: PayableService,
) {}

```

### **Grafo de Dependências Principais**

```
PayableService
├── ApprovalsService (circular)
├── InstallmentsService
├── UsersService
├── CardMovService (circular)
└── CategorizationService

ContractsService
├── InstallmentsService
├── ReceivablesService
├── PayableService
└── HistoryService

BankReconciliationService
├── AccountsService
├── InstallmentsService
├── ApiBradescoService
└── CategorizationService

BudgetsService
├── BudgetPlansService (circular)
├── BudgetResultsService (circular)
└── CostCentersService (circular)
```

---

## **3. Fluxos Críticos e Workflows**

### **3.1 Workflow de Aprovação de Payables**

**Fluxo Completo:**

```
1. CREATE PAYABLE
   └─> PayableService.create()
       ├─> Status: APPROVING
       ├─> Valida duplicação
       ├─> Cria Categorization
       └─> ApprovalsService.generateApprovals()
           ├─> Gera senhas únicas para cada aprovador
           ├─> Cria registros de Approval (colaboradores)
           ├─> Adiciona aprovadores de massa (usuários com flag)
           └─> Envia emails para TODOS aprovadores

2. APPROVE/REJECT
   └─> ApprovalsService.approve(id, {password, approved})
       ├─> Valida credenciais (senha)
       ├─> Verifica se já foi aprovado
       ├─> Se approved=true:
       │   ├─> Marca aprovação como aprovada
       │   ├─> Verifica se 100% aprovado
       │   └─> Se sim: PayableService.approvePayable()
       │       └─> Status: APPROVED
       └─> Se approved=false:
           ├─> Marca como rejeitada
           └─> PayableService.rejectPayable()
               └─> Status: REJECTED

3. PAYMENT
   └─> Exportar CNAB ou marcar como pago manualmente
       └─> Status: PAID

4. BANK RECONCILIATION
   └─> BankReconciliationService.create()
       ├─> Match com installment
       ├─> Emite CHECK_PAYABLE event
       └─> PayableService escuta e verifica
           └─> Se todas installments pagas: Status: CONCLUDED

```

**Pontos Críticos:**

- **Senhas únicas:** Cada aprovação tem senha diferente para rastreabilidade
- **Aprovação 100%:** Payable só vai para APPROVED quando TODOS aprovarem
- **Aprovação em massa:** Usuários com `massApprovalPermission` podem aprovar múltiplos payables
- **Emails:** Enviados em paralelo com `Promise.all()`

**Localização:** [src/modules/payables/services/approval.service.ts](https://markdownlivepreview.com/src/modules/payables/services/approval.service.ts:33-94)

### **3.2 Workflow de Contratos**

**Fluxo Completo:**

```
1. CREATE CONTRACT
   └─> ContractsService.create()
       ├─> Gera código sequencial
       ├─> Status: PENDING
       └─> Retorna ID

2. UPLOAD SIGNED DOCUMENT
   └─> ContractsService.update()
       └─> Status: SIGNED

3. AUTOMATIC ACTIVATION (Cron 3h AM)
   └─> ContractsService.manageContractsVigency() [@Cron('0 3 * * *')]
       ├─> Para cada contrato SIGNED:
       │   └─> Se startDate <= hoje: Status: ONGOING
       ├─> Para cada contrato ONGOING:
       │   └─> Se endDate < hoje: Status: FINISHED
       └─> Usa @UseInterceptors(TransactionInterceptor)

4. CREATE INSTALLMENTS (manual ou automático)
   └─> InstallmentsService.generateInstallmentsPayables()
       └─> Cria N parcelas vinculadas ao contrato

5. FINISH CONTRACT
   └─> Status: FINISHED
       ├─> Atualiza installments relacionadas
       └─> Cria History record se for aditivo

```

**Aditivos Contratuais:**

- Relacionamento: `parentId` aponta para contrato pai
- Código: Sequencial dentro do contrato pai (001, 002...)
- History: Audit trail completo de mudanças

**Pontos Críticos:**

- **Cron Job:** Executa em transação para garantir atomicidade
- **Vigência Automática:** Sistema autônomo para ativar/finalizar contratos
- **Relacionamento com Installments:** Cascade de atualizações

**Localização:** [src/modules/contracts/services/contracts.service.ts](https://markdownlivepreview.com/src/modules/contracts/services/contracts.service.ts:1-100)

### **3.3 Workflow de Conciliação Bancária**

**Fluxo Completo:**

```
1. FETCH BANK STATEMENT
   └─> ApiBradescoService.getStatement()
       ├─> Gera token OAuth (TokenService)
       ├─> Gera HMAC header (HeaderService)
       └─> Retorna transações do período

2. AUTOMATIC MATCHING
   └─> BankReconciliationService.create()
       ├─> Busca installment pendente pelo valor
       ├─> Valida data (não pode ser antes do vencimento)
       ├─> Se match encontrado:
       │   ├─> Cria BankReconciliation
       │   ├─> Atualiza installment: CONCLUDED
       │   ├─> Atualiza saldo da conta
       │   └─> Emite evento CHECK_PAYABLE/CHECK_RECEIVABLE
       └─> Se não encontrado:
           └─> Categorização manual necessária

3. EVENT HANDLING
   └─> PayableService.checkPayableStatus() [@OnEvent('CHECK_PAYABLE')]
       ├─> Busca todas installments do payable
       ├─> Se todas CONCLUDED: Status: CONCLUDED
       └─> Senão se todas PAID: Status: PAID

4. DELETE RECONCILIATION (estorno)
   └─> BankReconciliationService.deleteConciliation()
       ├─> Remove reconciliação
       ├─> Reverte saldo da conta
       ├─> Restaura installment: PENDING
       └─> Emite RESTORE_PAYABLE_STATUS
           └─> PayableService restaura status anterior

```

**Lógica de Match:**

- Compara valor exato da transação bancária com installment
- Valida que data da transação >= data de vencimento
- Usa Categorization para mapear tipos de transação

**Pontos Críticos:**

- **Atomicidade:** Todas operações em try/catch com rollback
- **Eventos Finally:** Emite eventos mesmo em caso de erro para garantir consistência
- **Restauração de Status:** Ao deletar, recalcula se estava overdue

**Localização:** [src/modules/bank-reconciliation/bank-reconciliation.service.ts](https://markdownlivepreview.com/src/modules/bank-reconciliation/bank-reconciliation.service.ts:150-225)

### **3.4 Workflow de Orçamento (Budget Planning)**

**Fluxo Completo:**

```
1. CREATE BUDGET PLAN
   └─> BudgetPlansService.create()
       ├─> Status: PLANNING
       ├─> Vincula com Program
       └─> Retorna ID

2. CREATE COST CENTERS
   └─> CostCentersService.create()
       └─> Vincula com BudgetPlan

3. CREATE BUDGETS (por estado/município)
   └─> BudgetsService.create()
       ├─> Emite 'budgetPlans.update'
       └─> BudgetPlansService recalcula totais

4. CREATE BUDGET RESULTS (detalhamento mensal)
   └─> BudgetResultsService.create()
       ├─> Valores mensais planejados
       ├─> Emite 'budgets.process-value'
       └─> BudgetsService recalcula totais

5. DUPLICATE BUDGET PLAN (ano anterior → atual)
   └─> BudgetPlansService.duplicate()
       ├─> Emite 'budgetPlan.duplicated'
       ├─> BudgetsService duplica budgets
       │   └─> Para cada budget:
       │       ├─> Emite 'budget.duplicated'
       │       └─> BudgetResultsService duplica results
       └─> CostCentersService atualiza referências

6. SHARE BUDGET PLAN
   └─> ShareBudgetPlansService.share()
       ├─> Cria ShareBudgetPlan para usuário
       └─> Envia email com credenciais Basic Auth

```

**Cascade de Duplicação:**

```
BudgetPlan (2024) → BudgetPlan (2025)
  ↓ evento
Budgets (2024) → Budgets (2025)
  ↓ evento
BudgetResults (2024) → BudgetResults (2025)
  ↓ evento
CostCenters atualizam budgetPlanId

```

**Pontos Críticos:**

- **Eventos em Cascade:** Duplicação propaga por toda hierarquia
- **Recalculos Automáticos:** Cada mudança em results recalcula budget, que recalcula plan
- **forwardRef:** Necessário devido a dependências circulares

**Localização:** [src/modules/budgets/services/budgets.service.ts](https://markdownlivepreview.com/src/modules/budgets/services/budgets.service.ts:1-100)

---

## **4. Integrações Externas**

### **4.1 Integração Bradesco API**

**Arquitetura:**

```
ApiBradescoService
├── TokenService (OAuth token management)
├── HeaderService (HMAC-SHA256 signature)
└── HttpService (HTTP client wrapper)

```

**Fluxo de Autenticação:**

```
1. TokenService.getToken()
   ├─> Busca token no banco (cache)
   ├─> Se expirado ou não existe:
   │   ├─> GenerateJWSService.generate() (JSON Web Signature)
   │   ├─> POST /oauth/token com JWS
   │   ├─> Salva novo token no banco
   │   └─> Retorna token
   └─> Retorna token válido

2. HeaderService.generateHeader(token, endpoint, params)
   ├─> Monta payload: endpoint + params
   ├─> Gera HMAC-SHA256 signature
   ├─> Headers:
   │   ├─> Authorization: Bearer {token}
   │   ├─> X-Brad-Signature: {hmac}
   │   ├─> X-Brad-Nonce: {random}
   │   ├─> X-Brad-Timestamp: {timestamp}
   │   └─> X-Brad-Algorithm: SHA256
   └─> Retorna headers

3. HttpService.get(url, params, headers)
   └─> Executa requisição HTTP

```

**Endpoints Utilizados:**

| **Endpoint** | **Método** | **Parâmetros** | **Resposta** | **Uso** |
| --- | --- | --- | --- | --- |
| `/oauth/token` | POST | JWS | `{access_token, expires_in}` | Autenticação |
| `/v1/contas/fornecimento/saldos` | GET | `{agencia, conta, digito}` | `{saldoCC: {...}}` | Saldo da conta |
| `/v1/contas/fornecimento/extratos` | GET | `{agencia, conta, digito, dataInicio, dataFim}` | `{lancamentos: [...]}` | Extrato bancário |

**Características Técnicas:**

- **Token Caching:** Tokens armazenados em banco para reutilização
- **HMAC Signature:** Toda requisição assinada com SHA256
- **Nonce:** Número aleatório para evitar replay attacks
- **Retry Logic:** Em caso de 401, renova token e tenta novamente
- **Error Handling:** `BadGatewayException` com mensagem amigável

**Pontos Críticos:**

- **Credenciais:** Armazenadas em variáveis de ambiente
- **Expiração:** Token expira em X segundos (configurável)
- **Rate Limiting:** API Bradesco tem limites de requisições

**Localização:**

- [src/modules/apiBradesco/apiBradesco.service.ts](https://markdownlivepreview.com/src/modules/apiBradesco/apiBradesco.service.ts:1-73)
- [src/modules/token/token.service.ts](https://markdownlivepreview.com/src/modules/token/token.service.ts)
- [src/modules/token/generateJWS.service.ts](https://markdownlivepreview.com/src/modules/token/generateJWS.service.ts)

### **4.2 CNAB 240 - Sistema de Arquivos Bancários**

**Arquitetura:**

```
src/common/gateways/cnab/
├── remessa.gateway.ts (Geração de arquivos de remessa)
├── retorno.gateway.ts (Processamento de retorno)
├── layout/
│   ├── Rules.ts (Definição de campos)
│   └── Bradesco/
│       ├── ArquivoHeader.ts
│       ├── ArquivoTrailing.ts
│       ├── Pagamento/
│       │   ├── LoteHeader.ts
│       │   ├── LoteTrailing.ts
│       │   ├── SegmentoA.ts (DOC/TED)
│       │   ├── SegmentoB.ts (Complemento)
│       │   ├── SegmentoJ.ts (Boleto)
│       │   └── SegmentoBPix.ts (PIX)
│       └── Conciliacao/
│           └── Conciliacao.ts
└── fieldConfigToZodSchema.ts (Validação Zod)

```

**Estrutura CNAB 240:**

```
Arquivo
├── Arquivo Header (1 linha)
├── Lote 1
│   ├── Lote Header (1 linha)
│   ├── Segmento A (dados do pagamento)
│   ├── Segmento B (complemento - dados do favorecido)
│   └── Lote Trailing (totalizador)
├── Lote 2...
└── Arquivo Trailing (totalizador geral)

```

**Fluxo de Remessa (Pagamentos):**

```
1. ExportCnabService.exportPayables(payableIds[])
   ├─> Busca payables com relacionamentos
   ├─> Agrupa por conta bancária (1 lote por conta)
   └─> Para cada lote:
       ├─> RemessaGateway.processRemessa()
       │   ├─> Valida campos com Zod schema
       │   ├─> Formata dados conforme Rules
       │   ├─> Arquivo Header: dados da empresa
       │   ├─> Lote Header: tipo de pagamento
       │   ├─> Segmento A: valor, data, banco favorecido
       │   ├─> Segmento B: dados do fornecedor (CPF/CNPJ, nome, endereço)
       │   ├─> Segmento J: (se boleto) código de barras
       │   ├─> Segmento PIX: (se PIX) chave PIX
       │   ├─> Lote Trailing: total do lote
       │   └─> Arquivo Trailing: total geral
       ├─> Gera arquivo .REM
       └─> (Opcional) Upload via SFTP

2. TransferFileSftpGateway.upload(file)
   ├─> Conecta via SSH2
   └─> Upload para pasta remota do Bradesco

```

**Fluxo de Retorno (Confirmações):**

```
1. (Manual ou automático) Download arquivo .RET
   └─> TransferFileSftpGateway.download()

2. RetornoGateway.processRetorno(fileContent)
   ├─> Parse linha por linha
   ├─> Identifica tipo: Header/Lote/Segmento/Trailer
   ├─> Extrai dados:
   │   ├─> Número do documento (identifierCode)
   │   ├─> Status do pagamento
   │   └─> Data de efetivação
   └─> Retorna array de processados

3. (Manual) Atualiza payables conforme status
   └─> Se confirmado: marca como PAID

```

**Validações Implementadas:**

| **Campo** | **Validação** | **Regra** |
| --- | --- | --- |
| Tamanho | Zod string length | Exato conforme layout (ex: 30 chars) |
| Tipo | Zod enum | Valores permitidos (ex: '01', '03', '41') |
| Obrigatório | Zod required | Campos não podem ser null/undefined |
| Formato | Regex/padding | Zeros à esquerda, espaços à direita |
| CPF/CNPJ | Custom validator | Apenas números, 11 ou 14 dígitos |
| Valor | Centavos | Multiplicado por 100, sem decimais |

**Tipos de Pagamento Suportados:**

| **Código** | **Tipo** | **Segmentos** | **Campos Críticos** |
| --- | --- | --- | --- |
| 01 | TED | A + B | Banco, agência, conta, valor |
| 03 | DOC | A + B | Banco, agência, conta, valor |
| 41 | Boleto | A + J | Código de barras |
| 45 | PIX | A + PIX | Chave PIX, tipo de chave |

**Pontos Críticos:**

- **Layout Exato:** Cada campo tem posição e tamanho fixos
- **Validação Rígida:** Zod schema rejeita qualquer desvio do layout
- **Encoding:** ASCII, sem acentos (remove-accents)
- **Sequenciais:** Cada linha tem número sequencial único
- **Totalizadores:** Valores devem bater entre lote e arquivo

**Localização:**

- [src/common/gateways/cnab/remessa.gateway.ts](https://markdownlivepreview.com/src/common/gateways/cnab/remessa.gateway.ts:1-80)
- [src/common/gateways/cnab/layout/Rules.ts](https://markdownlivepreview.com/src/common/gateways/cnab/layout/Rules.ts)
- [src/modules/payables/services/export-cnab.service.ts](https://markdownlivepreview.com/src/modules/payables/services/export-cnab.service.ts)

### **4.3 SFTP File Transfer**

**Arquitetura:**

```tsx
// TransferFileSftpGateway
├── SSH2 Connection
├── Observable-based async handling
└── Methods:
    ├── upload(localPath, remotePath)
    ├── download(remotePath, localPath)
    └── list(remotePath)

```

**Configuração:**

```
SFTP_HOST=ftp.bradesco.com.br
SFTP_PORT=22
SFTP_USERNAME=user
SFTP_PASSWORD=pass
SFTP_REMOTE_PATH=/cnab/remessa

```

**Fluxo:**

```
1. Connect via SSH2
2. SFTP subsystem
3. Upload/Download
4. Disconnect

```

**Uso:**

- Upload de arquivos CNAB remessa
- Download de arquivos CNAB retorno
- Download de extratos bancários

**Localização:** [src/common/gateways/transfer-file-sftp](https://markdownlivepreview.com/src/common/gateways/transfer-file-sftp)

### **4.4 Sistema de Emails**

**Provedor:** SMTP (Nodemailer)

**Tipos de Email:**

| **Evento** | **Template** | **Destinatários** | **Dados** |
| --- | --- | --- | --- |
| Novo usuário | Welcome | Usuário | Username, senha temporária |
| Reset senha | Password Reset | Usuário | Token de reset |
| Payable criado | Approval Request | Aprovadores | Identifier code, senha de aprovação |
| Payable aprovado | Approval Success | Criador | Identifier code |
| Payable rejeitado | Approval Rejected | Criador | Identifier code, motivo |
| Budget compartilhado | Budget Shared | Usuário convidado | Link, credenciais |
| CSV gerado | CSV Download | Solicitante | Link de download |
| Colaborador registrado | Employee Welcome | Colaborador | Link para completar cadastro |

**Características:**

- Templates HTML via template strings
- Envio assíncrono (não bloqueia request)
- `Promise.all()` para múltiplos destinatários
- Retry em caso de falha (3 tentativas)

**Configuração:**

```
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=email@domain.com
SMTP_PASS=password
SMTP_FROM=noreply@domain.com

```

**Localização:** [src/mails](https://markdownlivepreview.com/src/mails)

---

## **5. Arquitetura de Dados**

### **5.1 Estratégia de Banco de Dados**

**ORM:** TypeORM **Database:** MySQL **Connection Pooling:** 20 conexões simultâneas

**Base Classes:**

```tsx
// AbstractEntity<T>
export abstract class AbstractEntity<T> {
  @PrimaryGeneratedColumn()
  id: number;

  @CreateDateColumn()
  createdAt: Date;

  @UpdateDateColumn()
  updatedAt: Date;
}

// BaseRepository<T>
export class BaseRepository<T> extends Repository<T> {
  async _create(data: DeepPartial<T>): Promise<T> {
    const entity = this.create(data);
    return await this.save(entity);
  }
  // ... métodos comuns
}

```

**Padrão de Repository:**

- Todos os métodos prefixados com `_` (ex: `_create`, `_findById`)
- Convenção para distinguir de métodos TypeORM nativos
- Encapsulamento de queries complexas

### **5.2 Relacionamentos Principais**

**Contratos e Parcelas:**

```
Contracts (1) ──< (N) Installments
Installments (1) ──< (1) Payables
Installments (1) ──< (1) Receivables
Installments (1) ──< (1) CardMovimentation

```

**Aprovações:**

```
Payables (1) ──< (N) Approvals
Approvals (N) ──> (1) Collaborators (aprovadores manuais)
Approvals (N) ──> (1) Users (aprovadores de massa)

```

**Orçamento:**

```
Program (1) ──< (N) BudgetPlan
BudgetPlan (1) ──< (N) Budget
BudgetPlan (1) ──< (N) CostCenter
Budget (1) ──< (N) BudgetResult (12 meses)
Budget (N) ──> (1) PartnerState | PartnerMunicipality

```

**Conciliação:**

```
BankReconciliation (1) ──> (1) BankRecordApi (transação do banco)
BankReconciliation (1) ──> (1) Installments (registro interno)
BankReconciliation (N) ──> (1) Accounts (conta bancária)

```

**Parceiros:**

```
Contracts (N) ──> (1) Supplier | Collaborator | Financier
Payables (N) ──> (1) Supplier | Collaborator
Receivables (N) ──> (1) Financier

```

### **5.3 Índices e Performance**

**Índices Críticos:**

```sql
-- Payables
INDEX idx_payables_status (payableStatus)
INDEX idx_payables_duedate (dueDate)
INDEX idx_payables_identifier (identifierCode)

-- Installments
INDEX idx_installments_status (installmentStatus)
INDEX idx_installments_duedate (dueDate)
INDEX idx_installments_type (installmentType)

-- Contracts
INDEX idx_contracts_status (contractStatus)
INDEX idx_contracts_dates (startDate, endDate)

-- Approvals
INDEX idx_approvals_payable (payableId)
INDEX idx_approvals_status (approved)

```

**Query Optimization:**

- Uso de `QueryBuilder` para queries complexas
- Paginação via `nestjs-typeorm-paginate`
- Eager loading seletivo (não usar relations por padrão)
- Soft deletes com flag `deleted_at`

### **5.4 Valores Monetários**

**Padrão:** BIGINT em centavos

```tsx
// Correto
totalValue: 10050 // R$ 100,50

// Conversão
const reais = centavos / 100;
const centavos = Math.round(reais * 100);

```

**Razão:** Evita problemas de precisão com floats

**Colunas Monetárias:**

- `totalValue`, `liquidValue`, `taxValue` (Payables/Receivables)
- `plannedValue`, `realizedValue` (BudgetResult)
- `balance` (Accounts)
- `transactionAmount` (BankRecordApi)

### **5.5 Migrations**

**Localização:** [src/database/migrations](https://markdownlivepreview.com/src/database/migrations)

**Comandos:**

```bash
yarn mg:generate  # Gera migration baseada em mudanças de entities
yarn mg:run       # Executa migrations pendentes
yarn mg:revert    # Reverte última migration

```

**Execução Automática:** Migrations rodam no bootstrap da aplicação

**Convenção de Nomes:**

```
{timestamp}-{description}.ts
Exemplo: 1635789012345-CreatePayablesTable.ts

```

---

## **6. Segurança e Autenticação**

### **6.1 Estratégias de Autenticação**

**JWT Authentication (Principal):**

```tsx
// Guard
@UseGuards(JwtAuthGuard)
@Controller('payables')

// Extração do usuário
@Get()
async findAll(@GetUser() user: User) {
  // user disponível via decorator
}

```

**Configuração:**

```
JWT_SECRET=sua-chave-secreta
JWT_SECONDS_EXPIRE=3600  # 1 hora

```

**Payload JWT:**

```tsx
{
  sub: userId,
  email: user.email,
  iat: timestamp,
  exp: timestamp + JWT_SECONDS_EXPIRE
}

```

**Basic Authentication (Dual):**

1. **ShareBasicStrategy:**
    - Uso: Compartilhamento de budget plans
    - Credenciais: email + token único
    - Validação: ShareBudgetPlan table
2. **OptionsBasicStrategy:**
    - Uso: Endpoints de configuração
    - Credenciais: usuário/senha específica
    - Validação: Variáveis de ambiente

**Approval Authentication:**

- Credenciais: identifierCode + password
- Senha única gerada por aprovação
- Validação: Approvals table
- Sem JWT/Basic (validação direta)

### **6.2 Autorização**

**Role-Based:**

```tsx
// User entity
massApprovalPermission: boolean // Pode aprovar em massa

```

**Resource-Based:**

```tsx
// ShareBudgetPlan
userId: number
budgetPlanId: number
// Usuário só acessa budgets compartilhados com ele

```

**Guards Customizados:**

- `JwtAuthGuard`: Valida token JWT
- `ShareBasicGuard`: Valida compartilhamento de budget
- `OptionsBasicGuard`: Valida acesso a configurações

### **6.3 Validação de Dados**

**Framework:** class-validator + class-transformer

**Validadores Customizados:**

| **Decorator** | **Validação** | **Uso** |
| --- | --- | --- |
| `@IsValidCPFOrCNPJ()` | CPF ou CNPJ válido | Suppliers, Collaborators |
| `@BancaryOrPixDataExists()` | Dados bancários ou PIX obrigatório | Contracts, Suppliers |
| `@IsValidBarcode()` | Código de barras válido | Payables (boleto) |
| `@IsValidPixKey()` | Chave PIX válida | Contracts, Payables |

**Global Validation Pipe:**

```tsx
// main.ts
app.useGlobalPipes(
  new ValidationPipe({
    whitelist: true, // Remove propriedades não definidas
    forbidNonWhitelisted: true, // Erro se propriedade extra
    transform: true, // Transforma tipos automaticamente
    exceptionFactory: (errors) => {
      // Custom error format
    },
  }),
);

```

### **6.4 Tratamento de Erros**

**Custom Exceptions:**

```tsx
// Payables
export class CreatingPayableError extends InternalServerErrorException
export class PayableNotFoundError extends NotFoundException
export class ForbiddenApprovalError extends ForbiddenException

// Padrão
export class {Domain}{Action}Error extends {HttpException}

```

**Global Exception Filters:**

1. **HttpExceptionFilter:**
    - Captura todas HttpException
    - Formata resposta padronizada
    - Log de erros
2. **ImportExcelExceptionFilter:**
    - Específico para importação em massa
    - Retorna linha com erro
    - Detalhamento de campos inválidos

**Logging:**

```tsx
private readonly logger = new Logger(ServiceName.name);

this.logger.log('Mensagem de info');
this.logger.error('Mensagem de erro', stackTrace);
this.logger.warn('Mensagem de aviso');

```

---

## **7. Tarefas Agendadas (Cron Jobs)**

### **7.1 Gestão de Contratos**

**Cron:** `0 3 * * *` (3h AM diariamente)

**Service:** ContractsService.manageContractsVigency()

**Localização:** [src/modules/contracts/services/contracts.service.ts](https://markdownlivepreview.com/src/modules/contracts/services/contracts.service.ts)

**Lógica:**

```tsx
@Cron('0 3 * * *')
@UseInterceptors(TransactionInterceptor)
async manageContractsVigency() {
  const today = new Date();

  // Ativar contratos assinados
  const signedContracts = await this.contractsRepository._findByStatus(
    ContractStatus.SIGNED
  );

  for (const contract of signedContracts) {
    if (isSameDay(contract.startDate, today) ||
        isBefore(contract.startDate, today)) {
      await this.contractsRepository._update(contract.id, {
        contractStatus: ContractStatus.ONGOING
      });
    }
  }

  // Finalizar contratos expirados
  const ongoingContracts = await this.contractsRepository._findByStatus(
    ContractStatus.ONGOING
  );

  for (const contract of ongoingContracts) {
    if (isBefore(contract.endDate, today)) {
      await this.contractsRepository._update(contract.id, {
        contractStatus: ContractStatus.FINISHED
      });
      // Atualiza installments relacionadas
    }
  }
}

```

**Proteções:**

- `@UseInterceptors(TransactionInterceptor)`: Rollback em caso de erro
- Try/catch com logging detalhado
- Não interrompe em caso de erro individual

### **7.2 Contas Vencidas**

**Cron:** `0 1 * * *` (1h AM diariamente)

**Service:** FinancialManagerService.manageOverdueAccounts()

**Localização:** [src/modules/financialManager/services/financialManager.service.ts](https://markdownlivepreview.com/src/modules/financialManager/services/financialManager.service.ts)

**Lógica:**

```tsx
@Cron('0 1 * * *')
async manageOverdueAccounts() {
  const today = startOfDay(new Date());

  // Installments vencidas
  const overdueInstallments = await this.installmentsRepository._find({
    where: {
      dueDate: LessThan(today),
      installmentStatus: InstallmentStatus.PENDING
    }
  });

  const ids = overdueInstallments.map(i => i.id);
  await this.installmentsService.markManyAsOverdue(ids);

  // Payables vencidos
  const payableIds = overdueInstallments
    .filter(i => i.payableId)
    .map(i => i.payableId);
  await this.payableService.markManyAsOverdue(payableIds);

  // Receivables vencidos
  const receivableIds = overdueInstallments
    .filter(i => i.receivableId)
    .map(i => i.receivableId);
  await this.receivablesService.markManyAsOverdue(receivableIds);
}

```

**Impacto:**

- Atualiza status para `OVERDUE`
- Afeta relatórios e dashboards
- Base para cálculo de juros/multas

### **7.3 Extração de Saldo CNAB (Opcional)**

**Cron:** Configurável (ex: a cada 6h)

**Service:** ExtractBalanceCnabService

**Localização:** [src/modules/accounts/extract-balance-cnab.service.ts](https://markdownlivepreview.com/src/modules/accounts/extract-balance-cnab.service.ts)

**Lógica:**

- Baixa arquivo de saldo via SFTP
- Processa arquivo CNAB 240
- Atualiza saldo de contas

---

## **8. Pontos Críticos e Considerações**

### **8.1 Transações de Banco de Dados**

**TransactionInterceptor:**

```tsx
@Injectable()
export class TransactionInterceptor implements NestInterceptor {
  async intercept(context: ExecutionContext, next: CallHandler) {
    const queryRunner = dataSource.createQueryRunner();
    await queryRunner.connect();
    await queryRunner.startTransaction();

    try {
      const result = await next.handle().toPromise();
      await queryRunner.commitTransaction();
      return result;
    } catch (error) {
      await queryRunner.rollbackTransaction();
      throw error;
    } finally {
      await queryRunner.release();
    }
  }
}

```

**Uso:**

```tsx
@UseInterceptors(TransactionInterceptor)
async criticalOperation() {
  // Toda operação aqui é transacional
}

```

**Aplicado em:**

- Cron jobs (contratos, overdue)
- Aprovação de payables
- Conciliação bancária
- Duplicação de budget plans

### **8.2 Consistência de Dados**

**Event-Driven Consistency:**

- Eventos garantem propagação de mudanças
- Listeners isolados com try/catch
- Failure de um listener não afeta emissor
- Eventos emitidos em finally block para garantir execução

**Exemplo:**

```tsx
try {
  // Operação principal
} catch (error) {
  // Tratamento
} finally {
  // Eventos sempre emitidos
  await this.eventEmitter.emit('CHECK_PAYABLE', payload);
}

```

**Status Consistency:**

| **Entidade** | **Status** | **Trigger de Mudança** |
| --- | --- | --- |
| Payables | APPROVING → APPROVED | 100% aprovações concluídas |
| Payables | APPROVED → PAID | Todas installments pagas |
| Payables | PAID → CONCLUDED | Todas installments conciliadas |
| Receivables | PENDING → RECEIVED | Todas installments recebidas |
| Contracts | SIGNED → ONGOING | startDate <= today |
| Contracts | ONGOING → FINISHED | endDate < today |
| Installments | PENDING → OVERDUE | dueDate < today |

### **8.3 Performance e Escalabilidade**

**Connection Pool:**

- 20 conexões simultâneas
- Timeout: 60 segundos
- Reconexão automática

**Paginação:**

```tsx
import { paginate } from 'nestjs-typeorm-paginate';

await paginate(repository, {
  page,
  limit,
  route: '/api/payables'
});

```

**Eager Loading:**

- Evitar `relations` em queries grandes
- Usar `QueryBuilder` com LEFT JOIN seletivos
- Carregar relações sob demanda

**Query Optimization:**

```tsx
// Evitar
const payables = await this.find({ relations: ['contract', 'supplier', ...] });

// Preferir
const payables = await this.createQueryBuilder('p')
  .leftJoinAndSelect('p.supplier', 's')
  .where('p.status = :status', { status })
  .getMany();

```

**File Processing:**

- Streams para arquivos grandes
- Processamento em chunks (Excel, CSV)
- Limite de upload: 10MB

### **8.4 Segurança de Dados Financeiros**

**Valores Monetários:**

- Sempre em centavos (BIGINT)
- Validação de range (min: 0, max: 999999999999)
- Conversão explícita (não automática)

**Auditoria:**

- History module para contratos
- Logs detalhados em operações críticas
- Tracking de usuário em mudanças (createdBy, updatedBy)

**Validação de CPF/CNPJ:**

```tsx
@IsValidCPFOrCNPJ()
document: string;

```

**Dados Bancários:**

```tsx
@BancaryOrPixDataExists()
// Valida que tem dados bancários OU PIX

```

### **8.5 Dependências Circulares**

**Identificadas e Resolvidas:**

```tsx
// PayableService ↔ ApprovalsService
constructor(
  @Inject(forwardRef(() => ApprovalsService))
  private approvalService: ApprovalsService,
) {}

// BudgetPlansService ↔ BudgetsService
constructor(
  @Inject(forwardRef(() => BudgetPlansService))
  private budgetPlansService: BudgetPlansService,
) {}

// PayableService ↔ CardMovService
constructor(
  @Inject(forwardRef(() => CardMovService))
  private cardMovService: CardMovService,
) {}

```

**Padrão:**

1. Identificar dependência circular
2. Usar `forwardRef()` em ambos os lados
3. Documentar razão da dependência
4. Considerar refatoração futura (extrair lógica compartilhada)

### **8.6 Error Handling Strategy**

**Camadas de Tratamento:**

1. **Controller Layer:**
    - Valida entrada (ValidationPipe)
    - Captura exceptions de serviço
    - Retorna HTTP status adequado
2. **Service Layer:**
    - Try/catch em operações críticas
    - Throw custom exceptions
    - Log detalhado de erros
3. **Repository Layer:**
    - Deixa erros TypeORM propagarem
    - Não faz tratamento (responsabilidade do service)
4. **Global Layer:**
    - HttpExceptionFilter captura todas exceptions
    - Formata resposta consistente
    - Log centralizado

**Exemplo:**

```tsx
// Service
try {
  await this.repository._create(data);
} catch (error) {
  this.logger.error('Error creating payable', error);
  throw new CreatingPayableError();
}

// Global Filter
catch (exception: HttpException) {
  const response = {
    statusCode: exception.getStatus(),
    message: exception.message,
    timestamp: new Date().toISOString(),
  };
  return response;
}

```

### **8.7 CNAB Critical Points**

**Validação Rígida:**

- Zod schema para todos os campos
- Rejeição imediata de dados inválidos
- Mensagem de erro com campo específico

**Sequenciais:**

- Cada linha tem número único e sequencial
- Deve ser mantido entre lotes
- Reset em novo arquivo

**Encoding:**

- ASCII puro (sem UTF-8)
- Remove acentos (biblioteca remove-accents)
- Padding: zeros à esquerda (numérico), espaços à direita (alfanumérico)

**Campos Críticos:**

```
- Agência/Conta: Zeros à esquerda, sem dígito verificador separado
- Valor: Em centavos, sem separador decimal
- Data: DDMMAAAA
- CPF/CNPJ: Zeros à esquerda, 11 ou 14 dígitos
- Código de Barras: 44 ou 47 dígitos
- Chave PIX: Validar tipo (CPF/CNPJ/Email/Phone/Random)

```

**Totalizadores:**

- Soma de valores deve bater (lote vs arquivo)
- Quantidade de registros deve bater
- Validação antes de gerar arquivo

---

## **9. Estrutura de Diretórios**

```
src/
├── app.module.ts                    # Módulo raiz
├── main.ts                          # Bootstrap + Swagger
│
├── modules/                         # 28 módulos de negócio
│   ├── payables/
│   │   ├── entities/
│   │   │   ├── payable.entity.ts
│   │   │   └── approval.entity.ts
│   │   ├── services/
│   │   │   ├── payable.service.ts
│   │   │   ├── approval.service.ts
│   │   │   └── export-cnab.service.ts
│   │   ├── repositories/
│   │   │   ├── payable-repository.ts
│   │   │   └── approval-repository.ts
│   │   ├── dto/
│   │   ├── errors/
│   │   ├── validations/
│   │   ├── payable.module.ts
│   │   └── payable.controller.ts
│   │
│   ├── receivables/
│   ├── contracts/
│   ├── installments/
│   ├── budget-plans/
│   ├── budgets/
│   ├── cost-centers/
│   ├── accounts/
│   ├── bank-reconciliation/
│   ├── apiBradesco/
│   ├── token/
│   ├── suppliers/
│   ├── collaborators/
│   ├── financiers/
│   ├── creditCard/
│   ├── reports/
│   ├── statistics/
│   ├── users/
│   ├── auth/
│   ├── history/
│   ├── files/
│   ├── categorization/
│   ├── programs/
│   ├── partner-states/
│   ├── partner-municipalities/
│   ├── financialManager/
│   ├── import-excel/
│   └── seed/
│
├── common/                          # Recursos compartilhados
│   ├── decorators/
│   │   ├── GetUser.decorator.ts
│   │   ├── GetBudgetPlanId.decorator.ts
│   │   └── validators/
│   │       ├── IsValidCPFOrCNPJ.ts
│   │       └── BancaryOrPixDataExists.ts
│   ├── guards/
│   │   ├── JwtAuthGuard.ts
│   │   ├── ShareBasicGuard.ts
│   │   └── OptionsBasicGuard.ts
│   ├── interceptors/
│   │   └── TransactionInterceptor.ts
│   ├── middleware/
│   │   └── LogsMiddleware.ts
│   ├── filters/
│   │   ├── HttpExceptionFilter.ts
│   │   └── ImportExcelExceptionFilter.ts
│   ├── pipes/
│   │   └── ParseNumericIdPipe.ts
│   ├── gateways/
│   │   ├── cnab/
│   │   │   ├── remessa.gateway.ts
│   │   │   ├── retorno.gateway.ts
│   │   │   ├── layout/
│   │   │   │   ├── Rules.ts
│   │   │   │   └── Bradesco/
│   │   │   └── types.ts
│   │   └── transfer-file-sftp/
│   │       └── transfer-file-sftp.gateway.ts
│   ├── utils/
│   │   ├── generate-csv.ts
│   │   ├── generate-password-username.ts
│   │   ├── parseMonetaryToNumber.ts
│   │   └── filterContracts.ts
│   ├── mappers/
│   │   └── csv/
│   ├── errors/
│   │   └── InternalServerError.ts
│   ├── events/
│   │   └── payloads/
│   └── enums/
│       └── EventsEnums.ts
│
├── config/                          # Configurações
│   └── typeorm/
│       ├── configuration.ts
│       └── dbConnection.ts
│
├── database/                        # Database layer
│   ├── typeorm/
│   │   ├── abstract.entity.ts
│   │   └── base-repository.ts
│   ├── migrations/
│   └── database.module.ts
│
├── mails/                           # Email service
│   ├── index.ts
│   └── templates/
│
└── public/                          # Static files

```

---

## **10. Configuração e Deploy**

### **10.1 Variáveis de Ambiente**

```
#

```

### **10.2 Scripts de Build e Deploy**

```bash
# Desenvolvimento
yarn start:dev          # Hot reload
yarn start:debug        # Debug mode

# Produção
yarn build              # Compila para dist/
yarn start:prod         # Executa build

# Testes
yarn test               # Unit tests
yarn test:watch         # Watch mode
yarn test:cov           # Coverage
yarn test:e2e           # E2E tests

# Database
yarn mg:generate        # Gera migration
yarn mg:run             # Executa migrations
yarn mg:revert          # Reverte migration

# Code Quality
yarn lint               # ESLint
yarn format             # Prettier

```

### **10.3 Deploy Checklist**

1. **Pré-Deploy:**
    - [ ]  Rodar testes: `yarn test`
    - [ ]  Build sem erros: `yarn build`
    - [ ]  Migrations testadas em staging
    - [ ]  Backup do banco de dados
    - [ ]  Variáveis de ambiente configuradas
2. **Deploy:**
    - [ ]  Pull do repositório
    - [ ]  `yarn install --production`
    - [ ]  `yarn build`
    - [ ]  `yarn mg:run` (migrations)
    - [ ]  Restart da aplicação
    - [ ]  Verificar logs de startup
3. **Pós-Deploy:**
    - [ ]  Verificar health check (`/`)
    - [ ]  Testar endpoints críticos
    - [ ]  Verificar logs de erro
    - [ ]  Monitorar cron jobs (3h e 1h)
    - [ ]  Validar integrações externas (Bradesco, SFTP)
4. **Rollback (se necessário):**
    - [ ]  Restore do backup do banco
    - [ ]  `yarn mg:revert` (reverter migrations)
    - [ ]  Deploy da versão anterior
    - [ ]  Verificar integridade dos dados

### **10.4 Monitoramento**

**Logs:**

- Aplicação: stdout/stderr (capturado por PM2/Docker)
- Database: TypeORM logging configurável
- Cron Jobs: Logger específico com timestamps

**Métricas Importantes:**

- Taxa de aprovação de payables
- Tempo médio de conciliação bancária
- Taxa de sucesso de CNAB exports
- Erros de integração Bradesco API
- Duração de cron jobs

**Alertas:**

- Falha em cron jobs
- Erro de integração Bradesco > 5 min
- Taxa de erro de API > 5%
- Database connection pool esgotado

---

## **11. Documentação Adicional**

### **11.1 Swagger/OpenAPI**

**URL:** `/api` (quando aplicação rodando)

**Configuração:** [src/main.ts](https://markdownlivepreview.com/src/main.ts)

**Features:**

- Todos endpoints documentados
- Schemas de DTOs
- Exemplos de request/response
- Autenticação JWT integrada

### **11.2 Arquivos de Referência**

- [cnab-README.md](https://markdownlivepreview.com/cnab-README.md) - Documentação CNAB 240
- [package.json](https://markdownlivepreview.com/package.json) - Dependências e scripts

### **11.3 Tecnologias e Versões**

```json
{
  "@nestjs/common": "^9.0.0",
  "@nestjs/typeorm": "^9.0.0",
  "typeorm": "^0.3.0",
  "mysql2": "^2.3.0",
  "@nestjs/jwt": "^9.0.0",
  "@nestjs/passport": "^9.0.0",
  "@nestjs/schedule": "^2.0.0",
  "@nestjs/event-emitter": "^1.0.0",
  "class-validator": "^0.13.0",
  "class-transformer": "^0.5.0",
  "zod": "^3.20.0",
  "lodash": "^4.17.0",
  "date-fns": "^2.29.0",
  "nodemailer": "^6.9.0",
  "jspdf": "^2.5.0",
  "xlsx": "^0.18.0",
  "ssh2": "^1.11.0"
}

```

---

## **12. Conclusão**

Este ERP Financeiro Backend é um sistema robusto e complexo que demonstra padrões avançados de arquitetura:

**Pontos Fortes:**

- Arquitetura modular clara e bem organizada
- Event-driven architecture para desacoplamento
- Integração completa com sistema bancário
- Sistema de aprovações multi-nível robusto
- Processamento de arquivos CNAB 240 completo
- Automação via cron jobs para gestão autônoma

**Complexidades Gerenciadas:**

- Dependências circulares resolvidas com forwardRef
- Consistência de dados via eventos e transações
- Valores monetários precisos (centavos)
- Múltiplas estratégias de autenticação
- Validação rigorosa de dados financeiros

**Escalabilidade:**

- Connection pooling configurado
- Paginação em todas listagens
- Query optimization com QueryBuilder
- Event-driven para operações assíncronas

Este documento serve como referência técnica completa para desenvolvedores que trabalham ou irão trabalhar no projeto.