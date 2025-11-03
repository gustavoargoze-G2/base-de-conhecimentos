# Users

Responsável: Leonardo Coelho Ruas

### **👤 Criar Novo Usuário**

- **Rota:** `POST /user`
- **Autenticação e Autorização:**
    - Protegido pelo guard de políticas (`CheckPolicies`).
    - Requer a permissão: `CREATE` para o recurso `User`.
- **Request Body:**
    - **Formato esperado:**
        
        ```json
        {
          "name": "string",
          "email": "string",
          "role": "ADMIN"
        }
        ```
        
    - **Campos:**
        - `name` (string, obrigatório): Nome completo do usuário.
        - `email` (string, obrigatório): Endereço de e-mail do usuário.
        - `role` (enum, obrigatório): Papel do usuário no sistema. Pode ser um dos valores do enum Role: `ADMIN`, `SUPERADMIN`, `CUSTOMER`
- **Respostas:**
    - `204 No Content`: Usuário criado com sucesso.
    - `400 Bad Request`: O e-mail informado já está em uso.
- **Descrição:**
    - Essa rota cria um novo usuário no sistema. Caso o e-mail informado já esteja registrado, será retornado erro de validação. Após a criação, um e-mail de boas-vindas é enviado ao usuário.

### **📄 Listar Usuários**

- **Rota:** `GET /user`
- **Autenticação e Autorização:**
    - Protegido pelo guard de políticas (`CheckPolicies`).
    - Requer a permissão: `LIST` sobre o recurso `User`.
- **Query Params:**
    - `page` (number, opcional): Página da listagem (padrão: `1`).
    - `perPage` (number, opcional): Quantidade de registros por página. Valores permitidos: `10`, `20`, `50`, `100` (padrão: `10`).
    - `search` (string, opcional): Termo de busca que será aplicado no `nome` ou `email`.
- **Exemplo de Requisição:**

```
GET /user?page=1&perPage=20&search=john
Authorization: Bearer <token>

```

- **Resposta:**

```json
{
  "data": [
    {
      "id": 1,
      "name": "John Doe",
      "email": "john.doe@example.com",
      "role": "ADMIN",
      "isActive": true,
      "loginAttempts": 0,
      "imageUrl": "https://cdn.example.com/profiles/john.jpg",
      "createdAt": "2024-12-12T14:00:00.000Z",
      "updatedAt": "2025-01-01T10:00:00.000Z"
    }
    // ...outros usuários
  ],
  "meta": {
    "total": 250,
    "page": 1,
    "perPage": 20
  }
}

```

- **Descrição:**
    - Essa rota permite listar os usuários cadastrados, com suporte a paginação e filtro por nome ou email. A resposta inclui os dados dos usuários (exceto senha) e metadados sobre a paginação.

### **📄 Listar Usuários com Papel de Cliente (CUSTOMER)**

- **Rota:** `GET /user/customers`
- **Autenticação e Autorização:**
    - Protegido pelo guard de políticas (`CheckPolicies`).
    - Requer a permissão: `LIST` aplicada sobre o recurso `User`.
- **Query Params:**
    - **Formato esperado:**
        
        ```json
        {
          "page": 1,
          "perPage": 10,
          "search": "nome ou email"
        }
        
        ```
        
    - **Campos:**
        - `page` (number, opcional – padrão: 1): Página atual da listagem.
        - `perPage` (number, opcional – valores permitidos: 10, 20, 50, 100 – padrão: 10): Quantidade de itens por página.
        - `search` (string, opcional): Filtro de busca por nome ou e-mail do usuário.
- **Descrição:**
    - Essa rota lista todos os usuários que possuem o papel de `CUSTOMER` (clientes), com suporte a paginação e busca por nome ou e-mail.
- **Resposta:**
    - **Exemplo de resposta de sucesso:**
        
        ```json
        {
          "data": [
            {
              "id": "uuid",
              "name": "João da Silva",
              "email": "joao@email.com",
              "role": "CUSTOMER",
              "isActive": true,
              "loginAttempts": 0,
              "imageUrl": "https://cdn.exemplo.com/perfil.jpg"
            }
          ],
          "meta": {
            "total": 42,
            "page": 1,
            "perPage": 10
          }
        }
        
        ```
        

