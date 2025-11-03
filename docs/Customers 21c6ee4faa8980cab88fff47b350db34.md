# Customers

Responsável: Leonardo Coelho Ruas

### **🔄 Atualizar Informações de Cliente**

- **Rota:** `PATCH /customers/:userId`
- **Autenticação e Autorização:**
    - Verifica permissões com `@CheckPolicies((ability: AppAbility) => ability.can(Action.UPDATE, User))`.
- **Request Params:**
    - `userId` (string, obrigatório): ID do cliente a ser atualizado.

---

### **📦 Request Body**

- **Formato esperado:**

```json
{
  "institution": {
    "institution": "Universidade Federal",
    "campus": "Campus Central",
    "course": "Engenharia de Software",
    "academicDegree": "Bacharelado",
    "shift": "MORNING",
    "class": "A1"
  },
  "info": {
    "contractId": "123456789",
    "gender": "MALE",
    "isPcd": false,
    "sendNotice": true,
    "documentNumber": "12345678900",
    "maritalStatus": "SINGLE",
    "rg": "MG1234567",
    "issuingBody": "SSP",
    "birthCountry": "Brasil",
    "birthCity": "Belo Horizonte",
    "observation": "Aluno com bolsa integral",
    "inhibitContent": false,
    "phone": "+5531999999999",
    "phoneCompany": "+5531999998888",
    "residentialPhone": "+553132165432",
    "comercialPhone": "+553134567890",
    "extension": "101",
    "cep": "30140-110",
    "street": "Av. Afonso Pena",
    "addressNumber": "1000",
    "complement": "Apto 301",
    "neighbourhood": "Centro",
    "city": "Belo Horizonte",
    "state": "MG"
  },
  "filliation": {
    "isDead": false,
    "motherName": "Maria Silva",
    "motherCpf": "12345678901",
    "motherEmail": "maria@example.com",
    "issuingBody": "SSP",
    "residentialPhone": "+553132112233"
  }
}

```

---

### **🧾 Campos**

### 🔹 `institution` (opcional) — Informações acadêmicas do cliente:

- `institution`: Nome da instituição de ensino.
- `campus`: Nome do campus.
- `course`: Curso do aluno.
- `academicDegree`: Grau acadêmico (ex: Bacharelado, Licenciatura).
- `shift`: Turno (`MORNING`, `AFTERNOON`, `NIGHT` ou `FULL_TIME` - conforme `ShiftEnum`).
- `class`: Turma do aluno.

### 🔹 `info` (opcional) — Dados pessoais e de contato:

- `contractId` (**obrigatório**): ID do contrato do aluno.
- `gender`: Gênero (`MALE`, `FEMALE`, ou `OTHER` - conforme `GenderEnum`).
- `isPcd`: Indica se é pessoa com deficiência.
- `sendNotice`: Se o cliente deseja receber avisos.
- `documentNumber`: Número do documento principal (ex: CPF).
- `maritalStatus`: Estado civil (ex: `SINGLE`, `MARRIED`, `DIVORCED` ou `WIDOWED` - conforme `MaritalStatusEnum`).
- `rg`: Registro Geral (identidade).
- `issuingBody`: Órgão emissor do RG.
- `birthCountry`, `birthCity`: Local de nascimento.
- `observation`: Observações gerais.
- `inhibitContent`: Indica se certos conteúdos devem ser inibidos.
- Telefones: `phone`, `phoneCompany`, `residentialPhone`, `comercialPhone`, `extension`.
- Endereço: `cep`, `street`, `addressNumber`, `complement`, `neighbourhood`, `city`, `state`.

### 🔹 `filliation` (opcional) — Informações de filiação:

- `isDead`: Indica se o responsável está falecido.
- `motherName`, `motherCpf`, `motherEmail`: Dados da mãe.
- `issuingBody`: Órgão emissor do documento da mãe.
- `residentialPhone`: Telefone residencial da mãe.

---

### **✅ Resposta**

- **Código:** `200 OK`
- **Descrição:** Cliente atualizado com sucesso (sem corpo de resposta).

---

### **⚠️ Erros possíveis**

- `422 Unprocessable Entity`: Usuário não encontrado.

### **👤 Listar Clientes**

- **Rota:** `GET /customers`
- **Autenticação e Autorização:**
    - Protegido pelo guard de políticas (CheckPolicies).
    - Requer a permissão: LIST para o recurso CustomerInfo.
