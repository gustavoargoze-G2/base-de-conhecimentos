# Quiz Challenges

Responsável: Leonardo Coelho Ruas

### 🚀 Pegar detalhes do quiz conforme o usuário atual

- **Rota:** `GET /quiz-challenges/:quizChallengeId/`
- **Request Body:**
    
    ```json
    {}
    ```
    
- **Response (200 OK):**
    
    ```json
    {
      "title": "Quiz de Conhecimentos Gerais",
      "description": "Teste seus conhecimentos sobre diversos temas",
      "status": "COMPLETED",
      "points": {
        "earnedPoints": 80,
        "maximumPoints": 100
      },
      "order": 1,
      "questions": [
        {
          "id": 1,
          "question": "Qual é a capital do Brasil?",
          "title": "Geografia",
          "correct": true,
          "userAnswer": 2,
          "alternatives": [
            {
              "id": 1,
              "answer": "Rio de Janeiro",
              "isCorrectAlternative": false
            },
            {
              "id": 2,
              "answer": "Brasília",
              "isCorrectAlternative": true
            },
            {
              "id": 3,
              "answer": "São Paulo",
              "isCorrectAlternative": false
            }
          ],
          "questionImage": "https://example.com/brasil-map.jpg"
        },
        {
          "id": 2,
          "question": "Quem pintou a Mona Lisa?",
          "title": "Arte",
          "correct": false,
          "userAnswer": 4,
          "alternatives": [
            {
              "id": 4,
              "answer": "Vincent van Gogh",
              "isCorrectAlternative": false
            },
            {
              "id": 5,
              "answer": "Pablo Picasso",
              "isCorrectAlternative": false
            },
            {
              "id": 6,
              "answer": "Leonardo da Vinci",
              "isCorrectAlternative": true
            }
          ]
        }
      ],
      "submission": {
        "id": 12345,
        "totalCorrect": 1,
        "createdAt": "2023-05-15T10:30:00Z"
      }
    }
    ```
    

### 🚀 Submeter respostas para um quiz

- **Rota:** `POST /quiz-challenges/:quizChallengeId/submissions/`
- **Request Body:**
    
    ```json
    {}
    ```
    
- **Response (200 OK):**
    
    ```json
    {
      "answers": [
        {
          "questionId": 1,
          "questionAlternativeId": 3
        },
        {
          "questionId": 2,
          "questionAlternativeId": 5
        },
        {
          "questionId": 3,
          "questionAlternativeId": 1
        }
      ]
    }
    ```