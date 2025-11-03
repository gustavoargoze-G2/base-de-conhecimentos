# In Person Challenges

Responsável: Leonardo Coelho Ruas

### 🚀 Agendar data da entrevista

- **Rota:** `POST /in-person-challenges/schedule-interview`
- **Request Body:**
    
    ```json
    {
    	"scheduledFor": "2025-05-05",
    	"userId": 1,
    	"challengeId": 1
    }
    ```
    
- **Response (201 Created): void**

---

### **📚 Obter Desafio Presencial**

- **Rota:** `GET /in-person-challenges/:inPersonChallengeId`
- **Params**
    
    ```json
    {
    	"inPersonChallengeId": 12,
    }
    ```
    

### **Explicação:**

1. Com base no id do desafio e no id do usuário logado é retornado o objeto do desafio presencial.

---

### **📚Obter Data de Entrevista**

- **Rota:** `GET /in-person-challenges/:inPersonChallengeId/interview-date`
- **Params**
    
    ```json
    {
    	"inPersonChallengeId": 12,
    }
    ```
    

---

### **Explicação:**

1. Com base no ID do desafio presencial (inPersonChallengeId) e no ID do usuário logado, é retornado o objeto contendo a data, horário e local da entrevista associada ao desafio presencial.