### **🔍 Buscar Usuário por ID**

- **Rota:** `GET /user/:id`
- **Autenticação e Autorização:**
    - Protegido pelo guard de políticas (`CheckPolicies`).
    - Requer política de autorização: `Action.READ` no recurso `User`.
- **Parâmetros de Rota:**
    - `id` (string, obrigatório): ID do usuário que será buscado.
- **Response:**
    - **Status 200 – OK**
        - Retorna os dados do usuário encontrado.
        
        ```json
        {
          "id": "uuid",
          "name": "João da Silva",
          "email": "joao@email.com",
          "role": "ADMIN",
          "isActive": true,
          "loginAttempts": 0,
          "imageUrl": "https://example.com/image.jpg",
          "createdAt": "2024-01-01T00:00:00.000Z",
          "updatedAt": "2024-06-01T00:00:00.000Z"
        }
        
        ```
        
- **Erros Possíveis:**
    - **404 – Not Found**
        - Usuário não encontrado.
        
        ```json
        {
          "statusCode": 404,
          "message": "User not found",
          "error": "Not Found"
        }
        
        ```
        
- **Descrição:**
    - Essa rota permite recuperar os dados de um usuário específico com base em seu ID. É necessário ter permissão de leitura (`READ`) sobre o recurso `User`.

### **🔐 Alterar Senha de Usuário**

- **Rota:** `PATCH /user/change-password`
- **Autenticação e Autorização:**
    - Protegido pelo guard `AuthGuard`.
    - Requer que o usuário esteja autenticado.
- **Request Body:**
    - **Formato esperado:**
    
    ```json
    {
        "password": "NovaSenha@123",
        "password_confirm": "NovaSenha@123"
    }
    
    ```
    
    - **Campos:**
        - `password` (string, obrigatório): Nova senha do usuário. Deve atender aos critérios de senha forte:
            - Pelo menos 1 letra maiúscula.
            - Pelo menos 1 letra minúscula.
            - Pelo menos 1 número.
            - Pelo menos 1 símbolo.
            - Mínimo de 1 caractere no total (ajustar conforme necessário).
        - `password_confirm` (string, obrigatório): Confirmação da nova senha. Deve ser igual ao campo `password`.
- **Resposta de Sucesso:**
    - Código: `200 OK`
    - Corpo: Objeto `User` atualizado com a senha alterada (exceto o campo `password`, que é excluído do retorno).
    
    ```json
    {
        "id": "uuid-do-usuario",
        "name": "Nome do Usuário",
        "email": "usuario@email.com",
        "role": "USER",
        "isActive": true
    }
    
    ```
    
- **Descrição:**
    - Essa rota permite que um usuário autenticado altere sua própria senha. A senha é armazenada de forma segura utilizando hash (`bcrypt`).
    - O campo `password_confirm` deve ser idêntico ao `password`, caso contrário uma validação impedirá o envio.
- **Exceções Possíveis:**
    - `400 Bad Request`: Se as senhas não coincidirem ou não atenderem aos requisitos mínimos de segurança.
    - `401 Unauthorized`: Se o token de autenticação não for fornecido ou for inválido.

### **🗑️ Deletar Usuário**

- **Rota:** `DELETE /user/:id`
- **Autenticação e Autorização:**
    - Verifica política com `@CheckPolicies`.
    - Requer a permissão: `DELETE` sobre a entidade `User`.
- **Parâmetros de Rota:**
    - `id` (string, obrigatório): ID do usuário que será deletado.
- **Resposta:**
    - **Código 204 (No Content):** Indica que o usuário foi deletado com sucesso.
    - Nenhum conteúdo é retornado no corpo da resposta.
- **Descrição:**
    - Essa rota realiza a exclusão lógica (soft delete) de um usuário com base em seu ID. O registro não é removido do banco de dados, mas marcado como excluído.

## Rotas de SuperAdmin

### **👤 Criar Novo Administrador**

- **Rota:** `POST /user/admin`
- **Autenticação e Autorização:**
    - Protegido pelo guard de SuperAdmin (SuperAdminGuard).
    - Requer que o usuário seja um SuperAdmin (SuperAdminOnly).
