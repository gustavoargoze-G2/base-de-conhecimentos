# Users

Responsável: Caio Souza

### **🚀 Criar Histórico**

- **Rota:** `POST /profile/history`
- **Autenticação e Autorização:**
    - Protegido pelo guard `AuthGuard`.
- **Request Body:**
    - **Formato esperado:**
    
    ```jsx
    {
      "title": "Pastor",
      "description": "Transferido para a Congregação SEDE SAO BERNARDO DO CAMPO",
      "date": "2025-05-09T00:00:00",
      "userId": "030d458e-748c-470c-ad71-26801821fcb0"
    }
    ```
    
    - **Campos:**
        - title (string, obrigatório): Título do histórico. Exemplo: `"Pastor"`.
        - description (string, obrigatório): Descrição do histórico. Exemplo: `"Transferido para a Congregação SEDE SAO BERNARDO DO CAMPO"`.
        - date (string, obrigatório): Data do histórico no formato ISO 8601. Exemplo: `"2025-05-09T00:00:00"`.
        - userId (string, obrigatório): ID do usuário ao qual o histórico será associado. Exemplo: `"030d458e-748c-470c-ad71-26801821fcb0"`.
- **Response (200 OK):**
    - **Nenhum conteúdo retornado.**
- **Descrição:**
    - Essa rota cria um novo histórico de perfil para o usuário especificado. O histórico inclui informações como título, descrição e data. Caso o userId fornecido não corresponda a um usuário existente, será retornado um erro.

---

### **🚀 Atualizar Histórico**

- **Rota:** `PUT /profile/history/:id`
- **Autenticação e Autorização:**
    - Protegido pelo guard `AuthGuard`.
- **Parâmetros da URL:**
    - id (string, obrigatório): ID do histórico que será atualizado.Exemplo: `"123e4567-e89b-12d3-a456-426614174000"`.
- **Request Body:**
    - **Formato esperado:**
    
    ```jsx
    {
      "title": "Pastor",
      "description": "Transferido para a Congregação SEDE SAO BERNARDO DO CAMPO",
      "date": "2025-05-09T00:00:00",
      "userId": "030d458e-748c-470c-ad71-26801821fcb0"
    }
    ```
    
    - **Campos:**
        - title (string, obrigatório): Título do histórico. Exemplo: `"Pastor"`.
        - description (string, obrigatório): Descrição do histórico. Exemplo: `"Transferido para a Congregação SEDE SAO BERNARDO DO CAMPO"`.
        - date (string, obrigatório): Data do histórico no formato ISO 8601. Exemplo: `"2025-05-09T00:00:00"`.
        - userId (string, obrigatório): ID do usuário ao qual o histórico está associado. Exemplo: `"030d458e-748c-470c-ad71-26801821fcb0"`.
- **Response (200 OK):**
    - **Nenhum conteúdo retornado.**
- **Descrição:**
    - Essa rota atualiza um histórico de perfil existente com base no id fornecido. O histórico inclui informações como título, descrição e data. Caso o userId fornecido não corresponda a um usuário existente ou o id não corresponda a um histórico existente, será retornado um erro.

---

### **🚀 Deletar Histórico**

- **Rota:** `DELETE /profile/history/:id`
- **Autenticação e Autorização:**
    - Protegido pelo guard `AuthGuard`.
- **Parâmetros da URL:**
    - id (string, obrigatório): ID do histórico que será deletado.Exemplo: `"123e4567-e89b-12d3-a456-426614174000"`.
- **Request Body:**
    - **Nenhum corpo de requisição necessário.**
- **Response (200 OK):**
    - **Nenhum conteúdo retornado.**
- **Descrição:**
    - Essa rota deleta um histórico de perfil existente com base no id fornecido. Caso o id não corresponda a um histórico existente, será retornado um erro.

---

- **Rota:** `GET /check-request`
- **Autenticação e Autorização:**
    - Protegido pelo guard `AuthGuard`.
- **Response (200 OK):**
    
    ```jsx
    hasPendingRequest: true | false 
    ```
    
- **Descrição:**
    - Essa rota verifica se o usuário logado tem uma requisição de edição do perfil em aberto.

---

### **🚀 Aceitar Alterações de Dados do Usuário**

- **Rota:** `POST /user-data-change/:id/accept`
- **Autenticação e Autorização:**
    - Protegido pelo guard AuthGuard.
    - Requer a permissão: DATA_CHANGE_ACCEPT.
- **Request Body:**
    - **Formato esperado:** *(nenhum corpo é necessário para esta rota)*
- **Parâmetros de Rota:**
    - **id** (string, obrigatório): ID da solicitação de alteração de dados do usuário.
- **Descrição:**
    - Essa rota aceita uma solicitação de alteração de dados do usuário com base no ID fornecido.
    
    ---
    

### **🚀 Criar Solicitação de Alteração de Dados do Usuário**

- **Rota:** `POST /user-data-change`
- **Autenticação e Autorização:**
    - Protegido pelo guard AuthGuard.
- **Request Body:**
    - **Formato esperado:**
        
        ```jsx
        {
          "documents": [
            { "url": "string" }
          ],
          "otherFields": "..."
        }
        ```
        
    - **Campos:**
        - **documents** (array, obrigatório): Lista de documentos enviados para a solicitação.
            - **url** (string, obrigatório): URL do documento enviado.
        - Outros campos podem ser adicionados conforme necessário.
- **Descrição:**
    - Essa rota cria uma nova solicitação de alteração de dados do usuário.

---

### **🚀 Listar Visitantes**

- **Rota:** `GET /users/visitors`
- **Autenticação e Autorização:**
    - Protegido pelo guard `AuthGuard`.
    - Requer a permissão: `VISITOR_READ`.
