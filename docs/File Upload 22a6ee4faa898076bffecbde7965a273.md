# File Upload

Responsável: Caio Souza

### **📁 Upload de Imagem de Capa do Evento**

- **Rota:** `POST /file-upload/event-cover`
- **Autenticação e Autorização:**
    - Protegido pelo guard de políticas (`CheckPolicies`).
    - Requer permissão para realizar upload de arquivos.
- **Request Body:**
    - **Formato esperado:**
        
        ```sql
        {
        "file": "binary"
        }
        ```
        
    - **Campos:**
        - file (binary, obrigatório): Arquivo de imagem a ser enviado.
- **Respostas:**
    - `201 Created`: Upload realizado com sucesso.
        
        ```sql
        {
        "url": "https://bucket-name.s3.region.amazonaws.com/events/cover/unique-file-name.jpg",
        "signedUrl": "https://bucket-name.s3.region.amazonaws.com/events/cover/unique-file-name.jpg?AWSAccessKeyId=...&Expires=...&Signature=..."
        }
        ```
        
    - `400 Bad Request`: Arquivo não enviado.
    - `500 Internal Server Error`: Erro ao realizar o upload ou ao gerar a URL assinada.
- **Descrição:**
    - Essa rota realiza o upload de uma imagem de capa para eventos. O arquivo é enviado para o bucket S3 da AWS, e uma URL assinada é gerada para acesso temporário ao arquivo. Caso o arquivo não seja enviado ou ocorra algum erro durante o processo, será retornado um erro apropriado. Apenas usuários autorizados podem acessar essa rota.

### **📸 Upload de Imagem de Rosto do Usuário**

- **Rota:** `POST /file-upload/face-image`
- **Autenticação e Autorização:**
    - Protegido pelo guard `AuthGuard`.
    - Requer que o usuário esteja autenticado.
- **Content-Type:** `multipart/form-data`
- **Request Body:**
    - **Formato esperado:**
        
        ```sql
        {
        "file": "binary"
        }
        ```
        
    - **Campos:**
        - file (binary, obrigatório): Arquivo de imagem a ser enviado.
- **Descrição:**
    - Essa rota permite o envio de uma imagem de rosto para o usuário autenticado.
    - A imagem é armazenada na pasta `users/face` no bucket S3 com o nome do arquivo sendo o id do usuário.
    - Retorna a URL pública do arquivo e uma URL assinada (temporária) para acesso seguro.
- **Resposta de Sucesso (201 Created):**
    
    ```json
    {
      "url": "https://<nome-do-bucket>.s3.<região>.amazonaws.com/users/face/<id-do-usuario>.jpg",
      "signedUrl": "https://<url-assinada-temporária>"
    }
    
    ```
    
- **Códigos de Erro Comuns:**
    - `400 Bad Request` – Quando o arquivo não é enviado:
        
        ```json
        json
        CopiarEditar
        {
          "statusCode": 400,
          "message": "File not sent",
          "error": "Bad Request"
        }
        
        ```
        
    - `500 Internal Server Error` – Quando ocorre uma falha ao fazer o upload:
        
        ```json
        {
          "statusCode": 500,
          "message": "File upload failed",
          "error": "Internal Server Error"
        }
        
        ```