- **Request Body:**
    - **Formato esperado:**
        
        ```sql
        {
        "name": "string",
        "email": "string"
        "position": "string"
        }
        ```
        
    - **Campos:**
        - name (string, obrigatório): Nome completo do administrador.
        - email (string, obrigatório): Endereço de e-mail do administrador.
        - position (string, obrigatório): Cargo do administrador.
- **Respostas:**
    - `204 No Content`: Administrador criado com sucesso.
    - `400 Bad Request`: O e-mail informado já está em uso.
- **Descrição:**
    - Essa rota cria um novo administrador no sistema. Caso o e-mail informado já esteja registrado, será retornado erro de validação. O administrador criado terá o papel `ADMIN` atribuído automaticamente.

### **👤 Atualizar Administrador**

- **Rota:** `PATCH /user/admin/:id`
- **Autenticação e Autorização:**
    - Protegido pelo guard de SuperAdmin (`SuperAdminGuard`).
    - Requer que o usuário seja um SuperAdmin (`SuperAdminOnly`).
- **Request Body:**
    - **Formato esperado:**
        
        ```sql
        {
        
        "name": "string",
        "email": "string",
        "position": "string",
        "isActive": boolean
        
        }
        ```
        
    - **Campos:**
        - name (string, opcional): Nome completo do administrador.
        - email (string, opcional): Endereço de e-mail do administrador.
        - position (string, opcional): Cargo do administrador.
        - `isActive` (boolean, obrigatório): Indica se o administrador está ativo.
- **Parâmetros de Rota:**
    - id (string, obrigatório): Identificador único do administrador a ser atualizado.
- **Respostas:**
    - `200 OK`: Administrador atualizado com sucesso. Retorna os dados atualizados do administrador.
    - `400 Bad Request`: O e-mail informado já está em uso.
    - `404 Not Found`: Administrador não encontrado.
- **Descrição:**
    - Essa rota atualiza os dados de um administrador existente no sistema. Caso o e-mail informado já esteja registrado por outro usuário, será retornado erro de validação. Apenas administradores com o papel `SuperAdmin` podem acessar essa rota.

### **🔍 Obter Administrador por ID**

- **Rota:** `GET /user/admin/:id`
- **Autenticação e Autorização:**
    - Protegido pelo guard de SuperAdmin (`SuperAdminGuard`).
    - Requer que o usuário seja um SuperAdmin (`SuperAdminOnly`).
- **Parâmetros de Rota:**
    - id (string, obrigatório): Identificador único do administrador a ser buscado.
- **Respostas:**
    - `200 OK`: Retorna os dados do administrador (User Entity).
    - `400 Bad Request`: O usuário encontrado não possui o papel de administrador.
    - `404 Not Found`: Administrador não encontrado.
- **Descrição:**
    - Essa rota busca os dados de um administrador específico no sistema com base no seu ID. Caso o usuário não seja encontrado ou não tenha o papel ADMIN, será retornado um erro apropriado.

### **🔍 Listar Administradores**

- **Rota:** `GET /user/admin`
- **Autenticação e Autorização:**
    - Protegido pelo guard de SuperAdmin (`SuperAdminGuard`).
    - Requer que o usuário seja um SuperAdmin (`SuperAdminOnly`).
- **Parâmetros de Query:**
    - page (number, opcional): Número da página para paginação. Valor padrão: `1`.
    - perPage (number, opcional): Número de itens por página. Valor padrão: `10`.
    - search (string, opcional): Termo de busca para filtrar administradores pelo nome, e-mail ou cargo.
- **Respostas:**
    - `200 OK`: Retorna uma lista paginada de administradores.
        
        ```sql
        {
        "data": [
        		{
        		"id": "string",
        		"name": "string",
        		"email": "string",
        		"position": "string",
        		"role": "ADMIN",
        		"createdAt": "string",
        		"updatedAt": "string"
        		}
        ],
        	"meta": {
        	"page": 1,
        	"perPage": 10,
        	"total": 100
        	}
        }
        ```
        
    - `400 Bad Request`: Parâmetros de consulta inválidos.
- **Descrição:**
    - Essa rota retorna uma lista paginada de administradores (ADMIN e SUPERADMIN) no sistema. É possível filtrar os resultados utilizando o parâmetro search, que busca por nome, e-mail ou cargo. Apenas usuários com o papel `SuperAdmin` podem acessar essa rota.