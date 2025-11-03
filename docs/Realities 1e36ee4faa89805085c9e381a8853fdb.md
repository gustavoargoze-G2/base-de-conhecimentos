# Realities

Responsável: Leonardo Coelho Ruas

### 🚀 Listar todos os realities

- **Rota:** `GET /realities/`
- **Request Body:**
    
    ```json
    {}
    ```
    
- **Response (200 OK):**
    
    ```json
    [
      {
        "id": 1,
        "createdAt": "2024-05-02T16:39:22.185Z",
        "updatedAt": "2025-04-04T17:07:33.877Z",
        "title": "Mestre do Drywall",
        "wordpressUrl": "https://cursos.mestredodrywallplaco.com.br/wp-json/drywall-master/v1",
        "finalSubscriptionDate": "2025-08-05T05:35:59.000Z",
        "url": "https://sgb-reality-stag-frontend.web.app/"
      },
      {
        "id": 2,
        "createdAt": "2024-05-28T19:04:20.705Z",
        "updatedAt": "2025-04-04T17:07:34.302Z",
        "title": "Pedreiro Top",
        "wordpressUrl": "https://cursos.pedreirotopbrasil.com.br/wp-json/bricklayer-top/v1",
        "finalSubscriptionDate": "2025-05-11T07:00:00.000Z",
        "url": "https://sgb-reality-stag-frontend-pedreiro.web.app/"
      }
    ]
    ```
    

### 🚀 Pegar informações do reality pelo id

- **Rota:** `GET /realities/:realityId/`
- **Request Body:**
    
    ```json
    {}
    ```
    
- **Response (200 OK):**
    
    ```json
    {
      "id": 2,
      "createdAt": "2024-05-28T19:04:20.705Z",
      "updatedAt": "2025-04-04T17:07:34.302Z",
      "title": "Pedreiro Top",
      "wordpressUrl": "https://cursos.pedreirotopbrasil.com.br/wp-json/bricklayer-top/v1",
      "finalSubscriptionDate": "2025-05-11T07:00:00.000Z",
      "url": "https://sgb-reality-stag-frontend-pedreiro.web.app/"
    }
    ```