# Blacklist

Responsável: Caio Souza

### 🚀 **Obter Lista de Bloqueio**

- **Rota:** `GET /blacklist`
- **Query Parameters:**
    - `realityId` (number, opcional): ID da realidade. Valor padrão: `1`.
- **Request Body:**
    - **Nenhum corpo de requisição necessário.**
- **Response (200 OK):**
    
    ```json
    {
      "phones": [
        "+5511999999999",
        "+5511888888888"
      ],
      "emails": [
        "blocked1@example.com",
        "blocked2@example.com"
      ]
    }
    
    ```
    

---

###