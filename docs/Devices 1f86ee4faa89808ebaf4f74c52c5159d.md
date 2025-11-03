# Devices

Responsável: Caio Souza

### **🚀 Criar Dispositivo**

- **Rota:** `PUT /devices`
- **Autenticação e Autorização:**
    - Protegido pelo guard `AuthGuard`.
- **Request Body:**
    - **Formato esperado:**
    
    ```jsx
    {
    	"fcmToken": "string"
    }
    ```
    
    - **Campos:**
        - fcmToken (string, obrigatório): Token do dispositivo para notificações push.
- **Response (200 OK):**
    - **Nenhum conteúdo retornado.**
- **Descrição:**
    - Essa rota cria um novo dispositivo associado ao usuário autenticado. Caso o dispositivo com o mesmo fcmToken já exista para o usuário, nenhuma ação será realizada.

---