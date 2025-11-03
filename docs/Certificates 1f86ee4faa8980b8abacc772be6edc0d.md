# Certificates

Responsável: Caio Souza

### **🚀 Emitir Certificado em Evento**

- **Rota:** `POST /certificates/event/issue`
- **Autenticação e Autorização:**
    - Protegido pelo guard `AuthGuard`.
    - Requer a permissão: `CERTIFICATES_ISSUE`.
- **Request Body:**
    - **Formato esperado:**
    
    ```jsx
    {
    	"userId": "string",
    	"eventId": 123,
    	"observation": "string",
    	"itsASecondCopy": true,
    	"value": 50
    }
    ```
    
    - **Campos:**
        - userId (string, obrigatório): ID do usuário para quem o certificado será emitido.
        - eventId (number, obrigatório): ID do evento relacionado ao certificado.
        - observation (string, opcional): Observações adicionais sobre o certificado.
        - itsASecondCopy (boolean, opcional): Indica se o certificado é uma segunda via.
        - value (number, obrigatório): Valor do certificado.
- **Descrição:**
    - Essa rota essa rota gera um certificado com base no usuário e no evento e o devolve para download

---

### **📄 Verificar Gratuidade de Certificado Digital**

- **Rota:** `GET /certificates/event/is-digital-certificate-free`
- **Autenticação e Autorização:**
    - Protegido pelo guard `AuthGuard`.
- **Request Body:**
    - **Não se aplica.** Nenhum dado é necessário no corpo da requisição.
- **Resposta:**
    - **Formato esperado:**
        
        ```json
        {
          "isDigitalCertificateFree": true
        }
        ```
        
    - **Campos:**
        - `isDigitalCertificateFree` (boolean): Indica se o certificado digital está sendo emitido gratuitamente (`true`) ou não (`false`).
- **Descrição:**
    - Essa rota verifica se o certificado digital está sendo emitido de forma gratuita, retornando um booleano com essa informação.

### **📄 Consultar Detalhes de Certificado em Evento**

- **Rota:** `GET /certificates/event/:eventId`
- **Autenticação e Autorização:**
    - Protegido pelo guard `AuthGuard()`.
    - Requer que o usuário esteja autenticado.
- **Parâmetros de Rota:**
    - `eventId` (number, obrigatório): ID do evento para o qual se deseja consultar os detalhes do certificado.
- **Headers:**
    - `Authorization: Bearer <token>` (obrigatório): Token JWT do usuário autenticado.
- **Descrição:**
    - Retorna as informações relacionadas ao status do certificado para o evento especificado e as opções disponíveis para solicitação.