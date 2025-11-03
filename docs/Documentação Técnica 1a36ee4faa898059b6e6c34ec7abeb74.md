# Documentação Técnica

Responsável: Jonathan Rodrigues

## 📝 Introdução

O **indfour** é um sistema orientado aos princípios da Indústria 4.0 com ambição de evoluir para um **MES (Manufacturing Execution System)** completo, focado em **coleta, análise e apoio à tomada de decisões** no ambiente fabril. O sistema integra duas fontes centrais de informação:

- **Chão de fábrica**: coleta automática de dados de **extrusoras** via **Modbus TCP** (Controlplast e Vizuri), abrangendo variáveis operacionais (ex.: velocidade de cada rosca, valores programados e produzidos) e **eventos de alarme** (ex.: falta de material por rosca, gravímetro, etc.).
- **Gestão de produção (PCP)**: integração com a **API do Datasul (TOTVS)** para obtenção de dados de **empresas**, **ordens de produção** planejadas e executadas, incluindo valores de planejado x produzido e marcos de **início** e **término** das ordens.

Com essas informações unificadas, o indfour realiza o **cálculo diário de OEE** (Overall Equipment Effectiveness) **por máquina e por empresa**, oferecendo visibilidade objetiva sobre disponibilidade, desempenho e qualidade. A aplicação dispõe de **páginas de configuração** (usuários, empresas, alarmes, tags, máquinas, grupos de tags) e **telas de visualização**(dados das máquinas em tempo quase real, OEE e alarmes), formando a base para monitoramento operacional e análise gerencial.

---

## 🎯 Objetivo do Projeto

1. **Coleta automatizada do chão de fábrica** via **Modbus TCP** das extrusoras (Controlplast e Vizuri), abrangendo variáveis de processo e estados.
2. **Integração com a API Datasul (TOTVS)** para sincronizar dados de **empresas** e **ordens de produção**(planejamento e execução), incluindo planejado, produzido, rejeitado, início e fim.
3. **Cálculo diário do OEE por máquina e por empresa**, seguindo a metodologia OEE (consolidando disponibilidade, performance e qualidade).
4. **Gestão de cadastros**: usuários, empresas, máquinas, alarmes, **tags** e **grupos de tags**, permitindo padronização e governança dos dados.
5. **Visualização operacional e gerencial**: telas para acompanhamento de **dados de máquina**, **indicadores de OEE** e **alarmes**, com foco em diagnósticos rápidos e priorização de ações.
6. **Rastreabilidade de eventos e alarmes**, garantindo histórico confiável para análises e auditorias internas.
7. **Escalabilidade e extensibilidade** do sistema para inclusão de novas máquinas, variáveis e regras de cálculo, preservando a **configuração parametrizável**.
8. **Confiabilidade e segurança dos dados**, assegurando consistência entre chão de fábrica e PCP e resguardando acessos por perfis de usuário.

---

## 🔗 Links

