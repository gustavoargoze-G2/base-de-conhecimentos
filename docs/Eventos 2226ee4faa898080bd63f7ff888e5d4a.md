# Eventos

Responsável: Caio Souza

### **👤 Contar Eventos de Conferência**

- **Rota:** `GET /cards/count`
- **Autenticação e Autorização:**
    - Protegido pelo guard de autenticação (`AuthGuard`).
    - Requer que o usuário esteja autenticado.
- **Parâmetros de Query:**
    - **Nenhum parâmetro de query é necessário.**
- **Respostas:**
    - `200 OK`: Retorna um objeto com a contagem de eventos de conferência.
        - **Formato esperado:**
            
            ```sql
            {
            "opened": 10,
            "registered": 5,
            "done": 3,
            "invitations": 7
            }
            ```
            
        - **Campos:**
            - opened (number): Número de eventos de conferência abertos que o usuário ainda não se registrou.
            - registered (number): Número de eventos de conferência em que o usuário está registrado.
            - done (number): Número de eventos de conferência concluídos em que o usuário participou.
            - invitations (number): Número de convites para eventos de conferência recebidos pelo usuário.
    - `401 Unauthorized`: O usuário não está autenticado.
    - 500 Internal Server Error: Erro interno no servidor.
- **Descrição:**
    - Essa rota retorna a contagem de eventos de conferência relacionados ao usuário autenticado. Os eventos são categorizados em quatro tipos:
        - **Abertos:** Eventos disponíveis para registro.
        - **Registrados:** Eventos em que o usuário já está registrado.
        - **Concluídos:** Eventos que já foram finalizados.
        - **Convites:** Eventos para os quais o usuário foi convidado.
    - Apenas usuários autenticados podem acessar essa rota.

---

### **👤 Listar Eventos de Conferência**

- **Rota:** `GET /conference/list`
- **Autenticação e Autorização:**
    - Protegido pelo guard de autenticação (`AuthGuard`).
    - Requer que o usuário esteja autenticado.
- **Parâmetros de Query:**
    - **Formato esperado:**
        
        ```sql
        {
        "page": 1,
        "perPage": 10,
        "search": "string",
        "status": "OPEN | REGISTERED | CONCLUDED",
        "date": "YYYY-MM-DD",
        "sectorId": "string"
        }
        ```
        
    - **Campos:**
        - page (number, opcional): Número da página para paginação. Valor padrão: `1`.
        - `perPage` (number, opcional): Número de itens por página. Valor padrão: `10`.
        - search (string, opcional): Termo de busca para filtrar eventos pelo nome.
        - status (string, opcional): Status dos eventos de conferência a serem listados. Valores possíveis:
            - OPEN: Eventos disponíveis para registro.
            - `REGISTERED`: Eventos em que o usuário está registrado.
            - CONCLUDED: Eventos que já foram finalizados.
        - date (string, opcional): Data para filtrar eventos. Para eventos abertos, filtra pela data de término das inscrições. Para outros status, filtra pela data de início do evento.
        - sectorId (string, opcional): ID do setor para filtrar eventos associados a um setor específico.
- **Respostas:**
    - `200 OK`: Retorna uma lista paginada de eventos de conferência.
        - **Campos:**
            - data (array): Lista de eventos de conferência.
                - id (number): ID do evento.
                - name (string): Nome do evento.
                - enrollmentStartDate (string): Data de início das inscrições.
                - enrollmentEndDate (string): Data de término das inscrições.
                - eventStartDate (string): Data de início do evento.
                - eventEndDate (string): Data de término do evento.
                - type (string): Tipo do evento (sempre CONFERENCE).
                - `registrationDate` (string, opcional): Data em que o usuário se registrou no evento (se aplicável).
                - `sectorName` (string, opcional): Nome do setor associado ao evento.
                - isRegistrationFee (boolean): Indica se há taxa de inscrição.
                - feeAmount (number, opcional): Valor da taxa de inscrição (se aplicável).
            - count (number): Número total de eventos encontrados.
            - limit (number): Número de itens por página.
            - page (number): Página atual.
    - `401 Unauthorized`: O usuário não está autenticado.
    - `400 Bad Request`: Parâmetros de consulta inválidos.
    - 500 Internal Server Error: Erro interno no servidor.
- **Descrição:**
    - Essa rota retorna uma lista paginada de eventos de conferência relacionados ao usuário autenticado. É possível filtrar os eventos pelo status (OPEN, `REGISTERED`, CONCLUDED), buscar por nome utilizando o parâmetro search, filtrar por data e setor.
    - Apenas usuários autenticados podem acessar essa rota.