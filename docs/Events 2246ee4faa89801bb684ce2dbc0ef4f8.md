# Events

Responsável: Caio Souza

### **📅 Criar Novo Evento**

- **Rota:** `POST /events`
- **Autenticação e Autorização:**
    - Protegido pelo guard de políticas (`CheckPolicies`).
    - Requer a permissão: `CREATE` para o recurso Event.
- **Request Body:**
    - **Formato esperado:**
        
        ```sql
        {
        "name": "string",
        "local": "string",
        "date": "2025-07-02T00:00:00.000Z",
        "coverImageUrl": "string",
        "contracts": [
        {
        "id": "string",
        "name": "string",
        "code": "string"
        }
        ]
        }
        ```
        
    - **Campos:**
        - name (string, obrigatório): Nome do evento. Deve ter no mínimo 8 caracteres.
        - local (string, obrigatório): Local onde o evento será realizado. Deve ter no mínimo 8 caracteres.
        - `date` (Date, obrigatório): Data do evento.
        - `coverImageUrl` (string, obrigatório): URL da imagem de capa do evento.
        - contracts (array de objetos, opcional): Lista de contratos associados ao evento.
            - id (string, obrigatório): Identificador único do contrato.
            - name (string, obrigatório): Nome do contrato.
            - `code` (string, obrigatório): Código do contrato.
- **Respostas:**
    - `204 No Content`: Evento criado com sucesso.
    - `400 Bad Request`: Dados inválidos ou erro ao associar contratos ao evento.
- **Descrição:**
    - Essa rota cria um novo evento no sistema. Após a criação, os contratos fornecidos no corpo da requisição são associados ao evento. Caso algum contrato não seja encontrado ou ocorra um erro durante a associação, será retornado um erro apropriado. Apenas usuários com permissão para criar eventos podem acessar essa rota.

---

### **📅 Atualizar Evento**

- **Rota:** `PATCH /events/:id`
- **Autenticação e Autorização:**
    - Protegido pelo guard de políticas (`CheckPolicies`).
    - Requer a permissão: `UPDATE` para o recurso Event.
- **Parâmetros de Rota:**
    - id (string, obrigatório): Identificador único do evento a ser atualizado.
- **Request Body:**
    - **Formato esperado:**
        
        ```sql
        {
        "name": "string",
        "local": "string",
        "date": "2025-07-02T00:00:00.000Z",
        "coverImageUrl": "string",
        "contracts": [
        {
        "id": "string",
        "name": "string",
        "code": "string"
        }
        ]
        }
        ```
        
    - **Campos:**
        - name (string, opcional): Nome do evento. Deve ter no mínimo 8 caracteres.
        - local (string, opcional): Local onde o evento será realizado. Deve ter no mínimo 8 caracteres.
        - `date` (Date, opcional): Data do evento.
        - `coverImageUrl` (string, opcional): URL da imagem de capa do evento.
        - contracts (array de objetos, opcional): Lista de contratos associados ao evento.
            - id (string, obrigatório): Identificador único do contrato.
            - name (string, obrigatório): Nome do contrato.
            - `code` (string, obrigatório): Código do contrato.
- **Respostas:**
    - `200 OK`: Retorna os dados atualizados do evento.
    - `400 Bad Request`: Dados inválidos ou erro ao associar contratos ao evento.
    - `404 Not Found`: Evento não encontrado.
- **Descrição:**
    - Essa rota atualiza os dados de um evento existente no sistema. Após a atualização, os contratos fornecidos no corpo da requisição são associados ao evento. Caso algum contrato não seja encontrado ou ocorra um erro durante a associação, será retornado um erro apropriado. Apenas usuários com permissão para atualizar eventos podem acessar essa rota.

---

### **📅 Listar Eventos**

- **Rota:** `GET /events`
- **Autenticação e Autorização:**
    - Protegido pelo guard de políticas (`CheckPolicies`).
    - Requer a permissão: `LIST` para o recurso Event.
- **Parâmetros de Query:**
    - **Formato esperado:**
        
        ```sql
        {
        "page": 1,
        "perPage": 10,
        "search": "string"
        }
        ```
        
    - **Campos:**
        - page (number, opcional): Número da página para paginação. Valor padrão: `1`.
        - perPage (number, opcional): Número de itens por página. Valores permitidos: `10`, `20`, `50`, `100`. Valor padrão: `10`.
        - search (string, opcional): Termo de busca para filtrar eventos pelo nome ou local.
- **Respostas:**
    - `200 OK`: Retorna uma lista paginada de eventos.
        
        ```sql
        {
        "data": [
        {
        "id": "string",
        "name": "string",
        "local": "string",
        "date": "2025-07-02T00:00:00.000Z",
        "coverImageUrl": "string",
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
    - Essa rota retorna uma lista paginada de eventos no sistema. É possível filtrar os resultados utilizando o parâmetro search, que busca por nome ou local do evento. Apenas usuários com permissão para listar eventos podem acessar essa rota.

---

### **📅 Obter Detalhes de um Evento**

- **Rota:** `GET /events/:id`
- **Autenticação e Autorização:**
    - Protegido pelo guard de políticas (`CheckPolicies`).
    - Requer a permissão: `READ` para o recurso Event.
- **Parâmetros de Rota:**
    - id (string, obrigatório): Identificador único do evento a ser buscado.
- **Respostas:**
    - `200 OK`: Retorna os detalhes do evento.
        
        ```sql
        {
        "id": "string",
        "name": "string",
        "local": "string",
        "date": "2025-07-02T00:00:00.000Z",
        "coverImageUrl": "string",
        "contractsEvents": [
        {
        "contract": {
        "id": "string",
        "name": "string",
        "code": "string"
        }
        }
        ],
        "createdAt": "string",
        "updatedAt": "string"
        }
        ```
        
    - `404 Not Found`: Evento não encontrado.
- **Descrição:**
    - Essa rota retorna os detalhes de um evento específico no sistema, incluindo os contratos associados ao evento. Caso o evento não seja encontrado, será retornado um erro `404 Not Found`. Apenas usuários com permissão para visualizar eventos podem acessar essa rota.

### **📅 Listar Meus Eventos**

- **Rota:** `GET /events/me`
- **Autenticação e Autorização:**
    - Protegido pelo guard `AuthGuard`.
    - Requer permissão: `EVENTS_LIST`.
    - A autorização é baseada em políticas, utilizando o decorator `@CheckPolicies`.
- **Resposta:**
    - **Código 200 – OK**
    - **Formato esperado:**
    
    ```json
    [
      {
        "id": "string",
        "name": "string",
        "local": "string",
        "date": "2024-12-31T23:59:59.000Z",
        "coverImageUrl": "https://example.com/image.png",
        "createdAt": "2024-01-01T00:00:00.000Z",
        "updatedAt": "2024-01-02T00:00:00.000Z"
      }
    ]
    
    ```
    
- **Descrição:**
    - Essa rota retorna a lista de eventos vinculados ao contrato do cliente autenticado.
    - A vinculação é feita com base no `contractId` do `customerInfo` do usuário.
    - A resposta contém os dados básicos do evento, incluindo nome, local, data e imagem de capa.