GIt: [https://bitbucket.org/going2-mobile/indfour-diamond/src/main/](https://bitbucket.org/going2-mobile/indfour-diamond/src/main/)
[https://bitbucket.org/going2-mobile/indfour-daimond-persist-data/src/main/](https://bitbucket.org/going2-mobile/indfour-daimond-persist-data/src/main/)
[https://bitbucket.org/going2-mobile/oee-system/src/master/](https://bitbucket.org/going2-mobile/oee-system/src/main/)

Cloud: Não há. Está em VMs disponibilizadas pelo cliente por meio de acesso via VPN (DEV: 10.71.10.47 | HOMOLOG: 10.71.10.54)
Url Prod: 10.71.10.54:3000

---

## 🏗 Arquitetura do Sistema

- **Backend:** Node.js com NestJS e RabbitMQ.
- **Frontend:** Next.js com Shadcn e tailwindcss.
- **Banco de Dados:** SQL Server com TypeORM.
- **Infraestrutura: pm2**.

📌 **Diagrama de Arquitetura:**

---

![image.png](image%2016.png)

## 🚀 Tecnologias Utilizadas

Nestjs com TypeORM, RabbitMQ, Nextjs com Shadcn UI e Tailwind CSS, Microsoft SQL Server e PM2

---

## 🛠 Instalação e Configuração

### 📦 Instalação:

### Preparação da máquina com os softwares necessários:

1. Instale o NodeJS na máquina
2. Instale o RabbitMQ na máquina e Erlang (necessário para funcionamento do RabbitMQ)
3. Crie um banco SQL Server (o banco está no 10.71.10.27)
4. Instale o pm2 na máquina

### ✅ Pré-requisitos:

Minimo de 8GB

Máquina com minimo de 8 workers (quanto mais workers melhor a capacidade e velocidade de coleta do sistema pois podemos configurar quantas máquinas rodam por worker)

### ⚙️ Configuração do `.env`:

### Backend - Collector

```bash

```

### Backend - Persist Data

```bash
DATABASE_URL="mssql://indfour_tst:Y@gbRuWiy@10.71.10.27:50601/indfour_homolog?encrypt=true&trustServerCertificate=true"
PORT=3333
AMQP_URL=amqp://guest:guest@10.71.10.54:5672
EXCHANGE_NAME=indfour
ROUTING_KEY=1234
```

### Frontend

```bash
NEXT_PUBLIC_API_URL=http://10.71.10.54:3001 
```

### 🏗 Rodando o projeto:

### Backend - Collector:

- Baixe o repo do git [https://bitbucket.org/going2-mobile/indfour-diamond/src/main/](https://bitbucket.org/going2-mobile/indfour-diamond/src/main/)
- Execute o comando de instalação dos pacotes e após isso compile o programa:
    
    ```bash
     npm install --legacy-peer-deps
     npm run build
    ```
    
- Deixe o programa rodando automaticamente no Windows Server utilizando pm2:
    
    ```bash
    
    pm2 start dist/main.js --name 'collector'
    pm2 save
    pm2 list
    ```
    

### Backend - Persist Data:

- Baixe o repo do git [https://bitbucket.org/going2-mobile/indfour-daimond-persist-data/src/main/](https://bitbucket.org/going2-mobile/indfour-daimond-persist-data/src/main/)
- Execute o comando de instalação dos pacotes e após isso compile o programa:
    
    ```bash
     npm install --legacy-peer-deps
     npm run build
    ```
    
- Deixe o programa rodando automaticamente no Windows Server utilizando pm2:
    
    ```bash
    
    pm2 start dist/main.js --name 'persist-data'
    pm2 save
    pm2 list
    ```
    

### Frontend:

- Baixe o repo do git [https://bitbucket.org/going2-mobile/oee-system/src/master/](https://bitbucket.org/going2-mobile/oee-system/src/master/)
- Execute o comando de instalação dos pacotes e após isso compile o programa:
    
    ```bash
     npm install --legacy-peer-deps
     npm run build
    ```
    
- Deixe o programa rodando automaticamente no Windows Server utilizando pm2:
    
    ```bash
    
    pm2 start
    pm2 save
    pm2 list
    ```
    

### Logs:

Os logs das aplicações podem ser vistos usando o comando:

```bash
pm2 logs collector
pm2 logs persist-data
pm2 logs diamond
```

---

## 🗄 Banco de Dados

📌 **Diagrama de Entidades e Relacionamentos (ER)**

![master - indfour_homolog - dbo.png](master_-_indfour_homolog_-_dbo.png)

---

## 🔌 Endpoints da API

Documente os endpoints da API REST.

## USERS

- API
    
    ### 🚀 **Usuários - Listar**
    
    - **Rota:** `GET /users`
    - **Response (200 OK):**
        
        ```json
        
        [
          {
            "id": 1,
            "name": "Maria Silva",
            "email": "maria@email.com",
            "phone": "11988887777",
            "company": 5,
            "department": 12,
            "access-level": 3,
            "permissions": [
              5,
              7
            ],
            "confirmed": true,
        	  "changePasswordAfterLoginEmail": true,
        	  "changePasswordAfterLoginUsername": false,
        	  "changePasswordAfterLoginEnrollment": true,
        	  "enableEmail": true
          },
          {
            "id": 2,
            "name": "João Souza",
            "email": "joao@email.com",
            "phone": "21977776666",
            "company": 7,
            "department": 9,
            "access-level": 2,
            "permissions": [
              7
            ],
            "confirmed": false,
        	  "changePasswordAfterLoginEmail": false,
        	  "changePasswordAfterLoginUsername": false,
        	  "changePasswordAfterLoginEnrollment": false,
        	  "enableEmail": true
          }
        ]
        
        ```
        
    
    ### 🚀 **Usuários - Detalhar**
    
    - **Rota:** `GET /users/:id`
    - **Response (200 OK):**
        
        ```json
        
        {
          "id": 1,
          "name": "Maria Silva",
          "email": "maria@email.com",
          "phone": "11988887777",
          "company": 5,
          "department": 12,
          "access-level": 3,
          "permissions": [
            5,
            7
          ],
          "confirmed": true,
          "changePasswordAfterLoginEmail": true,
          "changePasswordAfterLoginUsername": false,
          "changePasswordAfterLoginEnrollment": true,
          "enableEmail": true
        }
        
        ```
        
    
    ### 🚀 **Usuários - Criar**
    
    - **Rota:** `POST /users`
    - **Request Body:**
        
        ```json
        
        {
          "name": "Maria Silva",
          "username": "mariasilva",
          "enrollment": "mariasilva",
          "email": "maria@email.com",
          "phone": "11988887777",
          "company": 5,
          "department": 12,
          "access-level": 3,
          "permissions": [
            5,
            7
          ],
          "password": "1234",
          "passwordUsername": "qwert",
          "passwordEnrollment": "4321",
          "changePasswordAfterLoginEmail": true,
          "changePasswordAfterLoginUsername": false,
          "changePasswordAfterLoginEnrollment": true,
          "enableEmail": true
        }
        
        ```
        
    - **Response (201 Created):**
        
        ```json
        
        {
          "id": 1,
          "name": "Maria Silva",
          "username": "mariasilva",
          "enrollment": "mariasilva",
          "email": "maria@email.com",
          "phone": "11988887777",
          "company": 5,
          "department": 12,
          "access-level": 3,
          "permissions": [
            5,
            7
          ],
          "changePasswordAfterLoginEmail": true,
          "changePasswordAfterLoginUsername": false,
          "changePasswordAfterLoginEnrollment": true,
          "enableEmail": true
        }
        
        ```
        
    
    ### 🚀 **Usuários - Atualizar**
    
    - **Rota:** `PUT /users/:id`
    - **Request Body:**
        
        ```json
        
        {
          "name": "Maria Silva",
          "username": "mariasilva",
          "enrollment": "mariasilva",
          "email": "maria@email.com",
          "phone": "11988887777",
          "company": 5,
          "department": 12,
          "access-level": 3,
          "permissions": [
            5,
            7
          ],
          "changePasswordAfterLoginEmail": true,
          "changePasswordAfterLoginUsername": false,
          "changePasswordAfterLoginEnrollment": true,
          "enableEmail": true
        }
        
        ```
        
    - **Response (200 OK):**
        
        ```json
        
        {
          "id": 1,
          "name": "Maria Silva",
          "email": "maria@email.com",
          "phone": "11988887777",
          "company": 5,
          "department": 12,
          "access-level": 3,
          "permissions": [
            5,
            7
          ],
          "changePasswordAfterLoginEmail": true,
          "changePasswordAfterLoginUsername": false,
          "changePasswordAfterLoginEnrollment": true,
          "enableEmail": true
        }
        
        ```
        
    
    ### 🚀 **Usuários - Excluir**
    
    - **Rota:** `DELETE /users/:id`
    - **Response (200 OK):**
        
        ```json
        
        {
          "affected": 1
        }
        
        ```
        

## AUTHENTICATION

- API
    
    ### 🚀 **Autenticação - Checar sessão**
    
    - **Rota:** `GET /auth/check`
    - **Response (200 OK):**
        
        ```json
        
        {
          "userId": 1,
          "level": "admin",
          "companyId": 5,
          "companyCode": "02"
        }
        
        ```
        
    
    ---
    
    ### 🚀 **Autenticação - Desbloquear usuário**
    
    - **Rota:** `POST /auth/unlock`
    - **Request Body:**
        
        ```json
        
        {
          "id": 1
        }
        
        ```
        
    - **Response (200 OK):**
        
        ```json
        
        {
          "message": "Usuario desbloqueado com sucesso"
        }
        
        ```
        
    
    ---
    
    ### 🚀 **Autenticação - Confirmar conta**
    
    - **Rota:** `POST /auth/confirm/:token`
    - **Parâmetros de Rota:**
        - `token` (string): token de confirmação enviado por e-mail.
    - **Response (200 OK):**
        
        ```json
        
        {
          "message": "Conta confirmada com sucesso"
        }
        
        ```
        
    
    ---
    
    ### 🚀 **Autenticação - Validar token de confirmação**
    
    - **Rota:** `GET /auth/validate/:token`
    - **Parâmetros de Rota:**
        - `token` (string): token de confirmação.
    - **Response (200 OK):**
        
        ```json
        
        {
          "message": "Valid token"
        }
        
        ```
        
    
    ---
    
    ### 🚀 **Autenticação - Definir senha**
    
    - **Rota:** `POST /auth/set-password`
    - **Request Body:**
        
        ```json
        
        {
          "token": "abcdef123456",
          "password": "NovaSenha@123",
          "mode": "email"
        }
        
        ```
        
        - `mode` (string): "email" | "username" | "enrollment" — indica qual credencial terá a senha definida.
    - **Response (200 OK):**
        
        ```json
        
        {
          "message": "Senha definida com sucesso"
        }
        
        ```
        
    
    ---
    
    ### 🚀 **Autenticação - Login por e-mail**
    
    - **Rota:** `POST /auth/login/email`
    - **Request Body:**
        
        ```json
        
        {
          "email": "usuario@email.com",
          "password": "senha123"
        }
        
        ```
        
    - **Response (200 OK):**
        
        ```json
        json
        CopiarEditar
        {
          "access_token": "eyJhbGciOiJI...",
          "changePasswordAfterLogin": false,
          "code": "c0nf1rmT0k3nOpc"
        }
        
        ```
        
    
    ---
    
    ### 🚀 **Autenticação - Login por username**
    
    - **Rota:** `POST /auth/login/username`
    - **Request Body:**
        
        ```json
        
        {
          "username": "maria.silva",
          "password": "senha123"
        }
        
        ```
        
    - **Response (200 OK):**
        
        ```json
        
        {
          "access_token": "eyJhbGciOiJI...",
          "changePasswordAfterLogin": false,
          "code": "c0nf1rmT0k3nOpc"
        }
        
        ```
        
    
    ---
    
    ### 🚀 **Autenticação - Login por matrícula**
    
    - **Rota:** `POST /auth/login/enrollment`
    - **Request Body:**
        
        ```json
        
        {
          "enrollment": "000123",
          "password": "senha123"
        }
        
        ```
        
    - **Response (200 OK):**
        
        ```json
        
        {
          "access_token": "eyJhbGciOiJI...",
          "changePasswordAfterLogin": false,
          "code": "c0nf1rmT0k3nOpc"
        }
        
        ```
        
    
    ---
    
    ### 🚀 **Autenticação - Reenviar confirmação de conta**
    
    - **Rota:** `POST /auth/resend-confirmation`
    - **Request Body:**
        
        ```json
        
        {
          "email": "usuario@email.com"
        }
        
        ```
        
    - **Response (200 OK):**
        
        ```json
        
        {
          "message": "E-mail de confirmação enviado"
        }
        
        ```
        

## COMPANY

- API
    
    ### 🚀 **Empresas - Listar**
    
    - **Rota:** `GET /companies`
    - **Query Params (opcional):**
        - `shortName` (string): filtra por nome curto exato.
    - **Response (200 OK):**
        
        ```json
        
        [
          {
            "id": 1,
            "name": "ACME Indústria",
            "shortName": "ACME",
            "departments": [
              { "id": 10, "name": "Produção" },
              { "id": 11, "name": "Qualidade" }
            ]
          },
          {
            "id": 2,
            "name": "Beta Plásticos",
            "shortName": "BETA",
            "departments": [
              { "id": 20, "name": "Manutenção" }
            ]
          }
        ]
        
        ```
        
    
    > Notas:
    > 
    > - Usuários **não-admin** recebem apenas a empresa associada ao seu `companyId`.
    > - O retorno inclui os **departments** relacionados.
    
    ---
    
    ### 🚀 **Empresas - Detalhar**
    
    - **Rota:** `GET /companies/:id`
    - **Parâmetros de Rota:**
        - `id` (number): ID da empresa.
    - **Response (200 OK):**
        
        ```json
        
        {
          "id": 1,
          "name": "ACME Indústria",
          "shortName": "ACME",
          "departments": [
            { "id": 10, "name": "Produção" },
            { "id": 11, "name": "Qualidade" }
          ]
        }
        
        ```
        
    
    ---
    
    ### 🚀 **Empresas - Criar**
    
    - **Rota:** `POST /companies`
    - **Permissão:** `ADMIN`
    - **Request Body:**
        
        ```json
        
        {
          "name": "ACME Indústria",
          "departments": [10, 11]
        }
        
        ```
        
        - `name` (string): Nome da empresa.
        - `departments` (number\[]): IDs de departamentos a vincular (opcional).
    - **Response (201 Created):**
        
        ```json
        
        {
          "id": 1,
          "name": "ACME Indústria",
          "departments": [
            { "id": 10, "name": "Produção" },
            { "id": 11, "name": "Qualidade" }
          ]
        }
        
        ```
        
    
    ---
    
    ### 🚀 **Empresas - Atualizar**
    
    - **Rota:** `PUT /companies/:id`
    - **Permissão:** `ADMIN`
    - **Parâmetros de Rota:**
        - `id` (number): ID da empresa.
    - **Request Body (campos opcionais):**
        
        ```json
        
        {
          "name": "ACME Indústria e Comércio",
          "departments": [10, 12]
        }
        
        ```
        
        - `name` (string): Novo nome.
        - `departments` (number\[]): IDs de departamentos a associar.
    - **Response (200 OK):**
        
        ```json
        
        {
          "id": 1,
          "name": "ACME Indústria e Comércio",
          "departments": [
            { "id": 10, "name": "Produção" },
            { "id": 12, "name": "Logística" }
          ]
        }
        
        ```
        
    
    ---
    
    ### 🚀 **Empresas - Excluir**
    
    - **Rota:** `DELETE /companies/:id`
    - **Permissão:** `ADMIN`
    - **Parâmetros de Rota:**
        - `id` (number): ID da empresa.
    - **Response (200 OK):**
        
        ```json
        
        {
          "affected": 1
        }
        
        ```
        
    
    ---
    
    > Observações gerais
    > 
    > - Todas as respostas de listagem/detalhe incluem `departments` já populados (relation carregada).
    > - `departments` no **request** aceita apenas IDs (números).

## ACCESS LEVEL

- API
    
    ### 🚀 **Níveis de Acesso - Listar**
    
    - **Rota:** `GET /access-levels`
    - **Response (200 OK):**
        
        ```json
        
        [
          { "id": 1, "level": "Admin" },
          { "id": 2, "level": "Supervisor" },
          { "id": 3, "level": "Operador" }
        ]
        
        ```
        
    
    ---
    
    ### 🚀 **Níveis de Acesso - Detalhar**
    
    - **Rota:** `GET /access-levels/:id`
    - **Parâmetros de Rota:**
        - `id` (number): ID do nível de acesso.
    - **Response (200 OK):**
        
        ```json
        
        { "id": 2, "level": "Supervisor" }
        
        ```
        
    
    ---
    
    ### 🚀 **Níveis de Acesso - Criar**
    
    - **Rota:** `POST /access-levels`
    - **Permissão:** `ADMIN`
    - **Request Body:**
        
        ```json
        
        {
          "level": "Operador"
        }
        
        ```
        
    - **Response (201 Created):**
        
        ```json
        
        { "id": 4, "level": "Operador" }
        
        ```
        
    
    ---
    
    ### 🚀 **Níveis de Acesso - Atualizar**
    
    - **Rota:** `PUT /access-levels/:id`
    - **Permissão:** `ADMIN`
    - **Parâmetros de Rota:**
        - `id` (number): ID do nível de acesso.
    - **Request Body:**
        
        ```json
        
        {
          "level": "Supervisor"
        }
        
        ```
        
    - **Response (200 OK):**
        
        ```json
        
        { "id": 2, "level": "Supervisor" }
        
        ```
        
    
    ---
    
    ### 🚀 **Níveis de Acesso - Excluir**
    
    - **Rota:** `DELETE /access-levels/:id`
    - **Permissão:** `ADMIN`
    - **Parâmetros de Rota:**
        - `id` (number): ID do nível de acesso.
    - **Response (200 OK):**
        
        ```json
        
        {
          "affected": 1
        }
        
        ```
        
    
    ---
    
    > Notas:
    > 
    > - Os endpoints de **criação**, **atualização** e **exclusão** exigem o papel `ADMIN` via decorator `@Roles(Role.ADMIN)`.
    > - As respostas não incluem relações com usuários; o recurso contém apenas `id` e `level`. Se quiser retornar usuários associados, podemos ajustar o serviço para carregar `relations`.

## DEPARTMENTS

- API
    
    ### 🚀 **Departamentos - Listar**
    
    - **Rota:** `GET /departments`
    - **Response (200 OK):**
        
        ```json
        
        [
          {
            "id": 10,
            "name": "Produção",
            "company": { "id": 1, "name": "ACME Indústria" }
          },
          {
            "id": 11,
            "name": "Qualidade",
            "company": { "id": 1, "name": "ACME Indústria" }
          }
        ]
        
        ```
        
    
    > Notas: O serviço carrega a relação company nas listagens.
    > 
    
    ---
    
    ### 🚀 **Departamentos - Detalhar**
    
    - **Rota:** `GET /departments/:id`
    - **Parâmetros de Rota:**
        - `id` (number): ID do departamento.
    - **Response (200 OK):**
        
        ```json
        
        {
          "id": 10,
          "name": "Produção",
          "company": { "id": 1, "name": "ACME Indústria" }
        }
        
        ```
        
    
    ---
    
    ### 🚀 **Departamentos - Criar**
    
    - **Rota:** `POST /departments`
    - **Request Body:**
        
        ```json
        
        {
          "name": "Logística",
          "company": 1
        }
        
        ```
        
        - `name` (string): Nome do departamento.
        - `company` (number | object): ID da empresa **ou** objeto `{ "id": number }`.
    - **Response (201 Created):**
        
        ```json
        
        {
          "id": 12,
          "name": "Logística",
          "company": { "id": 1, "name": "ACME Indústria" }
        }
        
        ```
        
    
    ---
    
    ### 🚀 **Departamentos - Atualizar**
    
    - **Rota:** `PUT /departments/:id`
    - **Parâmetros de Rota:**
        - `id` (number): ID do departamento.
    - **Request Body (parcial):**
        
        ```json
        
        {
          "name": "Logística e Suprimentos",
          "company": 1
        }
        
        ```
        
    - **Response (200 OK):**
        
        ```json
        
        {
          "affected": 1
        }
        
        ```
        
    
    > Nota: O service utiliza repository.update, que retorna um UpdateResult (expondo affected). Caso prefira retornar o recurso atualizado, podemos ajustar para carregar e devolver a entidade após o update.
    > 
    
    ---
    
    ### 🚀 **Departamentos - Excluir**
    
    - **Rota:** `DELETE /departments/:id`
    - **Parâmetros de Rota:**
        - `id` (number): ID do departamento.
    - **Response (200 OK):**
        
        ```json
        
        {
          "affected": 1
        }
        
        ```
        
    
    ---
    
    > Observações Gerais
    > 
    > - As entidades possuem relações: `Department.company` (ManyToOne) e `Department.users` (OneToMany), porém apenas `company` é carregada nas listagens.
    > - No **request**, o campo `company` pode ser apenas o **ID** (número) ou um objeto `{ "id": number }`.

## TAG GROUP

- API
    
    ### 🚀 **Grupos de Tags - Listar**
    
    - **Rota:** `GET /tag-groups`
    - **Response (200 OK):**
        
        ```json
        
        [
          {
            "id": 1,
            "name": "ControlPlast",
            "tags": [
              { "id": 101, "name": "Start" },
              { "id": 102, "name": "Stop" }
            ]
          },
          {
            "id": 2,
            "name": "Energia",
            "tags": [
              { "id": 201, "name": "Tensao" },
              { "id": 202, "name": "Corrente" }
            ]
          }
        ]
        
        ```
        
    
    > Notas:
    > 
    > - A listagem retorna os grupos **com a relação `tags` carregada**.
    
    ---
    
    ### 🚀 **Grupos de Tags - Detalhar**
    
    - **Rota:** `GET /tag-groups/:id`
    - **Parâmetros de Rota:**
        - `id` (number): ID do grupo.
    - **Response (200 OK):**
        
        ```json
        
        {
          "id": 1,
          "name": "ControlPlast",
          "tags": [
            { "id": 101, "name": "Start" },
            { "id": 102, "name": "Stop" }
          ]
        }
        
        ```
        
    
    ---
    
    ### 🚀 **Grupos de Tags - Criar**
    
    - **Rota:** `POST /tag-groups`
    - **Request Body (mínimo):**
        
        ```json
        
        {
          "name": "ControlPlast"
        }
        
        ```
        
    - **Request Body (com tags novas - cascade):**
        
        ```json
        
        {
          "name": "Energia",
          "tags": [
            { "name": "Tensao" },
            { "name": "Corrente" }
          ]
        }
        
        ```
        
    - **Request Body (associando tags existentes por ID):**
        
        ```json
        
        {
          "name": "Produção",
          "tags": [
            { "id": 301 },
            { "id": 302 }
          ]
        }
        
        ```
        
    - **Response (201 Created):**
        
        ```json
        
        {
          "id": 3,
          "name": "Energia",
          "tags": [
            { "id": 401, "name": "Tensao" },
            { "id": 402, "name": "Corrente" }
          ]
        }
        
        ```
        
    
    ---
    
    ### 🚀 **Grupos de Tags - Atualizar**
    
    - **Rota:** `PUT /tag-groups/:id`
    - **Parâmetros de Rota:**
        - `id` (number): ID do grupo.
    - **Request Body (parcial):**
        
        ```json
        
        {
          "name": "Energia e Utilidades",
          "tags": [ { "id": 401 }, { "id": 403 } ]
        }
        
        ```
        
    - **Response (200 OK):**
        
        ```json
        
        {
          "id": 3,
          "name": "Energia e Utilidades",
          "tags": [
            { "id": 401, "name": "Tensao" },
            { "id": 403, "name": "FatorPotencia" }
          ]
        }
        
        ```
        
    
    ---
    
    ### 🚀 **Grupos de Tags - Excluir**
    
    - **Rota:** `DELETE /tag-groups/:id`
    - **Parâmetros de Rota:**
        - `id` (number): ID do grupo.
    - **Response (200 OK):**
        
        ```json
        
        {}
        
        ```
        
    
    > Observações gerais
    > 
    > - A entidade `TagGroup` possui os campos: `id` (number), `name` (string) e relação `tags: Tag[]` (OneToMany, `cascade: true`).
    > - `findOne` e `findAll` retornam os grupos **com `tags`**. O `update` retorna o recurso atualizado. O `delete` responde **sem corpo**.

## MACHINE

- API
    
    ### 🚀 **Máquinas - Listar**
    
    - **Rota:** `GET /machines`
    - **Query Params (opcional):**
        - `companyId` (number): Somente **ADMIN** pode usar para filtrar por empresa específica.
    - **Comportamento de acesso:**
        - Usuários **não-ADMIN**: a listagem é **sempre** restrita à empresa do usuário; se enviar `companyId` diferente, retorna **403 Forbidden**.
        - **ADMIN**: sem filtro retorna todas; com `companyId`, retorna apenas daquela empresa.
    - **Response (200 OK):**
        
        ```json
        
        [
          {
            "id": 1,
            "name": "Extrusora 01",
            "protocol": "modbus-tcp",
            "manufacturer": "ACME",
            "isActive": true,
            "address": "192.168.0.10",
            "port": 502,
            "timeout": 2000,
            "slaveid": 1,
            "tagGroup": {
              "id": 10,
              "name": "ControlPlast",
              "tags": [
                { "id": 101, "name": "Start" },
                { "id": 102, "name": "Stop" }
              ]
            },
            "company": { "id": 5, "name": "ACME Indústria" }
          }
        ]
        
        ```
        
    
    > Notas: o serviço carrega as relações tagGroup, tagGroup.tags e company nas listagens.
    > 
    
    ---
    
    ### 🚀 **Máquinas - Detalhar**
    
    - **Rota:** `GET /machines/:id`
    - **Parâmetros de Rota:**
        - `id` (number): ID da máquina.
    - **Comportamento de acesso:**
        - Usuários **não-ADMIN** só visualizam máquinas da **própria empresa**.
    - **Response (200 OK):**
        
        ```json
        
        {
          "id": 1,
          "name": "Extrusora 01",
          "protocol": "modbus-tcp",
          "manufacturer": "ACME",
          "isActive": true,
          "address": "192.168.0.10",
          "port": 502,
          "timeout": 2000,
          "slaveid": 1,
          "tagGroup": {
            "id": 10,
            "name": "ControlPlast",
            "tags": [
              { "id": 101, "name": "Start" },
              { "id": 102, "name": "Stop" }
            ]
          },
          "company": { "id": 5, "name": "ACME Indústria" }
        }
        
        ```
        
    
    ---
    
    ### 🚀 **Máquinas - Criar**
    
    - **Rota:** `POST /machines`
    - **Permissão:** `ADMIN` ou `SUPERVISOR`
    - **Request Body:**
        
        ```json
        
        {
          "name": "Extrusora 01",
          "protocol": "modbus-tcp",
          "manufacturer": "ACME",
          "isActive": true,
          "address": "192.168.0.10",
          "port": 502,
          "timeout": 2000,
          "slaveid": 1,
          "tagGroup": { "id": 10 },
          "company": { "id": 5 }
        }
        
        ```
        
        - `protocol` padrão: `"modbus-tcp"`
        - `isActive` padrão: `true`
        - `slaveid` padrão: `1`
    - **Response (201 Created):**
        
        ```json
        
        {
          "id": 1,
          "name": "Extrusora 01",
          "protocol": "modbus-tcp",
          "manufacturer": "ACME",
          "isActive": true,
          "address": "192.168.0.10",
          "port": 502,
          "timeout": 2000,
          "slaveid": 1,
          "tagGroup": { "id": 10 },
          "company": { "id": 5 }
        }
        
        ```
        
    
    ---
    
    ### 🚀 **Máquinas - Atualizar**
    
    - **Rota:** `PUT /machines/:id`
    - **Parâmetros de Rota:**
        - `id` (number): ID da máquina.
    - **Request Body (parcial):**
        
        ```json
        
        {
          "name": "Extrusora 01 - Linha A",
          "manufacturer": "ACME",
          "isActive": false,
          "timeout": 2500,
          "tagGroup": { "id": 11 }
        }
        
        ```
        
    - **Response (200 OK):**
        
        ```json
        
        {
          "id": 1,
          "name": "Extrusora 01 - Linha A",
          "protocol": "modbus-tcp",
          "manufacturer": "ACME",
          "isActive": false,
          "address": "192.168.0.10",
          "port": 502,
          "timeout": 2500,
          "slaveid": 1
        }
        
        ```
        
    
    > Nota: o update retorna a entidade buscada após persistir; relações podem não vir populadas na resposta de atualização.
    > 
    
    ---
    
    ### 🚀 **Máquinas - Excluir**
    
    - **Rota:** `DELETE /machines/:id`
    - **Parâmetros de Rota:**
        - `id` (number): ID da máquina.
    - **Response (200 OK):**
        
        ```json
        json
        CopiarEditar
        {}
        
        ```
        
    
    ---
    
    > Campos da entidade
    > 
    > - `id: number`
    > - `name: string`
    > - `protocol: string` *(default: `modbus-tcp`)*
    > - `manufacturer: string`
    > - `isActive: boolean` *(default: `true`)*
    > - `address: string` *(IP/host)*
    > - `port: number`
    > - `timeout: number` *(ms)*
    > - `slaveid: number` *(default: `1`)*
    > - `tagGroup: TagGroup | { id: number } | null`
    > - `company: Company | { id: number } | null`

## TAG

- API
    
    ### 🚀 **Tags - Listar**
    
    - **Rota:** `GET /tags`
    - **Response (200 OK):**
        
        ```json
        
        [
          {
            "id": 101,
            "name": "Start",
            "protocol": "modbus-tcp",
            "address": 1001,
            "datatype": "real",
            "fcode": 2,
            "order": "little-endian",
            "size": 2,
            "byteswap": false,
            "wordswap": true,
            "unit": "",
            "scale": 1,
            "min": 0,
            "max": 100,
            "round": 2,
            "description": "-",
            "write": false,
            "isActive": true,
            "isAlarm": false,
            "tagGroup": { "id": 10, "name": "ControlPlast" }
          }
        ]
        
        ```
        
    
    > Notas: o serviço carrega a relação tagGroup nas listagens.
    > 
    
    ---
    
    ### 🚀 **Tags - Detalhar**
    
    - **Rota:** `GET /tags/:id`
    - **Parâmetros de Rota:**
        - `id` (number): ID da tag.
    - **Response (200 OK):**
        
        ```json
        
        {
          "id": 101,
          "name": "Start",
          "protocol": "modbus-tcp",
          "address": 1001,
          "datatype": "real",
          "fcode": 2,
          "order": "little-endian",
          "size": 2,
          "byteswap": false,
          "wordswap": true,
          "unit": "",
          "scale": 1,
          "min": 0,
          "max": 100,
          "round": 2,
          "description": "-",
          "write": false,
          "isActive": true,
          "isAlarm": false,
          "tagGroup": { "id": 10, "name": "ControlPlast" }
        }
        
        ```
        
    
    ---
    
    ### 🚀 **Tags - Criar**
    
    - **Rota:** `POST /tags`
    - **Request Body (exemplo):**
        
        ```json
        
        {
          "name": "Start",
          "protocol": "modbus-tcp",
          "address": 1001,
          "datatype": "real",
          "fcode": 2,
          "order": "little-endian",
          "size": 2,
          "byteswap": false,
          "wordswap": true,
          "unit": "",
          "scale": 1,
          "min": 0,
          "max": 100,
          "round": 2,
          "description": "-",
          "write": false,
          "isActive": true,
          "isAlarm": false,
          "tagGroup": { "id": 10 }
        }
        
        ```
        
    - **Response (201 Created):**
        
        ```json
        
        {
          "id": 101,
          "name": "Start",
          "protocol": "modbus-tcp",
          "address": 1001,
          "datatype": "real",
          "fcode": 2,
          "order": "little-endian",
          "size": 2,
          "byteswap": false,
          "wordswap": true,
          "unit": "",
          "scale": 1,
          "min": 0,
          "max": 100,
          "round": 2,
          "description": "-",
          "write": false,
          "isActive": true,
          "isAlarm": false,
          "tagGroup": { "id": 10 }
        }
        
        ```
        
    
    ---
    
    ### 🚀 **Tags - Atualizar**
    
    - **Rota:** `PUT /tags/:id`
    - **Parâmetros de Rota:**
        - `id` (number): ID da tag.
    - **Request Body (parcial):**
        
        ```json
        
        {
          "name": "Start - Linha A",
          "address": 1002,
          "datatype": "real",
          "order": "little-endian",
          "size": 2,
          "isActive": false,
          "tagGroup": { "id": 11 }
        }
        
        ```
        
    - **Response (200 OK):**
        
        ```json
        
        {
          "id": 101,
          "name": "Start - Linha A",
          "protocol": "modbus-tcp",
          "address": 1002,
          "datatype": "real",
          "fcode": 2,
          "order": "little-endian",
          "size": 2,
          "byteswap": false,
          "wordswap": true,
          "unit": "",
          "scale": 1,
          "min": 0,
          "max": 100,
          "round": 2,
          "description": "-",
          "write": false,
          "isActive": false,
          "isAlarm": false,
          "tagGroup": { "id": 11, "name": "Energia" }
        }
        
        ```
        
    
    > Nota: o update retorna a entidade após persistir e consulta via findOne, portanto inclui tagGroup na resposta.
    > 
    
    ---
    
    ### 🚀 **Tags - Excluir**
    
    - **Rota:** `DELETE /tags/:id`
    - **Parâmetros de Rota:**
        - `id` (number): ID da tag.
    - **Response (200 OK):**
        
        ```json
        
        {}
        
        ```
        
    
    ---
    
    > Observações
    > 
    > - **Defaults do modelo**: `protocol = "modbus-tcp"`, `datatype = "real"`, `fcode = 2`, `order = "little-endian"`, `size = 2`, `byteswap = false`, `wordswap = true`, `write = false`, `isActive = true`, `isAlarm = false`, `description = "-"`.
    > - Campos numéricos opcionais com `nullable`: `scale`, `min`, `max`, `round`. Campo `unit` (string) também é opcional.
    > - Relação: `tagGroup` (**ManyToOne**) obrigatório para vincular a um grupo de tags.

## TAG MONITOR

- API
    
    ### 🚀 **Tag Monitor - Status de Máquinas/Tags**
    
    - **Rota:** `GET /tag-monitor/status`
    - **Query Params (opcional):**
        - `showFailedTags` (boolean | string): quando `true`, inclui o array `failedTags` por máquina. Aceita `"true"` ou `"false"` (string). **Default:** `true`.
    - **Response (200 OK):**
        
        ```json
        
        [
          {
            "machineId": 5,
            "machineName": "Extrusora 01",
            "machineAddress": "192.168.0.10",
            "isRunning": true,
            "failedTags": [
              { "tagId": 101, "tagName": "Start", "tagAddress": 1001 },
              { "tagId": 102, "tagName": "Stop",  "tagAddress": 1002 }
            ]
          },
          {
            "machineId": 6,
            "machineName": "Extrusora 02",
            "machineAddress": "192.168.0.11",
            "isRunning": false,
            "failedTags": []
          }
        ]
        
        ```
        
    
    > Observações
    > 
    > - Baseado no DTO `TagMonitorStatusDto`:
    >     - `machineId: number`
    >     - `machineName: string`
    >     - `machineAddress: string`
    >     - `isRunning: boolean`
    >     - `failedTags: { tagId: number; tagName: string; tagAddress: number }[]`
    > - O parâmetro `showFailedTags` é tratado no controller: por padrão `true` quando não enviado; quando enviado, apenas o valor literal `"true"` ativa (qualquer outro valor é interpretado como `false`).

## TAG DATA

- API
    
    ### 🚀 **Tag Data - Máquinas (Dashboard)**
    
    - **Rota:** `GET /tag-data/machines`
    - **Descrição:** Retorna um resumo em tempo real por máquina (produção atual, parâmetros, ordens, roscas e alarmes).
    - **Response (200 OK):**
        
        ```json
        
        [
          {
            "id": 1,
            "name": "Extrusora 01",
            "currentProduction": 32.5,
            "currentGrm": 1.2,
            "currentEsp": 0.05,
            "currentPull": 120.0,
            "currentBlow": 0.8,
            "currentWeight": 5.4,
            "currentWidth": 450.0,
            "currentMatriz": 120.0,
            "currentWatt": 2200,
            "currentAmp": 18,
            "lastUpdate": "2025-08-28T12:34:56.000Z",
            "status": "production",
            "order": [
              {
                "id": 987,
                "code": "OP-000987",
                "product": "Filme PEBD",
                "targetKgh": 35,
                "startTime": "2025-08-28T08:00:00.000Z",
                "endTime": null
              }
            ],
            "screws": [
              {
                "id": 1,
                "name": "Rosca A",
                "speed": 120,
                "mixers": {
                  "gl1": 10,
                  "gl2": 0,
                  "gl3": 5,
                  "gl4": 0,
                  "gl5": 0
                },
                "programs": {
                  "speed": 120,
                  "puller": 120,
                  "blow": 0.8
                }
              }
            ],
            "alarms": [
              { "id": 501, "name": "Temperatura Alta", "status": "active", "time": "2025-08-28T12:30:00.000Z" }
            ]
          }
        ]
        
        ```
        
    
    > Notas: Os campos são derivados dos últimos valores de tags por máquina (ex.: ATUALKGH, ATUALGRM, ATUALPUXADORMMIN, RAZAOSOPRO, PESOBALANCA, ATUALLARGURA, DIAMETROMATRIZ, ATUALCONSUMOWATT, ATUALCONSUMOAMP). O status é "production" quando a máquina está produzindo, senão "corrective-stop".
    > 
    
    ---
    
    ### 🚀 **Tag Data - Último valor de uma Tag (cache)**
    
    - **Rota:** `GET /tag-data/:machineId/:tagId`
    - **Parâmetros de Rota:**
        - `machineId` (number): ID da máquina.
        - `tagId` (number): ID da tag.
    - **Response (200 OK):**
        
        ```json
        
        {
          "id": 12345,
          "time": "2025-08-28T12:34:50.000Z",
          "value": 32.5,
          "machine": { "id": 1 },
          "tag": { "id": 101 }
        }
        
        ```
        
    
    > Notas: Retorna o último valor da tag mantido em cache pelo sistema (pode ser null/vazio se ainda não houver leitura).
    > 
    
    ---
    
    ### 🚀 **Tag Data - Todos os valores em cache**
    
    - **Rota:** `GET /tag-data/all-tags-data`
    - **Descrição:** Retorna **todos** os registros correntes em cache (`TagData[]`).
    - **Response (200 OK):**
        
        ```json
        
        [
          {
            "id": 12345,
            "time": "2025-08-28T12:34:50.000Z",
            "value": 32.5,
            "machine": { "id": 1 },
            "tag": { "id": 101 }
          }
        ]
        
        ```
        
    
    ---
    
    ### 🚀 **Tag Data - Média ponderada por tempo**
    
    - **Rota:** `GET /tag-data/:machineId/:tagId/average`
    - **Parâmetros de Rota:**
        - `machineId` (number)
        - `tagId` (number)
    - **Query Params (obrigatório):**
        - `start` (string - ISO8601) — início do intervalo, ex.: `2025-08-28T10:00:00`
        - `end` (string - ISO8601) — fim do intervalo, ex.: `2025-08-28T12:00:00`
    - **Response (200 OK):**
        
        ```json
        
        {
          "machineId": 1,
          "tagId": 101,
          "start": "2025-08-28T10:00:00.000Z",
          "end": "2025-08-28T12:00:00.000Z",
          "average": 31.72
        }
        
        ```
        
    
    > Validações e erros:
    > 
    > - Se `start` **ou** `end` ausentes → `400 BadRequest` com mensagem: parâmetros obrigatórios.
    > - Se alguma data for inválida → `400 BadRequest` com mensagem: `start ou end não são datas válidas.`
    > - Se `start >= end` → `400 BadRequest` com mensagem: `O parâmetro start deve ser anterior a end.`
    > - Endpoint é **público** (`@Public()`), conforme o controller.

## DATASUL

- API
    
    ### 🚀 **Sequência - Consultar**
    
    - **Rota:** `POST /datasul/sequence`
    - **Request Body:**
        
        ```json
        
        {
          "pCodEstabel": "02",
          "pGmCodigo": "02EXTR301"
        }
        
        ```
        
    - **Response (200 OK):**
        
        ```json
        
        [
          {
            "val_priorid_int": 1,
            "nr_ord_prod": 12345,
            "gm_codigo": "02EXTR301",
            "relac_ord_produ": 1,
            "dt_emissao": "2025-08-01",
            "estado": "Programada",
            "dt_ent_ped": "2025-08-29",
            "qtd_previs_operac": 1000,
            "qtd_produzida": 250,
            "dat_fim_gantt": "2025-08-29",
            "hr_fim_gantt": "18:00",
            "dt_inireal": "2025-08-28",
            "h_inireal": "08:00",
            "data_inic_gantt": "2025-08-28",
            "hora_ini_gantt": "08:00",
            "velocidade_producao": 120,
            "un_tempo": "m/min",
            "dt_termino": "2025-08-29"
          }
        ]
        
        ```
        
    
    ---
    
    ### 🚀 **Sequência - Inicial (Init)**
    
    - **Rota:** `POST /datasul/sequence/init`
    - **Request Body:**
        
        ```json
        
        {
          "pCodEstabel": "02",
          "pGmCodigo": "02EXTR301"
        }
        
        ```
        
    - **Response (200 OK):** *Mesmo formato de* **Sequência - Consultar** (array de itens com os campos da sequência).
    
    ---
    
    ### 🚀 **Ordens - Consultar**
    
    - **Rota:** `POST /datasul/order`
    - **Request Body:**
        
        ```json
        
        {
          "pCodEstabel": "02",
          "pNrOrdProd": 12345,
          "pGmCodigo": "02EXTR301",
          "pDataTimeInicio": "2025-08-28T00:00:00",
          "pDataTimeFim": "2025-08-28T23:59:59"
        }
        
        ```
        
    - **Response (200 OK):**
        
        ```json
        
        [
          {
            "nr_ord_prod": 12345,
            "gm_codigo": "02EXTR301",
            "estado": "Finalizada",
            "qtd_produzida": 250,
            "qt_refugada": 5,
            "data_inic_gantt": "2025-08-28",
            "hora_ini_gantt": "08:00",
            "velocidade_producao": 120,
            "un_tempo": "m/min",
            "dt_inireal": "2025-08-28",
            "h_inireal": "08:00",
            "dt_fimreal": "2025-08-28",
            "h_fimreal": "16:30",
            "dt_inicio": "2025-08-28",
            "dt_termino": "2025-08-28"
          }
        ]
        
        ```
        
    
    ---
    
    ### 🚀 **Paradas - Consultar**
    
    - **Rota:** `POST /datasul/stop`
    - **Request Body:**
        
        ```json
        
        {
          "pGmCodigo": "02EXTR301",
          "pDataTimeInicio": "2025-08-28T00:00:00",
          "pDataTimeFim": "2025-08-28T23:59:59"
        }
        
        ```
        
    - **Response (200 OK):**
        
        ```json
        
        [
          {
            "gm_codigo": "02EXTR301",
            "tipo_parada": "CORRETIVA",
            "cod_parada": "P001",
            "desc_parada": "Falha no motor",
            "dth_parada": "2025-08-28T10:15:00Z",
            "dth_retorno": "2025-08-28T10:45:00Z"
          }
        ]
        
        ```
        
    
    ---
    
    ### 🚀 **Disponibilidade Diária (Availability)**
    
    - **Rota:** `POST /datasul/availability/daily`
    - **Request Body:**
        
        ```json
        
        {
          "pCodEstabel": "02",
          "pGmCodigo": "02EXTR301",
          "date": "2025-08-28"
        }
        
        ```
        
    - **Response (200 OK):**
        
        ```json
        
        {
          "date": "2025-08-28",
          "plannedHours": 24,
          "downtimeHours": 1.5,
          "availability": 0.9375
        }
        
        ```
        
    
    ---
    
    ### 🚀 **Qualidade Diária (Quality)**
    
    - **Rota:** `POST /datasul/quality/daily`
    - **Request Body:**
        
        ```json
        
        {
          "pCodEstabel": "02",
          "pGmCodigo": "02EXTR301",
          "date": "2025-08-28"
        }
        
        ```
        
    - **Response (200 OK):**
        
        ```json
        
        {
          "date": "2025-08-28",
          "totalProduced": 250,
          "totalRejected": 5,
          "quality": 0.98
        }
        
        ```
        
    
    ---
    
    ### 🚀 **Performance Diária (Performance)**
    
    - **Rota:** `POST /datasul/performance/daily`
    - **Request Body:**
        
        ```json
        
        {
          "pCodEstabel": "02",
          "pGmCodigo": "02EXTR301",
          "date": "2025-08-28"
        }
        
        ```
        
    - **Response (200 OK):**
        
        ```json
        
        {
          "date": "2025-08-28",
          "totalProduced": 250,
          "cicle": 260,
          "durationSeconds": 28800,
          "performance": 0.96
        }
        
        ```
        
    
    ---
    
    ### 🚀 **Janelas de Trabalho e Parada (Working Hours)**
    
    - **Rota:** `POST /datasul/working-hours`
    - **Request Body:**
        
        ```json
        
        {
          "pCodEstabel": "02",
          "pGmCodigo": "02EXTR301",
          "startDate": "2025-08-28",
          "endDate": "2025-08-28"
        }
        
        ```
        
    - **Response (200 OK):**
        
        ```json
        
        {
          "dateRange": { "startDate": "2025-08-28", "endDate": "2025-08-28" },
          "workingIntervals": [
            { "start": "2025-08-28T08:00:00.000Z", "end": "2025-08-28T10:15:00.000Z" },
            { "start": "2025-08-28T10:45:00.000Z", "end": "2025-08-28T16:30:00.000Z" }
          ],
          "downtimeIntervals": [
            { "start": "2025-08-28T10:15:00.000Z", "end": "2025-08-28T10:45:00.000Z" }
          ]
        }
        
        ```
        
    
    ---
    
    ### 🚀 **OEE Salvo (por máquina, por dia)**
    
    - **Rota:** `GET /datasul/oee`
    - **Query Params:**
        - `pCodEstabel` (string)
        - `pGmCodigo` (string)
        - `startDate` (YYYY-MM-DD)
        - `endDate` (YYYY-MM-DD)
    - **Response (200 OK):**
        
        ```json
        
        [
          {
            "pCodEstabel": "02",
            "pGmCodigo": "02EXTR301",
            "date": "2025-08-28",
            "plannedHours": 24,
            "downtimeHours": 1.5,
            "availability": 0.9375,
            "totalProducedQuality": 250,
            "totalRejected": 5,
            "quality": 0.98,
            "totalProducedPerformance": 250,
            "cicle": 260,
            "durationSeconds": 28800,
            "performance": 0.96,
            "createdAt": "2025-08-28T23:59:59.000Z",
            "updatedAt": "2025-08-28T23:59:59.000Z"
          }
        ]
        
        ```
        
    
    ---
    
    ### 🚀 **OEE da Empresa (agregado no período)**
    
    - **Rota:** `GET /datasul/oee/company`
    - **Query Params:**
        - `pCodEstabel` (string)
        - `startDate` (YYYY-MM-DD)
        - `endDate` (YYYY-MM-DD)
    - **Response (200 OK):**
        
        ```json
        
        {
          "plannedHours": 720,
          "downtimeHours": 30,
          "availability": 0.9583,
          "totalProducedQuality": 6200,
          "totalRejected": 120,
          "quality": 0.9806,
          "totalProducedPerformance": 6300,
          "cicle": 6500,
          "performance": 0.9692
        }
        
        ```
        
    
    ---
    
    ### 🚀 **OEE Diário da Empresa (série diária)**
    
    - **Rota:** `GET /datasul/oee/company/daily`
    - **Query Params:**
        - `pCodEstabel` (string)
        - `startDate` (YYYY-MM-DD)
        - `endDate` (YYYY-MM-DD)
    - **Response (200 OK):**
        
        ```json
        
        [
          {
            "date": "2025-08-20",
            "agg": {
              "plannedHours": 24,
              "downtimeHours": 1,
              "availability": 0.9583,
              "totalProducedQuality": 300,
              "totalRejected": 4,
              "quality": 0.9867,
              "totalProducedPerformance": 310,
              "cicle": 320,
              "performance": 0.9688
            }
          }
        ]
        
        ```
        
    
    ---
    
    ### 🚀 **Intervalos de Operação e Paradas (timeline)**
    
    - **Rota:** `GET /datasul/operation-and-stop-intervals`
    - **Query Params:**
        - `pCodEstabel` (string)
        - `pGmCodigo` (string)
        - `startDate` (YYYY-MM-DD)
        - `endDate` (YYYY-MM-DD)
    - **Response (200 OK):**
        
        ```json
        
        {
          "intervals": [
            { "id": "7c1e...", "type": "Operando", "status": "Operando", "start": "2025-08-28T08:00:00.000Z", "end": "2025-08-28T10:15:00.000Z", "title": "Operação" },
            { "id": "9a2d...", "type": "Parada",   "status": "Parada",   "start": "2025-08-28T10:15:00.000Z", "end": "2025-08-28T10:45:00.000Z", "title": "Falha no motor" }
          ]
        }
        
        ```
        
    
    ---
    
    ### 🚀 **Issues de Dados de OEE**
    
    - **Rota:** `GET /datasul/issues`
    - **Query Params (opcionais):**
        - `date` (YYYY-MM-DD)
        - `pGmCodigo` (string)
    - **Response (200 OK):**
        
        ```json
        
        [
          {
            "id": "a3f8c7b2-9e12-4c7e-9d2e-1b2c3d4e5f6a",
            "date": "2025-08-28",
            "pCodEstabel": "02",
            "pGmCodigo": "02EXTR301",
            "code": "ORD_OVERLAP_DETECTED",
            "message": "Ordem 12345 sobreposta com 12346",
            "source": "calc",
            "meta": { "nr_ord_prod": 12345 },
            "fingerprint": "hashdedupe123",
            "createdAt": "2025-08-28T23:00:00.000Z"
          }
        ]
        
        ```
        
    
    ---
    
    > Observações Gerais
    > 
    > - Todos os exemplos refletem os DTOs e entidades do módulo (`SequenceRequestDto`, `OrderRequestDto`, `StopRequestDto`, `DailyAvailabilityRequestDto`, `DailyQualityRequestDto`, `DailyPerformanceRequestDto`, `DailyWorkingHoursRequestDto`, `DailyOee`, `OeeDataIssue`).
    > - Datas e horários de request aceitam formato **`YYYY-MM-DD`** (ou `YYYY-MM-DDTHH:mm:ss` onde indicado). As respostas retornam datas em ISO8601 quando aplicável.
    > - Os endpoints `quality/daily` e `performance/daily` calculam apenas o dia informado (não acumulam período).

---

## 🔒 Autenticação e Segurança

- **Método:** JWT
- **Esquema:** Bearer Token
- **Exemplo de uso:**
    
    ```bash
    bash
    CopiarEditar
    curl -X GET http://10.71.10.54:3001/users -H "Authorization: Bearer <token>"
    
    ```
    

📌 **Boas práticas de segurança**:

- Armazene senhas com **bcrypt**.
- Proteja endpoints sensíveis com **middleware de autenticação**.
- Use **HTTPS** para comunicações seguras.

---

## 📏 Padrões e Convenções

- **Padrão de código:** Clean Code + SOLID
- **Linting:** ESLint + Prettier
- **Commits:** Conventional Commits (`feat:`, `fix:`, `chore:`)
- **Branches:** Git Flow (`main`, `develop`, `feature/*`, `hotfix/*`)

---

## 🚀 Deployment

Explique como fazer o deploy do projeto.

### **📦 Build da aplicação**

```bash

npm run build
```

### **🚀 Deploy no Windows Server utilizando PM2**

```bash

pm2 start
pm2 save
```

---

## 🛠 Manutenção e Suporte

O projeto esta localizado na vm de homologação 10.71.10.54 na pasta D Programas > Aplicação > indfour

Já possui git então é possível atualizar o projeto facilmente.

Como o projeto roda dentro da VM do cliente não há CI/CD.

Para acesso a VM de homologação é necessário pedir acesso ao Renato, acessando remotamente via AnyDesk ou similar pois essa máquina possui apenas o usuário admin.

Para acessar as aplicações é necessário ter acesso a VPN da diamond e acesso ao usuário consultorgoing2 a máquina virtual de desenvolvimento 10.71.10.47

Para auxilio em desenvolvimento, solicite o acesso ao VNC Viewer para acesso a IHM em tempo real. Isso é essencial para garantir que os dados lidos do modbus estao corretos.

![Screenshot 2025-08-28 at 13.28.39.png](Screenshot_2025-08-28_at_13.28.39.png)

Foi instalado um modbus scan essencial para varrer endereços e validar o formato dos dados. Esse software encontra-se no VM de desenvolvimento.

Abaixo encontram-se documentos fornecidos pelo cliente:

MAPA DE ENDEREÇOS CONTROLPLAST:

[MAPA_RECEITA  IHM.xlsx](MAPA_RECEITA__IHM.xlsx)

MAPA DE ENDEREÇOS VIZURI:

[LISTA MODBUS.xlsx](LISTA_MODBUS.xlsx)

---

## 📚 Referências

Inclua links úteis e documentação relevante.

- Documentação NestJS
- [TypeORM](https://typeorm.io/)
- [JWT](https://jwt.io/)

---

### 🎯 Funcionalidades

## LOGIN e RECUPERAÇÃO DE SENHA

O login pode ser feito por email, usuario ou matrícula. Há a funcionalidade de recuperação de senha na opcao de email, onde será enviado um email contendo o link para que e pessoa possa fornecer uma nova senha para esse email.
É importante ressaltar que o sistema bloqueia o usuário após 5 tentativas incorretas de login. O desbloqueio poderá ser feito somente por usuarios administradores. Na tela de edição de usuários aparecerá um botão de desbloqueio do usuário.

![Login por e-mail](Screenshot_2025-08-26_at_14.58.02.png)

Login por e-mail

![Métodos de autenticação](Screenshot_2025-08-26_at_14.58.36.png)

Métodos de autenticação

![Tela de recuperação de senha](Screenshot_2025-08-26_at_14.59.21.png)

Tela de recuperação de senha

![Mensagem mostrada após o envio do pedido de recuperação de senha](Screenshot_2025-08-26_at_15.00.06.png)

Mensagem mostrada após o envio do pedido de recuperação de senha

## TELA INICIAL - DASHBOARD COM LISTAGEM DE EMPRESAS

Após o usuário se autenticar, ele será redirecionado para a tela de listagem de empresas. O usuário administrador poderá ver todas as empresas cadastradas no sistema, já o supervisor e operador terão acesso apenas a sua empresa. 

![Screenshot 2025-08-26 at 15.11.19.png](Screenshot_2025-08-26_at_15.11.19.png)

## TELA OEE - DASHBOARD OEE DIÁRIO POR MÁQUINA

Ao selecionar a **Empresa**, o sistema abre o **Dashboard OEE**, tela que responde de imediato o que está sendo produzido agora, como está o desempenho e quando ocorreram paradas. No topo, o painel apresenta o contexto da ordem em execução na máquina selecionada — máquina e processo, descrição do produto, início do cronograma, número da OP, quantidade planejada e produto/cliente — garantindo identificação precisa do que está rodando. 
A navegação entre máquinas conta com **rotação automática** que alterna a cada minuto; é possível pausar e retomar essa rotação, além de avançar ou voltar manualmente quando necessário. 
As **métricas** são calculadas a partir dos registros de produção e paradas e aparecem em medidores semicirculares com faixas de cor para leitura rápida: **OEE** (resultado global), **Qualidade** (peças boas sobre o total), **Disponibilidade** (tempo efetivo de produção, descontando paradas) e **Performance**(produção real versus teórica na velocidade padrão). No canto superior do bloco de indicadores, um **seletor de período**permite escolher um dia ou intervalo; ao aplicar o filtro, todos os medidores são recalculados e a visualização é sincronizada com a mesma janela temporal. 

Complementando as métricas, a **linha do tempo de funcionamento** exibe, hora a hora, o estado da máquina no período selecionado: trechos contínuos representam operação e lacunas evidenciam paradas, o que facilita identificar visualmente quando e por quanto tempo houve interrupções. Em conjunto, esses recursos oferecem uma visão executiva para decisão rápida e, ao mesmo tempo, elementos de análise para investigar causas de perdas e oportunidades de melhoria no processo.

![Screenshot 2025-08-27 at 13.54.14.png](Screenshot_2025-08-27_at_13.54.14.png)

Há uma funcionalidade voltada para a análise de possíveis motivos de falhas de cálculo ou falhas no processo do OEE. Ao lado do título "Informações Gerais” há um botão de informação que se estiver vermelho indica um possível problema apontado na ordem. Ao apertar esse botão será aberto um PopUp que mostra possíveis problemas apontados pelo sistema e uma visão gráfica das ordens do datasul para melhor entendimento do problema. Nesse exemplo é possível verificar o apontamento de 9 ordens no mesmo intervalo, permitindo uma futura investigação do motivo da existencia de uma alta quantidade de ordens sendo operadas juntas. Ao colocar o mouse sobre a ordem desejada abre-se um tooltip que mostra informações relevantes sobre a ordem do datasul.

![Screenshot 2025-08-27 at 14.09.33.png](Screenshot_2025-08-27_at_14.09.33.png)

![Screenshot 2025-08-27 at 14.38.21.png](721b79d9-777e-4290-acc0-aefdcad02912.png)

Para alternar para a visualização do OEE a nível empresa ao inves de máquina, aperte no botao superior direito (…)

![Screenshot 2025-08-27 at 14.56.26.png](d6a4ae17-2639-4138-89d8-fb19f4c251be.png)

Ao acessar o **Dashboard OEE – nível Empresa**, o usuário obtém uma visão agregada do desempenho de todas as máquinas da companhia no período selecionado. No topo, o cartão **Total de Máquinas Ativas** indica quantas máquinas estão em operação, enquanto o bloco **Informações Gerais** apresenta **Data Início**, **Data Fim** e a **Meta de OEE** definida para referência. Abaixo, os medidores semicirculares exibem, para o intervalo escolhido, os indicadores consolidados da empresa com faixas de cor para leitura rápida: **OEE** (resultado global de eficiência), **Qualidade** (percentual de peças boas sobre o total produzido), **Disponibilidade** (percentual de tempo efetivamente produtivo, já descontadas as paradas) e **Performance** (ritmo real comparado ao ritmo padrão). A alteração do período pelo seletor de datas atualiza imediatamente todos os medidores e sincroniza a análise histórica. Complementando a leitura executiva, o gráfico **Evolução do OEE** traça a série diária recente, sempre **contando cinco dias a partir da Data Fim**: se o intervalo selecionado contiver menos de cinco dias, o sistema **retrocede automaticamente** para completar cinco pontos de análise, preservando o contexto temporal e permitindo comparar a tendência próxima do período filtrado. Dessa forma, a tela reúne, em um único lugar, o status operacional (máquinas ativas), o enquadramento temporal (datas e meta) e os resultados consolidados com sua evolução, oferecendo insumo rápido para decisões e para o acompanhamento contínuo de metas de eficiência.

![Screenshot 2025-08-27 at 15.07.18.png](Screenshot_2025-08-27_at_15.07.18.png)

## TELA MÁQUINAS - DASHBOARD STATUS DAS MÁQUINAS

A tela **Status das Máquinas** apresenta, em uma grade de cartões, o panorama operacional de todas as máquinas cadastradas. No cabeçalho, os botões **Configuração (Grupos/TAGs)** e **Nova Máquina** levam às páginas de configuração: o primeiro para criar e manter **grupos de TAGs** e **TAGs**, além de ajustar seus vínculos por máquina; o segundo para **cadastrar uma nova máquina** no sistema. Cada **card de máquina** exibe no topo o nome do equipamento; no centro, a **Produção Atual (kg/h)**, indicando a taxa instantânea de produção; logo abaixo, a **data e hora da última atualização**, úteis para validar a atualidade da informação; e, no rodapé, uma **faixa de status** com cores para leitura imediata — tipicamente **verde “Produzindo”** quando há produção e **vermelho “Parada Corretiva”** quando a produção está zerada. Esse layout permite identificar rapidamente quais linhas estão operando, quais estão paradas e qual o ritmo atual de cada uma. Para **editar uma máquina específica** (por exemplo, nome, associações de TAGs ou parâmetros), utilize o **menu de ações (⋯)** no **canto superior direito do card** e selecione **Configurar Máquina**.

![Screenshot 2025-08-27 at 16.18.09.png](Screenshot_2025-08-27_at_16.18.09.png)

## TELA MÁQUINAS - DASHBOARD OPERACIONAL

Ao clicar em um **card de máquina** na tela *Status das Máquinas*, é aberto o **Dashboard Operacional da Máquina**, que concentra os dados em tempo real daquele equipamento. No topo, o painel informa **qual ordem está em execução** (OP, item/descrição, quantidade e datas de início/fim planejadas) e apresenta a **barra de status** da máquina (ex.: *Produzindo*), além do atalho **Informações Extras** para detalhes complementares. Em seguida, são exibidos os **valores coletados das extrusoras** e instrumentos do processo — como **Produção Atual (kg/h)**, **gramatura (gr/m)**, **espessura total**, **velocidade do puxador (m/min)**, **razão de sopro**, **peso de balança** e **matriz** — permitindo comparar rapidamente o alvo com o realizado. A produção é ainda decomposta por **Rosca A, B e C**, mostrando, para cada uma, os parâmetros **Programados** e **Atuais** (distribuição de carga em %, taxa em kg/h, espessura e gramatura), o que ajuda a identificar desbalanceamentos ou desvios de setpoint. Na parte inferior, a **tabela de Alarmes** lista cronologicamente cada ocorrência com **data/hora**, **descrição** e **status** (por exemplo, *Resolvido*), oferecendo rastreabilidade do que aconteceu durante o turno e suporte ao diagnóstico de causa. Assim, a navegação do card para o dashboard entrega, em uma única visão, o **contexto da ordem**, os **indicadores operacionais coletados** e o **histórico de alarmes** da máquina.

![Screenshot 2025-08-27 at 17.02.11.png](Screenshot_2025-08-27_at_17.02.11.png)

## FORMULARIO DE MÁQUINAS

O formulário de **Cadastro/Detalhes da Máquina** centraliza as informações de identificação e de comunicação do equipamento. Na parte superior, preencha o **Nome** (como a máquina aparecerá nos painéis), selecione o **Protocolo** de coleta (ex.: *MODBUS TCP*), o **Fabricante** e a **Empresa** à qual o ativo pertence; marque **Ativo** para habilitar a máquina nos dashboards e na coleta de dados. Em **Grupo de TAGs**, escolha o conjunto de medições/comandos associado ao modelo de máquina — essa seleção determina quais TAGs serão lidas/exibidas para o equipamento. Quando o protocolo **MODBUS TCP** está selecionado, a seção homônima habilita os parâmetros de comunicação: **IP** (endereço do CLP/dispositivo), **Porta**, **Timeout** (tempo máximo de espera por resposta, em ms) e **Slave ID** (endereço/unidade no barramento). Esses campos devem refletir exatamente a configuração do dispositivo de campo para garantir leituras estáveis. Na barra de ações, **Salvar** grava as alterações, **Cancelar** descarta modificações ainda não persistidas e **Deletar**remove o cadastro da máquina (ação crítica, geralmente acompanhada de confirmação). Em resumo, este formulário define **quem é a máquina** (identificação e vínculo organizacional), **o que ela expõe** (grupo de TAGs) e **como o sistema conversa com ela** (protocolo e parâmetros de rede), determinando sua presença e atualização nos demais módulos da aplicação.

![Screenshot 2025-08-27 at 17.57.54.png](Screenshot_2025-08-27_at_17.57.54.png)

## CONFIGURAÇÃO DE GRUPOS/TAGS

Ao clicar no botão **Configuração (Grupos/TAGs)** na tela *Status das Máquinas*, o usuário é direcionado para a listagem e manutenção de **Grupos de TAGs** e **TAGs**. A tela foi pensada para padronizar os pontos de coleta: você define as **TAGs**(nome, endereço, unidade de medida e descrição) e as organiza em um **Grupo de TAGs**; depois, vincula esse grupo às máquinas que compartilham a mesma programação — como no caso das extrusoras ControlPlast — evitando recriar as mesmas variáveis a cada novo cadastro e garantindo consistência entre equipamentos.

Na aba **TAGS**, a tabela exibe as colunas **Nome**, **Endereço**, **Descrição**, **Unidade de Medida** e **Grupo de TAG**. O cabeçalho dispõe de **filtros** (busca livre e filtros por Endereço, Descrição, Unidade de Medida e Grupo) com **seleção múltipla**, permitindo combinar vários critérios simultaneamente. Os resultados são **paginados** (controle *Itens por página*e navegação de páginas) e o botão **Nova TAG** abre o formulário de criação. Para **editar** um registro, clique na **seta à direita** da linha correspondente. Na aba **GRUPOS**, a navegação segue a mesma lógica: listagem com filtros e edição acessível pela seta na extremidade da linha.

![Screenshot 2025-08-28 at 10.15.27.png](Screenshot_2025-08-28_at_10.15.27.png)

![Screenshot 2025-08-28 at 10.28.50.png](Screenshot_2025-08-28_at_10.28.50.png)

## FORMULÁRIO DE GRUPOS

Na aba **GRUPOS**, são administrados os conjuntos de medições que serão reaproveitados entre máquinas. No canto superior direito, o botão **Novo Grupo** abre um **diálogo modal** para criação: informe o **Nome do Grupo** (ex.: *Extrusora ControlPlast*) e clique em **Salvar** para registrar; **Cancelar** fecha o modal sem alterações. Grupos são usados para **agrupar TAGs** e depois **vinculá-los às máquinas** que compartilham a mesma programação, garantindo padronização e evitando retrabalho.

Para **editar** um grupo existente, clique na **seta** localizada na extremidade direita da linha desejada. Será aberto o modal **Editar Grupo**, onde é possível ajustar o **Nome do Grupo** e aplicar as mudanças com **Salvar Modificações** (ou **Cancelar**para descartar). Esta janela também oferece a ação **Excluir Grupo** — use com cautela, pois a remoção impacta máquinas que estejam vinculadas a esse grupo.

![Screenshot 2025-08-28 at 10.48.27.png](Screenshot_2025-08-28_at_10.48.27.png)

![Screenshot 2025-08-28 at 10.49.07.png](Screenshot_2025-08-28_at_10.49.07.png)

## FORMULÁRIO DE TAGS

O formulário de **Configuração de TAGs** define como cada ponto de medição/comando é identificado e lido pelo sistema. Na seção superior, informe o **Nome**, escolha o **Protocolo** (ex.: *MODBUS TCP*), selecione o **Grupo de TAGs** ao qual ela pertence, e — opcionalmente — preencha **Unidade**, **Fator de Escala** (conversão do valor bruto para a unidade física), **Valor Mínimo/Máximo** (validação/limites), **Arredondamento** (casas decimais) e **Descrição**. Marque **Ativo** para que a TAG participe da coleta; **Tag de Escrita** indica que este ponto poderá receber comandos; **Alarme** sinaliza que a TAG é um alarme.

### Campos — MODBUS TCP

- **Endereço**: número do registrador/coil no dispositivo MODBUS conforme o mapa do CLP/instrumento. É o ponto exato de onde o dado será lido (ou escrito).
- **Formato do Dado**: tipo de dado esperado ao decodificar os registradores (p. ex., *uint16*, *int16*, *real/float32*, *int32*, *bool*). Define quantos *words* são necessários e como interpretar o valor bruto.
- **Função**: *function code* usado na operação MODBUS. Exemplos: **01** (*Read Coils*), **02** (*Read Discrete Inputs*), **03**(*Read Holding Registers*), **04** (*Read Input Registers*). Para TAGs de escrita, o sistema utilizará os códigos de escrita correspondentes (**05/06/15/16**) conforme a configuração.
- **Ordem**: ordem de bytes (*endianness*) aplicada ao valor multi-byte — por exemplo, **Little Endian** ou **Big Endian**— para compatibilizar a representação do CLP com a do sistema.
- **Tamanho**: quantidade de *words* (registradores de 16 bits) envolvidos na leitura. Ex.: `1` para 16 bits; `2` para *float* 32 bits.
- **Byte Swap**: inverte os **bytes dentro de cada word** (AB → BA). Use quando o dispositivo envia os bytes de cada registrador em ordem oposta.
- **Word Swap**: inverte a **ordem dos words** em valores de múltiplos registradores (W1W2 → W2W1; ou W1W2W3W4 → W3W4W1W2). Útil para *floats* 32/64 bits quando o CLP organiza os registradores em ordem diferente.
- **Tag de Escrita** (toggle): habilita operações de **escrita** MODBUS para essa TAG, respeitando a função/endereço configurados.
- **Alarme** (toggle): indica que o valor desta TAG pode **disparar alarmes** conforme regras/limiares definidos (aparece no histórico de alarmes).
- **Ativo** (toggle): controla se a TAG é **coletada e exibida**. Desmarcada, ela não participa dos cálculos nem dos dashboards.

> Boas práticas: sempre consulte o mapa MODBUS do fabricante para confirmar Endereço, Função, Formato do Dado e Ordem.
> 

![Screenshot 2025-08-28 at 10.58.03.png](Screenshot_2025-08-28_at_10.58.03.png)

## TELA DE ALARMES

Ao clicar no **ícone de Alarme** na barra lateral esquerda, é aberta a tela **Alarmes**, que centraliza todas as ocorrências geradas pelas TAGs. No cabeçalho há uma **barra de filtros**: a busca livre **“Buscar tag”** (texto), o filtro **Máquina** (com **seleção múltipla** para combinar várias máquinas), o filtro de **Data** (para recortar por dia) e o filtro de **Status** (também com **seleção múltipla**, por exemplo *Ativo* e *Resolvido*). O botão **X** limpa todos os filtros de uma vez. A tabela abaixo apresenta as colunas **Nome**, **Máquina**, **Início**, **Fim** e **Status**. **Início** registra a data/hora em que o evento foi acionado; **Fim** indica quando ele foi normalizado — quando **não há valor em “Fim”**, o alarme **permanece ativo**, o que é reforçado pelo selo colorido em **Status** (ex.: *Ativo* ou *Resolvido*) para facilitar a leitura rápida. Como essa visão pode reunir **milhares de registros**, a **paginação** no rodapé é essencial: permite ajustar **itens por página** e navegar entre páginas mantendo a interface responsiva, enquanto os **filtros simultâneos** (com seleção múltipla) refinam o conjunto exibido para que você chegue rapidamente aos eventos realmente relevantes.

![Screenshot 2025-08-28 at 11.05.48.png](Screenshot_2025-08-28_at_11.05.48.png)

## TELA DE CONFIGURAÇÕES

Ao clicar no **ícone de Configurações** na barra lateral esquerda, é aberta a tela **Configurações**, que centraliza as configurações utilizadas no sistema com uma listagem por cards. Essa página é visível apenas para usuários administradores e supervisores.

![Screenshot 2025-08-28 at 11.12.44.png](Screenshot_2025-08-28_at_11.12.44.png)

## GERENCIAMENTO DE USUÁRIOS

A tela **Permissões de Usuários** centraliza a administração de contas e perfis de acesso. No topo, a barra de filtros permite buscar por nome e filtrar por **Empresa**, **Departamento** e **Nível de Acesso**; os resultados aparecem na tabela com as mesmas colunas, e cada linha traz um atalho na extremidade direita para **editar** o usuário. O botão **Adicionar Usuário**abre o formulário de cadastro. Regras de escopo: **Administradores** podem criar e gerir usuários de **qualquer empresa**; **Supervisores** podem criar e gerir **apenas usuários da sua própria empresa**. A paginação no rodapé mantém a navegação fluida mesmo com listas extensas.

![Screenshot 2025-08-28 at 11.45.38.png](Screenshot_2025-08-28_at_11.45.38.png)

No formulário de **Adicionar/Editar**, preencha **Nome**, **Empresa**, **Departamento** e **Nível de Acesso**. O campo **Visualizar Empresas** (multiseleção) amplia o escopo de visualização do usuário além da empresa principal, quando necessário. O sistema suporta **três formas independentes de login**: por **E-mail**, por **Usuário** e por **Matrícula** — cada uma com **sua própria senha**. Você pode habilitar apenas um método, dois ou os três: basta informar o par correspondente (por exemplo, e-mail + senha) e deixar os demais em branco; o seletor **Habilitar e-mail** ativa/desativa o login por e-mail.

![Screenshot 2025-08-28 at 11.45.55.png](Screenshot_2025-08-28_at_11.45.55.png)

Ao lado de cada senha há a opção **Alterar senha após o acesso**, que força a troca no **primeiro login**: é ideal para senhas temporárias criadas por administradores/supervisores.

![Screenshot 2025-08-28 at 11.48.58.png](Screenshot_2025-08-28_at_11.48.58.png)

![Screenshot 2025-08-28 at 11.49.13.png](Screenshot_2025-08-28_at_11.49.13.png)

Ao salvar alterações, o sistema exibe um **diálogo de confirmação** para evitar mudanças acidentais; e, quando a troca de senha é exigida, o usuário é levado à tela de **recuperação/definição de nova senha**, com validação de complexidade (tamanho, maiúscula, número e símbolo).

![Screenshot 2025-08-28 at 11.50.55.png](Screenshot_2025-08-28_at_11.50.55.png)

### Bloqueio automático por tentativas inválidas

Por segurança, **após 5 tentativas consecutivas de login incorretas** (em qualquer método: **e-mail**, **usuário** ou **matrícula**), a conta é **bloqueada automaticamente**. No formulário de entrada, o sistema exibe o aviso em vermelho **“Conta bloqueada por tentativas incorretas. Solicite desbloqueio ao administrador.”** — impedindo novos acessos até que alguém com permissão intervenha.

**Quem pode desbloquear:**

- **Administradores**: qualquer usuário, de **qualquer empresa**.
- **Supervisores**: apenas usuários **da sua própria empresa**.

![Screenshot 2025-08-28 at 11.46.51.png](Screenshot_2025-08-28_at_11.46.51.png)

![Screenshot 2025-08-28 at 11.46.44.png](Screenshot_2025-08-28_at_11.46.44.png)

**Como desbloquear:** acesse **Permissões de Usuários** → localize o usuário → **editar**. Quando a conta está bloqueada, surge o botão **Desbloquear Usuário** (ao lado de **Desativar Usuário**). Clique para liberar o acesso; o usuário poderá autenticar novamente com as credenciais válidas. Se, no cadastro, a opção **Alterar senha após o acesso** estiver marcada para o método habilitado, no primeiro login ele será direcionado à tela de **definição de nova senha** com as regras de complexidade.

![Screenshot 2025-08-28 at 11.47.43.png](Screenshot_2025-08-28_at_11.47.43.png)

## GERENCIAMENTO DE EMPRESAS

A tela **Empresas** oferece uma visão integrada com o **Datasul (TOTVS)**: o Indfour consulta a **API do Datasul** e apresenta, de forma somente-leitura, as empresas cadastradas no ERP. Isso significa que **não há edição pelo Indfour** — quaisquer alterações feitas no Datasul **são refletidas automaticamente** aqui.

No topo, a barra de filtros permite **combinar critérios** para localizar rapidamente um registro (busca livre + filtros por **Empresa** e **CNPJ**, com botão **X** para limpar). A tabela lista **Nome da Empresa** e **CNPJ**, com paginação configurável (*Itens por página*). 

![Screenshot 2025-08-28 at 11.52.02.png](Screenshot_2025-08-28_at_11.52.02.png)

Ao clicar na **seta** à direita de uma linha, abre-se a **visualização detalhada**: **ID**, **Código do Estabelecimento**, **Nome**, **Nome Abreviado**, **CNPJ** e **Endereço** (País, Estado, Cidade e Logradouro). Essa tela é **informativa** — não possui ações de gravação — reforçando que o **ponto único de manutenção** dos dados corporativos é o Datasul.

![Screenshot 2025-08-28 at 11.52.21.png](Screenshot_2025-08-28_at_11.52.21.png)

---

### 🎯 Conclusão

O **Indfour** é uma plataforma industrial completa que **adquire, normaliza e historiza** dados das extrusoras via **Modbus**, calcula **OEE diário** por máquina e por empresa e enriquece esse contexto com **integração nativa ao Datasul (TOTVS)**. Em um único ambiente, o sistema **padroniza TAGs**, centraliza indicadores, **orquestra alarmes** e oferece **painéis operacionais e executivos** para acompanhamento em tempo real e análises retroativas. A **governança de acesso** e a reutilização de grupos de TAGs garantem consistência entre equipamentos e escalabilidade na gestão.

Mais que visibilidade, o Indfour entrega **rastreabilidade e decisão baseada em dados**: o **historiamento** transforma leituras de campo em **séries históricas confiáveis**, base para metas, auditorias, melhoria contínua e manutenção preditiva. É o passo essencial para uma **Indústria 4.0** sofisticada — onde automação, integração com ERP e analytics trabalham juntos para **reduzir perdas, aumentar disponibilidade e elevar a performance** do chão de fábrica.