- **Query Parameters:**
    - **PaginationQueryOptions:**
        - `limit` (number, opcional, padrão = 10): Número de itens por página.
        - `page` (number, opcional, padrão = 1): Número da página.
    - **SearchDto:**
        - `search` (string, opcional): Termo de busca para filtrar visitantes.
    - **Ordentation:**
        - `columnName` (string, opcional): Coluna para ordenação. Opções: `id`, `name`, `email`, `phone`, `congregation`.
        - `order` (string, opcional): Direção da ordenação (`ASC` ou `DESC`).
- **Resposta:**
    - **Formato:**
        
        ```json
        {
            "data": [
                {
                    "id": "string",
                    "name": "string",
                    "email": "string",
                    "phone": "string",
                    "congregation": "string",
                    "churchId": "string",
                    "sector": "string",
                    "sectorId": "string"
                }
            ],
            "count": 0,
            "limit": 0,
            "page": 0
        }
        ```
        
    - **Campos:**
        - `data` (array): Lista de visitantes.
            - `id` (string): ID do visitante.
            - `name` (string): Nome do visitante.
            - `email` (string): E-mail do visitante.
            - `phone` (string): Telefone do visitante.
            - `congregation` (string): Nome da congregação.
            - `churchId` (string): ID da igreja.
            - `sector` (string): Nome do setor.
            - `sectorId` (string): ID do setor.
        - `count` (number): Total de visitantes.
        - `limit` (number): Número de itens por página.
        - `page` (number): Página atual.
- **Descrição:**
    - Esta rota retorna uma lista paginada de visitantes, com opções de busca, ordenação e paginação. Os resultados podem ser filtrados por ID, nome, e-mail, telefone ou congregação.

---

### **🚀 Atualizar Usuário**

- **Rota:** `PUT /users/member/:id/updated`
- **Autenticação e Autorização:**
    - Protegido pelo guard `AuthGuard`.
    - Requer a permissão: `USERS_UPDATE`.
- **Request Body:**
    - **Formato esperado:**

```jsx
{
    "personal": {
        "name": "string",
        "photoUrl": "string",
        "birthDate": "YYYY-MM-DD",
        "cityOfBirth": "string",
        "birthState": "string",
        "countryOfBirth": "string",
        "rg": "string",
        "cpf": "string",
        "civilStatus": "string",
        "instructionLevel": "string",
        "profession": "string",
        "fatherName": "string",
        "motherName": "string",
        "gender": "string",
        "nationality": "string",
        "dateRgOfIssue": "YYYY-MM-DD",
        "issuingRg": "string",
        "nameOfTheSpouse": "string",
        "spouseDateOfBirth": "YYYY-MM-DD",
        "weddingDate": "YYYY-MM-DD",
        "getInss": true
    },
    "contact": {
        "contactPhone": "string",
        "fixedPhone": "string",
        "email": "string",
        "address": "string",
        "city": "string",
        "state": "string",
        "zipCode": "string"
    },
    "documents": [
        {
            "url": "string",
            "typeDocument": "string",
            "side": "string"
        }
    ],
    "signature": "string"
}
```

- **Campos:**
    - **`personal`** (objeto, obrigatório): Dados pessoais do usuário.
        - **`name`** (string, opcional): Nome do usuário.
        - **`photoUrl`** (string, opcional): URL da foto do usuário.
        - **`birthDate`** (string, opcional): Data de nascimento no formato `YYYY-MM-DD`.
        - **`cityOfBirth`** (string, opcional): Cidade de nascimento.
        - **`birthState`** (string, opcional): Estado de nascimento.
        - **`countryOfBirth`** (string, opcional): País de nascimento.
        - **`rg`** (string, opcional): RG do usuário.
        - **`cpf`** (string, opcional): CPF do usuário.
        - **`civilStatus`** (string, opcional): Estado civil.
        - **`instructionLevel`** (string, opcional): Nível de instrução.
        - **`profession`** (string, opcional): Profissão.
        - **`fatherName`** (string, opcional): Nome do pai.
        - **`motherName`** (string, opcional): Nome da mãe.
        - **`gender`** (string, opcional): Gênero.
        - **`nationality`** (string, opcional): Nacionalidade.
        - **`dateRgOfIssue`** (string, opcional): Data de emissão do RG.
        - **`issuingRg`** (string, opcional): Órgão emissor do RG.
        - **`nameOfTheSpouse`** (string, opcional): Nome do cônjuge.
        - **`spouseDateOfBirth`** (string, opcional): Data de nascimento do cônjuge.
        - **`weddingDate`** (string, opcional): Data do casamento.
        - **`getInss`** (boolean, opcional): Indica se o usuário recebe INSS.
    - **`contact`** (objeto, obrigatório): Dados de contato do usuário.
        - **`contactPhone`** (string, obrigatório): Telefone de contato.
        - **`fixedPhone`** (string, opcional): Telefone fixo.
        - **`email`** (string, obrigatório): E-mail do usuário.
        - **`address`** (string, opcional): Endereço do usuário.
        - **`city`** (string, opcional): Cidade do usuário.
        - **`state`** (string, opcional): Estado do usuário.
        - **`zipCode`** (string, opcional): CEP do usuário.
    - **`documents`** (array, opcional): Lista de documentos do usuário.
        - **`url`** (string, obrigatório): URL do documento.
        - **`typeDocument`** (string, obrigatório): Tipo do documento.
        - **`side`** (string, obrigatório): Lado do documento (ex.: frente, verso).
    - **`signature`** (string, opcional): URL da assinatura do usuário.
- **Descrição:**
    - Essa rota atualiza os dados de um usuário existente no sistema, incluindo informações pessoais, de contato, documentos e assinatura.