- **Parâmetros de Query:**
    - **Formato esperado:**
        
        ```sql
        {
        "page": 1,
        "perPage": 10,
        "search": "string",
        "contractId": "string"
        }
        ```
        
    - **Campos:**
        - `page` (number, opcional): Número da página para paginação. Valor padrão: `1`.
        - `perPage` (number, opcional): Número de itens por página. Valor padrão: `10`.
        - `search` (string, opcional): Termo de busca para filtrar clientes pelo nome ou número do documento.
        - `contractId` (string, opcional): ID do contrato para filtrar clientes associados a um contrato específico.
- **Respostas:**
    - `200 OK`: Retorna uma lista paginada de clientes.
    - `400 Bad Request`: Parâmetros de consulta inválidos.
- **Descrição:**
    - Essa rota retorna uma lista paginada de clientes no sistema. É possível filtrar os resultados utilizando os parâmetros `search` (para buscar por nome ou número do documento) e `contractId` (para buscar clientes associados a um contrato específico). Apenas usuários com permissão para listar informações de clientes podem acessar essa rota.

### **📄 Listar Clientes (Usuários com Papel de Cliente)**

- **Rota:** `GET /customers`
- **Autenticação e Autorização:**
    - Protegido pelo guard `AuthGuard`.
    - Requer permissão: `LIST` sobre a entidade `CustomerInfo` (verificada via `CheckPolicies`).
- **Query Params:**
    - **`page`** (number, opcional): Página da listagem (padrão: 1).
    - **`perPage`** (number, opcional): Quantidade de itens por página. Valores aceitos: `10`, `20`, `50`, `100`. Padrão: `10`.
    - **`search`** (string, opcional): Texto de busca que será aplicado sobre `user.name` ou `customerInfo.documentNumber`.
    - **`contractId`** (string, opcional): ID do contrato para filtrar clientes vinculados a ele.
- **Descrição:**
    - Retorna uma lista paginada de usuários com o papel de cliente, podendo ser filtrada por nome, número de documento ou contrato.
- **Exemplo de Requisição:**

```
GET /customers?page=1&perPage=20&search=joao&contractId=abc123

```

- **Resposta de Sucesso:**

```json
{
  "data": [
    {
      "id": "string",
      "name": "João da Silva",
      "email": "joao@email.com",
      "role": "CUSTOMER",
      "isActive": true,
      "customerInfo": {
        "documentNumber": "123.456.789-00",
        "contractId": "abc123"
      }
    },
    ...
  ],
  "meta": {
    "page": 1,
    "perPage": 20,
    "total": 150
  }
}

```

- **Campos do Response:**
    - `data` (array): Lista de usuários com papel `CUSTOMER`.
    - `meta.page` (number): Página atual.
    - `meta.perPage` (number): Quantidade de registros por página.
    - `meta.total` (number): Total de registros encontrados com os filtros aplicados.

### **🚫 Validar Linhas Inválidas de Importação em Massa**

- **Rota:** `PATCH /customers/invalid-bulk-lines`
- **Autenticação e Autorização:**
    - Protegido pelo guard `AuthGuard`.
    - Requer permissão: CREATE sobre a entidade User (verificada via `CheckPolicies`).
- **Request Body:**
    - **Formato esperado:**
    
    ```json
    {
      "customers": [
        {
          "name": "string",
          "email": "string",
          "info": {
            "contractId": "string",
            "documentNumber": "string"
          }
        }
      ]
    }
    
    ```
    
    - **Campos:**
        - `customers` (array de objetos, obrigatório): Lista de clientes a serem validados.
            - `name` (string, obrigatório): Nome do cliente.
            - `email` (string, obrigatório): E-mail do cliente.
            - `info` (objeto, obrigatório):
                - `contractId` (string, obrigatório): ID do contrato associado ao cliente.
                - `documentNumber` (string, obrigatório): Documento do cliente.
- **Resposta de Sucesso:**
    - **Código:** `200 OK`
    - **Formato:**
    
    ```json
    [2, 4, 5]
    
    ```
    
    - **Descrição:** Um array com os números das linhas inválidas (considerando o cabeçalho como linha 1).
- **Descrição:**
    - Essa rota valida um lote de clientes que serão importados em massa, verificando campos como nome, e-mail, CPF/documento e contrato.
    - São retornados os números das linhas do payload que contêm erros de validação, como:
        - Campos obrigatórios ausentes ou vazios.
        - E-mails/documentos duplicados no lote ou já registrados.
        - Contratos inexistentes.
        

