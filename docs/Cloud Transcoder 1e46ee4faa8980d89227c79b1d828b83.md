# Cloud Transcoder

Responsável: Caio Souza

### 🚀 **Criar Job de Transcodificação na Nuvem**

- **Rota:** `POST /cloud-transcoder/jobs`
- **Request Body:**
    
    ```json
    {
      "message": {
        "data": {
          "submissionId": 123
        }
      }
    }
    
    ```
    
- **Autenticação e Autorização:**
    - **Nenhuma autenticação ou autorização adicional especificada.**
- **Response (200 OK):**
    - **Nenhum conteúdo retornado.**

---

### 🚀 **Definir URL de Vídeo Comprimido**

- **Rota:** `POST /cloud-transcoder/compressed-url`
- **Request Body:**
    
    ```json
    {
      "message": {
        "data": {
          "submissionId": 123,
          "compressedUrl": "<https://example.com/compressed-video.mp4>"
        }
      }
    }
    
    ```
    
- **Autenticação e Autorização:**
    - **Nenhuma autenticação ou autorização adicional especificada.**
- **Response (200 OK):**
    - **Nenhum conteúdo retornado.**

---

### 🚀 **Reprocessar Jobs de Transcodificação com Falha**

- **Rota:** `POST /cloud-transcoder/retry`
- **Request Body:**
    - **Nenhum corpo de requisição necessário.**
- **Autenticação e Autorização:**
    - **Nenhuma autenticação ou autorização adicional especificada.**
- **Response (200 OK):**
    - **Nenhum conteúdo retornado.**

---

### 🚀 **Executar Job Retroativo para Itens sem URL Comprimida**

- **Rota:** `POST /cloud-transcoder/retroactive`
- **Query Parameters:**
    - **`type`** (opcional): Tipo de mídia a ser processada. Valores possíveis são definidos no enum `MediaType`.
- **Request Body:**
    - **Nenhum corpo de requisição necessário.**
- **Autenticação e Autorização:**
    - **Nenhuma autenticação ou autorização adicional especificada.**
- **Response (200 OK):**
    - **Nenhum conteúdo retornado.**

---