# Documentação Técnica - Guia de Estruturação

Responsável: Jonathan Rodrigues

## Introdução

Aqui deve ser feita uma breve descrição sobre o projeto, seu contexto e a motivação para sua criação.

**Exemplo:**

> O sistema XYZ é uma API desenvolvida para gerenciar usuários e autenticação via JWT. O objetivo é oferecer um serviço robusto para integração com múltiplos clientes.Objetivo do Projeto
> 

---

Explique o que o projeto faz e qual problema ele resolve.

**Exemplo:**

> O projeto visa fornecer um sistema de autenticação seguro, utilizando JWT, com gerenciamento completo de usuários.
> 

---

## Links

GIt:   [`git@bitbucket.org](mailto:git@bitbucket.org):going2-mobile/landing-page.git`

Cloud:  `[https://console.cloud.google.com/run?authuser=1&inv=1&invt=AbqT4g&project=landing-page-g2](https://console.cloud.google.com/run?authuser=1&inv=1&invt=AbqT4g&project=landing-page-g2)`
Url Prod: `lp.going2.com.br`

---

## Arquitetura do Sistema

Descreva a arquitetura geral do projeto, incluindo diagramas se necessário.

**Exemplo de estrutura:**

- **Backend:** Node.js com NestJS.
- **Frontend:** Next.js com Redux.
- **Banco de Dados:** PostgreSQL/MySQL com TypeORM.
- **Infraestrutura:** Docker com Docker Compose.

**Diagrama de Arquitetura:**

![image.png](image.png)

---

## Tecnologias Utilizadas

Liste todas as tecnologias utilizadas no projeto.

**Exemplo:**

- **Linguagem:** TypeScript
- **Framework Backend:** NestJS
- **Banco de Dados:** PostgreSQL
- **ORM:** TypeORM
- **Autenticação:** JWT
- **Gerenciamento de Estado:** Redux
- **Hospedagem:** AWS EC2

---

## Instalação e Configuração

Explique como instalar e configurar o projeto.

### Pré-requisitos:

- Node.js 20+
- Docker e Docker Compose
- PostgreSQL/MySQL instalado (caso não utilize Docker)

### Instalação:

```bash
bash
CopiarEditar
git clone https://github.com/usuario/repo.git
cd repo
npm install

```

### Configuração do `.env`:

```
ini
CopiarEditar
NODE_ENV=production
DB_TYPE=postgres
DB_HOST=localhost
DB_PORT=5432
DB_USER=user
DB_PASSWORD=senha
DB_NAME=database
JWT_SECRET=segredo

```

### Rodando o projeto:

```bash
bash
CopiarEditar
docker-compose up -d
npm run start

```

---

## Banco de Dados

Descreva a estrutura do banco de dados, incluindo diagramas e scripts de migração.

**Diagrama de Entidades e Relacionamentos (ER)**

(Adicione um diagrama visual)

**Exemplo de Tabela (SQL):**

```sql
sql
CopiarEditar
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  password VARCHAR(255) NOT NULL
);

```

---

## Endpoints da API

Se o projeto existir Swagger em sua arqutetura faça:

Link documentação Swagger: http://localhost/api-docs/
Usuários 
**Rota:** `POST /users`
Esta rota cria os usuários do sistema, esse usuário irá acessar o sistema admin e o app [bla,bla,bla,bla]

Caso o projeto não tenha a documentação via swager, seguir dessa fora 

Documente os endpoints da API REST.

### **Usuário - Criar**

- **Rota:** `POST /users`
    
    Esta rota cria os usuários do sistema, esse usuário irá acessar o sistema admin e o app [bla,bla,bla,bla]
    
- **Request Body:**
    
    ```json
    json
    CopiarEditar
    {
      "name": "Jonathan",
      "email": "jonathan@email.com",
      "password": "senha123"
    }
    
    ```
    
- **Response (201 Created):**
    
    ```json
    json
    CopiarEditar
    {
      "id": 1,
      "name": "Jonathan",
      "email": "jonathan@email.com"
    }
    
    ```
    

Repita esse formato para cada endpoint.

---

## Autenticação e Segurança

Descreva o método de autenticação e segurança do sistema.

- **Método:** JWT
- **Esquema:** Bearer Token
- **Exemplo de uso:**
    
    ```bash
    bash
    CopiarEditar
    curl -X GET https://api.meusistema.com/users -H "Authorization: Bearer <token>"
    
    ```
    

 **Boas práticas de segurança**:

- Armazene senhas com **bcrypt**.
- Proteja endpoints sensíveis com **middleware de autenticação**.
- Use **HTTPS** para comunicações seguras.

---

## Padrões e Convenções

Explique os padrões de código e convenções seguidas.

- **Padrão de código:** Clean Code + SOLID
- **Linting:** ESLint + Prettier
- **Commits:** Conventional Commits (`feat:`, `fix:`, `chore:`)
- **Branches:** Git Flow (`main`, `develop`, `feature/*`, `hotfix/*`)

---

## Testes

Detalhe como testar o projeto.

- **Testes unitários:** Jest
- **Testes de integração:** Supertest
- **Rodar todos os testes:**
    
    ```bash
    bash
    CopiarEditar
    npm run test
    
    ```
    
- **Exemplo de teste unitário:**
    
    ```tsx
    typescript
    CopiarEditar
    describe('UserService', () => {
      it('should create a user', async () => {
        const user = await service.createUser({ name: 'Jonathan', email: 'j@example.com', password: 'senha123' });
        expect(user).toHaveProperty('id');
      });
    });
    
    ```
    

---

## Deployment

Explique como fazer o deploy do projeto.

### **Build da aplicação**

```bash
bash
CopiarEditar
npm run build

```

### **Deploy no Docker**

```bash
bash
CopiarEditar
docker-compose up --build -d

```

**Hospedagem recomendada:** AWS, DigitalOcean, Heroku.

---

## Manutenção e Suporte

Explique como contribuir e manter o projeto.

- **Como abrir uma issue**
    
    Descreva o problema e os passos para reproduzi-lo.
    
- **Fluxo de contribuição**
    1. Fork no repositório
    2. Criar uma branch (`feature/nova-funcionalidade`)
    3. Abrir um PR para `develop`

---

## Referências

Inclua links úteis e documentação relevante.

- Documentação NestJS
- [TypeORM](https://typeorm.io/)
- [JWT](https://jwt.io/)

---