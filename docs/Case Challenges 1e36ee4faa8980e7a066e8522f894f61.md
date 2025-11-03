# Case Challenges

Responsável: Caio Souza

### 🚀 **Obter Submissão de Desafio de Caso**

- **Rota:** `GET /case-challenges/submissions/:submissionId`
- **Parâmetros da URL:**
    - `submissionId` (number): ID da submissão do desafio de caso.
- **Autorização:**
    - Apenas usuários com o papel `ADMIN` podem acessar esta rota.
    - Protegido pelo `RolesGuard`.
- **Request Body:**
    - **Nenhum corpo de requisição necessário.**
- **Response (200 OK):**
    
    ```json
    {
      "title": "Desafio de Caso Exemplo",
      "description": "Descrição detalhada do desafio de caso.",
      "status": "COMPLETED",
      "points": {
        "earnedPoints": 80,
        "maximumPoints": 100
      },
      "order": 1,
      "quizzes": [
        {
          "id": 123,
          "title": "Quiz Exemplo",
          "description": "Descrição do quiz.",
          "status": "COMPLETED",
          "points": {
            "earnedPoints": 50,
            "maximumPoints": 50
          },
          "order": 1,
          "questions": [
            {
              "id": 1,
              "title": "Pergunta 1",
              "description": "Descrição da pergunta 1",
              "alternatives": [
                {
                  "id": 1,
                  "text": "Alternativa A",
                  "isCorrect": false
                },
                {
                  "id": 2,
                  "text": "Alternativa B",
                  "isCorrect": true
                }
              ]
            }
          ],
          "submission": {
            "quizChallengeSubmissionId": 456,
            "question": {
              "id": 1,
              "title": "Pergunta 1"
            },
            "answer": {
              "id": 2,
              "text": "Alternativa B"
            },
            "correct": true
          }
        }
      ]
    }
    ```
    

---

### 🚀 **Obter Detalhes de Desafio de Caso**

- **Rota:** `GET /case-challenges/:caseChallengeId`
- **Parâmetros da URL:**
    - `caseChallengeId` (number): ID do desafio de caso.
- **Autenticação:**
    - O usuário deve estar autenticado.
    - O ID do usuário é obtido automaticamente através do decorador `@CurrentUserId`.
- **Request Body:**
    - **Nenhum corpo de requisição necessário.**
- **Response (200 OK):**
    
    ```json
    {
      "title": "Desafio de Caso Exemplo",
      "description": "Descrição detalhada do desafio de caso.",
      "status": "COMPLETED",
      "points": {
        "earnedPoints": 80,
        "maximumPoints": 100
      },
      "order": 1,
      "quizzes": [
        {
          "id": 123,
          "title": "Quiz Exemplo",
          "description": "Descrição do quiz.",
          "status": "COMPLETED",
          "points": {
            "earnedPoints": 50,
            "maximumPoints": 50
          },
          "order": 1,
          "questions": [
            {
              "id": 1,
              "title": "Pergunta 1",
              "description": "Descrição da pergunta 1",
              "alternatives": [
                {
                  "id": 1,
                  "text": "Alternativa A",
                  "isCorrect": false
                },
                {
                  "id": 2,
                  "text": "Alternativa B",
                  "isCorrect": true
                }
              ]
            }
          ],
          "submission": {
            "quizChallengeSubmissionId": 456,
            "question": {
              "id": 1,
              "title": "Pergunta 1"
            },
            "answer": {
              "id": 2,
              "text": "Alternativa B"
            },
            "correct": true
          }
        }
      ]
    }
    
    ```
    

---