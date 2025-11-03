# Documentação Técnica - Lumen API

Responsável: Leonardo Coelho Ruas

## Introdução

O objetivo deste projeto é o desenvolvimento de uma plataforma digital moderna para a Lumen Peregrinações e Turismo, que permita a compra automatizada de pacotes de viagens, junto a um sistema sólido e inteligente de gestão administrativa.

## Links

Git:   [https://github.com/Going2Custom/lumen-api](https://github.com/Going2Custom/lumen-api)

Cloud Stag: [https://console.cloud.google.com/welcome?hl=pt-br&inv=1&invt=AbyzZA&project=lumen-stag](https://console.cloud.google.com/welcome?hl=pt-br&inv=1&invt=AbyzZA&project=lumen-stag)

Cloud Prod: [https://console.cloud.google.com/welcome?hl=pt-br&inv=1&invt=AbyzZA&project=lumen-prod-470421](https://console.cloud.google.com/welcome?hl=pt-br&inv=1&invt=AbyzZA&project=lumen-prod-470421)
Url Prod: Não definido

Url Stag: [https://lumen-website-backend-74644375897.us-east1.run.app](https://lumen-website-backend-74644375897.us-east1.run.app/)

---

## Arquitetura do Sistema

O sistema foi desenvolvido utilizando o framework NestJS, que fornece uma arquitetura modular e escalável baseada em TypeScript. O projeto utiliza o TypeORM como ORM para mapeamento de entidades e gerenciamento das operações no banco de dados PostgreSQL, garantindo consistência, segurança e facilidade de manutenção.

A estrutura do projeto foi organizada em módulos, cada um responsável por um domínio específico da aplicação, promovendo separação de responsabilidades e facilitando a expansão futura do sistema.

---

## Tecnologias Utilizadas

**Core Framework:**

- NestJS: Framework Node.js para aplicações escaláveis
- TypeScript: Linguagem de programação com tipagem estática
- PostgreSQL: Banco de dados relacional
- TypeORM: ORM para TypeScript e JavaScript

**Autenticação e Segurança:**

- Jwt (JSON Web Tokens): token de autenticação
- bcrypt: senhas salvas com criptografia
- Passport: Middleware de autenticação

**Integrações Externas**

- Google Cloud Platform:
    - Cloud Storage (armazenamento de arquivos)

**Ferramentas de Desenvolvimento**

- ESLint:
    - Linting de código
- Prettier:
    - Formatação de código

---

## Instalação e Configuração

### Pré-requisitos:

- Node.js 22+
- Docker e Docker Compose

### Instalação:

```bash
git clone git@github.com:Going2Custom/lumen-api.git
cd lumen-api
npm install
```

### Configuração do `.env`:

```bash
PORT=

# Database
POSTGRES_TYPE=
POSTGRES_HOST=
POSTGRES_PORT=
POSTGRES_USER=
POSTGRES_PASSWORD=
POSTGRES_DB=
POSTGRES_SCHEMA=

# JWT
JWT_SECRET=
JWT_EXPIRES_IN=

# Frontend
URL_FRONT=

# Branding
LOGO_URL=

# Email (SMTP)
EMAIL_HOST=
EMAIL_PORT=
EMAIL_USERNAME=
EMAIL_PASSWORD=

# Company Info
URL_SUPPORT=
COMPANY_NAME=

# Google OAuth
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_CALLBACK_URL=

# Google Cloud
GCP_BUCKET_NAME=
GOOGLE_APPLICATION_CREDENTIALS=

AGENT_SUBSCRIPTION_EMAIL_TO=
```

### Rodando o projeto:

```bash
docker-compose up -d

-> se necessário rode as migrations com
npm run migration:run

-> se necessário rode os seeders com
npm run seed

npm run start:dev
```

---

## Banco de Dados

**Lista de Tabelas**

- **internal_notifications**
    
    Notificações internas do sistema.
    
- **banners**
    
    Banners exibidos na aplicação
    
- **users**
    
    Usuários cadastrados na plataforma.
    
- **customer_infos**
    
    Informações detalhadas sobre os clientes.
    
- **package_travel_supplier**
    
    Relação entre pacotes de viagem e fornecedores.
    
- **payment_methods**
    
    Métodos de pagamento aceitos.
    
- **suppliers**
    
    Fornecedores de produtos ou serviços.
    
- **categories**
    
    Categorias para classificação de pacotes.
    
- **package_travel_categories**
    
    Categorias específicas para pacotes de viagem.
    
- **code_validations**
    
    Códigos de validação (ex: autenticação, confirmação de cadastro).
    
- **coupons**
    
    Cupons de desconto de pacotes.
    
- **package_travels**
    
    Pacotes de viagem oferecidos.
    
- **supplier_types**
    
    Tipos de fornecedores.
    
- **supplier_infos**
    
    Informações adicionais sobre fornecedores.
    
- **package_travel_archives**
    
    Arquivos/documentos relacionados a pacotes de viagem.
    
- **discount**
    
    Regras e valores de descontos para métodos de pagamento.
    
- **package_travel_payment_method**
    
    Métodos de pagamento específicos para pacotes de viagem.
    
- **other_expenses**
    
    Outras despesas relacionadas à operação.
    
- **migrations**
    
    Tabela de migrações executadas.
    

**Diagrama de Entidades:** [https://miro.com/app/board/uXjVJRmDAwQ=/](https://miro.com/app/board/uXjVJRmDAwQ=/)

---

## Endpoints da API

Os endpoints da API estão documentados utilizando o padrão Swagger. Para ter acesso
completo a todos endpoints, basta acessar a URL abaixo.

- Link Lumen Swagger : [https://lumen-website-backend-74644375897.us-east1.run.app/api/docs](https://lumen-website-backend-74644375897.us-east1.run.app/api/docs)

---

## Autenticação e Segurança

- **Método:** JWT
- **Esquema:** Bearer Token
- **Exemplo de uso:**
    
    ```bash
    curl -X GET https://lumen-website-backend-74644375897.us-east1.run.app/users -H "Authorization: Bearer <token>"
    ```
    

**Sistema de Autenticação**

- JWT Tokens: Tokens de autenticação
- Role-based Access: Controle de acesso por perfis

**Guards Implementados**

- JwtAuthGuard: Validação de token jwt
- PoliciesGuard: Controle de acesso por roles

**Níveis de Acesso**

- ADMIN: Acesso administrativo (usuário painel admin)
- OPERATOR: Acesso administrativo de operador (usuário painel admin)
- FINANCIAL: Acesso administrativo financeiro (usuário painel admin)
- CUSTOMER: Acesso de cliente (usuário site)

**Segurança de Dados**

- Validação de entrada com class-validator
- Senhas criptografadas com bcrypt

---

## Padrões e Convenções

**Estrutura de Código**

● Controllers: Recebem requisições HTTP e delegam para services
● Services: Contêm lógica de negócio
● Repositories: Acesso aos dados
● DTOs: Validação e transformação de dados
● Entities: Mapeamento de tabelas do banco

**Nomenclatura**

- Classes em PascalCase
- Métodos e variáveis em camelCase
- Arquivos em kebab-case
- Constantes em UPPER_SNAKE_CASE
- Tabelas em lower_snake_case

---

## Deployment

Feito no Cloud Build e Cloud Run com os seguintes arquivos de configuração:

cloudbuild.yaml

```bash
steps:
  - id: Build and tag container image
    name: gcr.io/cloud-builders/docker
    script: >
      docker build --no-cache 
      -t $_ARTIFACT_REGISTRY_REPOSITORY/$_IMAGE_NAME:latest 
      -t $_ARTIFACT_REGISTRY_REPOSITORY/$_IMAGE_NAME:$COMMIT_SHA 
      . -f Dockerfile
    automapSubstitutions: true

  - id: Push container images to Artifact Registry
    name: 'gcr.io/cloud-builders/docker'
    script: |
      docker push $_ARTIFACT_REGISTRY_REPOSITORY/$_IMAGE_NAME:latest 
      docker push $_ARTIFACT_REGISTRY_REPOSITORY/$_IMAGE_NAME:$COMMIT_SHA
    automapSubstitutions: true

  - id: Deploy service to Cloud Run
    name: 'gcr.io/google.com/cloudsdktool/cloud-sdk'
    script: >
      gcloud run services update $_SERVICE_NAME 
      --region=$_SERVICE_REGION 
      --image=$_ARTIFACT_REGISTRY_REPOSITORY/$_IMAGE_NAME:$COMMIT_SHA 
      --platform=managed
    automapSubstitutions: true

timeout: 900s

options:
  logging: CLOUD_LOGGING_ONLY
  dynamicSubstitutions: true
  machineType: E2_HIGHCPU_8

substitutions:
  _SERVICE_NAME: lumen-website-backend
  _SERVICE_REGION: us-east1
  _IMAGE_NAME: lumen-website-backend
  _ARTIFACT_REGISTRY_REPOSITORY: ${_SERVICE_REGION}-docker.pkg.dev/${PROJECT_ID}/lumen-website-backend
```

Dockerfile:

```bash
FROM node:20-alpine AS builder

WORKDIR /usr/src/app

COPY package*.json ./

RUN npm install

COPY . .

RUN npm run build

FROM node:20-alpine

WORKDIR /usr/src/app

COPY --from=builder /usr/src/app/dist ./dist
COPY --from=builder /usr/src/app/templates ./templates

COPY package*.json ./

RUN npm install --omit=dev

EXPOSE 3000

CMD ["sh", "-c", "npx typeorm migration:run -d dist/data-source.js && node dist/main"]
```

---

## Referências

**Documentações Oficiais**

- NestJS Documentation
    - [https://docs.nestjs.com/](https://docs.nestjs.com/)
- TypeORM Documentation
    - [https://typeorm.io/docs/getting-started/](https://typeorm.io/docs/getting-started/)
- PostgreSQL Documentation
    - [https://www.postgresql.org/docs/](https://www.postgresql.org/docs/)
- Google Cloud APIs
    - [https://cloud.google.com/apis](https://cloud.google.com/apis)

---