### **🔍 Buscar Cliente por ID**

- **Rota:** `GET /customers/:id`
- **Autenticação e Autorização:**
    - Protegido pelo guard `AuthGuard`.
    - Requer a permissão: `READ` sobre a entidade `User`, verificado por `@CheckPolicies`.
- **Parâmetros de Rota:**
    - `id` (string, obrigatório): ID do usuário que será buscado.
- **Resposta de Sucesso:**
    - **Status:** `200 OK`
    - **Formato:**
    
    ```json
    json
    CopiarEditar
    {
        "id": "string",
        "name": "string",
        "email": "string",
        "isActive": true,
        "loginAttempts": 0,
        "imageUrl": "string | null",
        "position": "string | null",
        "customerInfo": { ... },
        "customerFilliation": { ... },
        "customerInstitution": { ... }
    }
    
    ```
    
    > Obs.: Campos como password são excluídos da resposta. Campos relacionados como customerInfo, customerFilliation e customerInstitution são retornados já populados se existirem.
    > 
- **Descrição:**
    - Essa rota busca e retorna os dados completos de um usuário com base no seu ID, incluindo relações como informações pessoais, filiação e instituição. É útil para visualizar detalhes completos de um usuário em tela administrativa ou no painel de gestão.

### **🚀 Criar Cliente**

- **Rota:** `POST /customers`
- **Autenticação e Autorização:**
    - Protegido pelo guard `AuthGuard`.
    - Requer a política: `@CheckPolicies((ability: AppAbility) => ability.can(Action.CREATE, User))`.
- **Request Body:**
    - **Formato esperado:**
        
        ```json
        {
          "name": "string",
          "email": "string",
          "info": {
            "contractId": "string",
            "gender": "MALE",
            "birthDate": "2023-01-01T00:00:00.000Z",
            "isPcd": false,
            "sendNotice": true,
            "documentNumber": "string",
            "maritalStatus": "SINGLE",
            "rg": "string",
            "issuingBody": "string",
            "birthCountry": "string",
            "birthCity": "string",
            "observation": "string",
            "inhibitContent": false,
            "ramal": "string",
            "phone": "string",
            "phoneCompany": "string",
            "residentialPhone": "string",
            "comercialPhone": "string",
            "extension": "string",
            "cep": "string",
            "street": "string",
            "addressNumber": "string",
            "complement": "string",
            "neighborhood": "string",
            "city": "string",
            "state": "string",
            "secondaryEmail": "string"
          },
          "institution": {
            "institution": "string",
            "campus": "string",
            "course": "string",
            "academicDegree": "string",
            "shift": "MORNING",
            "class": "string"
          },
          "filliation": {
            "isDead": false,
            "motherName": "string",
            "motherCpf": "string",
            "motherEmail": "string",
            "issuingBody": "string",
            "residentialPhone": "string"
          }
        }
        
        ```
        
    - **Campos:**
        - `name` (string, obrigatório): Nome do cliente.
        - `email` (string, obrigatório): E-mail do cliente. Deve ser único.
        - `info` (objeto, obrigatório): Informações complementares do cliente.
            - `contractId`, `documentNumber` (string, obrigatórios): Identificadores únicos.
            - Demais campos opcionais, como `birthDate`, `phone`, `gender`, etc.
        - `institution` (objeto, opcional): Dados institucionais do cliente, como curso e turno.
        - `filliation` (objeto, opcional): Informações sobre a filiação do cliente, como nome da mãe e CPF.
- **Resposta:**
    - **Código:** `204 No Content`
    - Indica que o cliente foi criado com sucesso. Um e-mail com a senha gerada automaticamente será enviado ao usuário.
- **Descrição:**
    - Essa rota cria um novo cliente no sistema, gerando uma senha aleatória e enviando-a por e-mail. Também permite o preenchimento opcional de dados institucionais e de filiação. Caso o e-mail já esteja em uso, será retornado erro `400 - EMAIL_ALREADY_IN_USE`.

### **🚀 Criação em Massa de Clientes**

- **Rota:** `POST /customers/bulk`
- **Autenticação e Autorização:**
    - Protegido pelo guard `AuthGuard`.
    - Requer a política: `CREATE` no recurso `User`.
- **Request Body:**
    - **Formato esperado:**
    
    ```json
    {
      "customers": [
        {
          "name": "string",
          "email": "string",
          "info": {
            "contractId": "string", //obrigatório
            "gender": "MALE",
            "birthDate": "2024-01-01",
            "isPcd": true,
            "sendNotice": false,
            "documentNumber": "string", //obrigatório
            "maritalStatus": "SINGLE",
            "rg": "string",
            "issuingBody": "string",
            "birthCountry": "string",
            "birthCity": "string",
            "observation": "string",
            "inhibitContent": false,
            "ramal": "string",
            "phone": "string",
            "phoneCompany": "string",
            "residentialPhone": "string",
            "comercialPhone": "string",
            "extension": "string",
            "cep": "string",
            "street": "string",
            "addressNumber": "string",
            "complement": "string",
            "neighborhood": "string",
            "city": "string",
            "state": "string",
            "secondaryEmail": "string"
          },
          "institution": {
            "institution": "string",
            "campus": "string",
            "course": "string",
            "academicDegree": "string",
            "shift": "MORNING"
          },
          "filliation": {
            "fatherName": "string",
            "motherName": "string"
          }
        }
      ]
    }
    
    ```
    
    - **Campos:**
        - `customers` (array, obrigatório): Lista de clientes a serem criados.
            - `name` (string, obrigatório): Nome do cliente.
            - `email` (string, obrigatório): Email do cliente.
            - `info` (objeto, obrigatório): Informações pessoais e contratuais do cliente.
            - `institution` (objeto, opcional): Dados da instituição vinculada ao cliente.
            - `filliation` (objeto, opcional): Dados de filiação (pai/mãe).
- **Descrição:**
    - Essa rota permite a **criação em massa de clientes**, recebendo um array de objetos contendo dados completos de cada cliente.
    - Cada cliente criado recebe uma senha aleatória e um e-mail de boas-vindas automático.
    - Caso alguma linha do array contenha dados inválidos, a requisição é rejeitada com erro `400 Bad Request`.
- **Resposta:**
    - **Status:** `204 No Content`
    - Nenhum corpo de resposta é retornado em caso de sucesso.
- **Possíveis Erros:**
    - `400 Bad Request`: Algum item no array está inválido (ex: e-mail já está em uso ou estrutura incorreta).
    - `500 Internal Server Error`: Erro inesperado ao salvar os dados ou enviar e-mail.

### **🔐 Gerar Nova Senha para Cliente**

- **Rota:** `PATCH /customers/:userId/new-password`
- **Autenticação e Autorização:**
    - Protegido pelo guard `AuthGuard`.
    - Verificação de política: requer permissão para `UPDATE` no recurso `User`.
- **Parâmetros de Rota:**
    - `userId` (string, obrigatório): ID do usuário que terá a senha redefinida.
- **Request Body:**
    - *Não possui body.*
    - A operação é realizada apenas com base no `userId` da URL.
- **Resposta:**
    - `204 No Content`: A senha foi gerada e enviada por e-mail com sucesso.
- **Descrição:**
    - Essa rota gera uma nova senha aleatória para o cliente especificado pelo `userId`.
    - A nova senha é enviada para o e-mail do usuário, utilizando um template chamado `customer-credentials-updated-template`.
    - O e-mail contém:
        - Nome do usuário
        - Nova senha
        - Número do documento
        - Link para acesso ao sistema.
- **Observações:**
    - Se o `userId` não for encontrado, será lançada uma exceção `404 Not Found`.
    - Em caso de falha no envio do e-mail, um erro será logado no servidor, mas a rota ainda poderá retornar `204`.

### **🗑️ Deletar Cliente**

- **Rota:** `DELETE /customers/:userId`
- **Autenticação e Autorização:**
    - Protegido pelo guard `AuthGuard`.
    - Requer permissão: `DELETE` sobre o recurso `User`, verificado por meio da policy:
- **Parâmetros de Rota:**
    - `userId` (string, obrigatório): ID do cliente a ser deletado.
- **Request Body:**
    - **Não requer body.**
- **Respostas:**
    - `204 No Content`: Cliente deletado com sucesso.
    - `403 Forbidden`: O usuário autenticado não tem permissão para deletar.
    - `404 Not Found`: Cliente não encontrado (caso tratado no service).
    - `500 Internal Server Error`: Erro interno do servidor.
- **Descrição:**
    - Essa rota remove permanentemente um cliente (usuário) da base de dados, com base no `userId` informado na URL. A operação requer permissão explícita para deletar usuários.