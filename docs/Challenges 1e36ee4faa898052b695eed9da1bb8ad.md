# Challenges

Responsável: Caio Souza

### 🚀 **Obter Desafios de uma Etapa**

- **Rota:** `GET /realities/:realityId/stages/:stageId/challenges`
- **Parâmetros da URL:**
    - `realityId` (number): ID do reality.
    - `stageId` (number): ID da etapa.
- **Autenticação e Autorização:**
    - O usuário deve estar autenticado.
    - Protegido pelos guards `RealityAccessGuard` e `StageAccessGuard`.
- **Request Body:**
    - **Nenhum corpo de requisição necessário.**
- **Response (200 OK):**
    
    ```json
    [
      {
        "id": 1,
        "createdAt": "2025-04-11T16:54:16.000Z",
        "updatedAt": "2025-04-12T10:00:00.000Z",
        "title": "Desafio de Caso Exemplo",
        "shortTitle": "Caso Exemplo",
        "description": "Descrição detalhada do desafio de caso.",
        "type": "MediaChallenge",
        "startDate": "2025-04-10T08:00:00.000Z",
        "order": 1,
        "points": 100,
        "thumbnailUrl": "<https://example.com/thumbnail.jpg>",
        "isOpenForStart": true,
        "scheduledFor": "2025-04-15T10:00:00.000Z",
        "earnedPoints": 80,
        "status": "APPROVED"
      },
      {
        "id": 2,
        "createdAt": "2025-04-11T16:54:16.000Z",
        "updatedAt": "2025-04-12T10:00:00.000Z",
        "title": "Quiz Exemplo",
        "shortTitle": "Quiz",
        "description": "Descrição detalhada do quiz.",
        "type": "QuizChallenge",
        "startDate": "2025-04-10T08:00:00.000Z",
        "order": 2,
        "points": 50,
        "thumbnailUrl": "<https://example.com/quiz-thumbnail.jpg>",
        "isOpenForStart": false,
        "scheduledFor": null,
        "earnedPoints": 50,
        "status": "FINISHED"
      }
    ]
    
    ```
    

---

### 🚀 **Obter Todos os Desafios de um reality**

- **Rota:** `GET /realities/:realityId/challenges/all`
- **Parâmetros da URL:**
    - `realityId` (number): ID da reality.
- **Autenticação e Autorização:**
    - O usuário deve estar autenticado.
    - Protegido pelos guards `RealityAccessGuard` e `StageAccessGuard`.
- **Request Body:**
    - **Nenhum corpo de requisição necessário.**
- **Response (200 OK):**
    
    ```json
    [
      {
        "id": 1,
        "createdAt": "2025-04-11T16:54:16.000Z",
        "updatedAt": "2025-04-12T10:00:00.000Z",
        "title": "Desafio de Caso Exemplo",
        "shortTitle": "Caso Exemplo",
        "description": "Descrição detalhada do desafio de caso.",
        "type": "MediaChallenge",
        "startDate": "2025-04-10T08:00:00.000Z",
        "order": 1,
        "points": 100,
        "thumbnailUrl": "<https://example.com/thumbnail.jpg>",
        "isOpenForStart": true,
        "scheduledFor": "2025-04-15T10:00:00.000Z",
        "earnedPoints": 80,
        "status": "APPROVED"
      },
      {
        "id": 2,
        "createdAt": "2025-04-11T16:54:16.000Z",
        "updatedAt": "2025-04-12T10:00:00.000Z",
        "title": "Quiz Exemplo",
        "shortTitle": "Quiz",
        "description": "Descrição detalhada do quiz.",
        "type": "QuizChallenge",
        "startDate": "2025-04-10T08:00:00.000Z",
        "order": 2,
        "points": 50,
        "thumbnailUrl": "<https://example.com/quiz-thumbnail.jpg>",
        "isOpenForStart": false,
        "scheduledFor": null,
        "earnedPoints": 50,
        "status": "FINISHED"
      }
    ]
    
    ```
    

---

### 🚀 **Obter Contagem de Desafios Completados pelo Usuário**

- **Rota:** `GET /realities/:realityId/completed-challenges`
- **Parâmetros da URL:**
    - `realityId` (number): ID do reality show.
- **Autenticação e Autorização:**
    - O usuário deve estar autenticado.
    - Protegido pelo guard `RealityAccessGuard`.
- **Request Body:**
    - **Nenhum corpo de requisição necessário.**
- **Response (200 OK):**
    
    ```json
    {
      "completedChallenges": 5,
      "totalChallenges": 10
    }
    
    ```
    

---

### 🚀 **Obter Submissões de um Desafio**

- **Rota:** `GET /realities/:realityId/challenges/:challengeId/submissions`
- **Parâmetros da URL:**
    - `realityId` (number): ID do reality show.
    - `challengeId` (number): ID do desafio.
- **Query Parameters:**
    - Parâmetros de paginação e filtros definidos em `PaginateSubmissionsParams`.
- **Autenticação e Autorização:**
    - Apenas usuários com o papel `ADMIN` podem acessar esta rota.
    - Protegido pelo guard `RolesGuard`.
- **Request Body:**
    - **Nenhum corpo de requisição necessário.**
- **Response (200 OK):**
    
    ```json
    {
      "items": [
        {
          "participant": {
            "id": 1,
            "name": "Participante Exemplo"
          },
          "status": "APPROVED",
          "challengeId": 123,
          "challengeType": "MediaChallenge",
          "scheduledFor": "2025-04-15T10:00:00.000Z",
          "pointsEarned": 80,
          "pointsMaximum": 100,
          "submittedAt": "2025-04-14T08:00:00.000Z",
          "createdAt": "2025-04-10T08:00:00.000Z",
          "updatedAt": "2025-04-15T12:00:00.000Z"
        }
      ],
      "meta": {
        "totalItems": 1,
        "itemCount": 1,
        "itemsPerPage": 10,
        "totalPages": 1,
        "currentPage": 1
      },
      "links": {
        "first": "/realities/1/challenges/123/submissions?page=1",
        "previous": null,
        "next": null,
        "last": "/realities/1/challenges/123/submissions?page=1"
      }
    }
    
    ```
    

---

### 

### 🚀 **Obter Detalhes de uma Submissão de Desafio**

- **Rota:** `GET /realities/:realityId/challenges/submissions/:submissionId`
- **Parâmetros da URL:**
    - `realityId` (number): ID do reality show.
    - `submissionId` (number): ID da submissão do desafio.
- **Autenticação e Autorização:**
    - Apenas usuários com o papel `ADMIN` podem acessar esta rota.
    - Protegido pelo guard `RolesGuard`.
- **Request Body:**
    - **Nenhum corpo de requisição necessário.**
- **Response (200 OK):**
    
    **Caso a submissão seja retornada diretamente:**
    
    ```json
    {
      "id": 1,
      "participantId": 123,
      "challengeId": 456,
      "status": "APPROVED",
      "totalEarnedPoints": 80
    }
    
    ```
    
    **Caso a submissão seja enriquecida com detalhes:**
    
    ```json
    {
      "id": 1,
      "participant": {
        "id": 123,
        "name": "Participante Exemplo",
        "email": "participante@example.com"
      },
      "challenge": {
        "thumbnailUrl": "<https://example.com/thumbnail.jpg>",
        "title": "Desafio Exemplo",
        "shortTitle": "Exemplo",
        "description": "Descrição detalhada do desafio.",
        "type": "MediaChallenge",
        "startDate": "2025-04-10T08:00:00.000Z",
        "order": 1,
        "points": 100,
        "isOpenForStart": true,
        "scheduledFor": "2025-04-15T10:00:00.000Z",
        "status": "APPROVED"
      }
    }
    
    ```
    

---

### 🚀 **Obter Submissão de Desafio Presencial**

- **Rota:** `GET /realities/:realityId/in-person-challenges/:challengeId/submissions/:participantId`
- **Parâmetros da URL:**
    - `realityId` (number): ID do reality show.
    - `challengeId` (number): ID do desafio presencial.
    - `participantId` (number): ID do participante.
- **Autenticação e Autorização:**
    - Apenas usuários com o papel `ADMIN` podem acessar esta rota.
    - Protegido pelo guard `RolesGuard`.
- **Request Body:**
    - **Nenhum corpo de requisição necessário.**
- **Response (200 OK):**
    
    ```json
    {
      "challenge": {
        "status": "APPROVED",
        "scheduledFor": "2025-04-15T10:00:00.000Z",
        "thumbnailUrl": "<https://example.com/thumbnail.jpg>",
        "title": "Desafio Presencial Exemplo",
        "shortTitle": "Presencial Exemplo",
        "description": "Descrição detalhada do desafio presencial.",
        "type": "InPersonChallenge",
        "startDate": "2025-04-10T08:00:00.000Z",
        "order": 1,
        "points": 100,
        "isOpenForStart": true,
        "createdAt": "2025-04-10T08:00:00.000Z",
        "updatedAt": "2025-04-15T12:00:00.000Z"
      },
      "participant": {
        "id": 123,
        "name": "Participante Exemplo",
        "email": "participante@example.com"
      },
      "submission": {
        "status": "APPROVED",
        "totalEarnedPoints": 80,
        "submittedAt": "2025-04-14T08:00:00.000Z",
        "createdAt": "2025-04-10T08:00:00.000Z",
        "updatedAt": "2025-04-15T12:00:00.000Z"
      }
    }
    
    ```
    

---

### 🚀 **Obter Submissão de Quiz de um Desafio**

- **Rota:** `GET /realities/:realityId/challenges/submissions/:submissionId/quiz-challenges-submission`
- **Parâmetros da URL:**
    - `realityId` (number): ID do reality show.
    - `submissionId` (number): ID da submissão do quiz.
- **Autenticação e Autorização:**
    - Apenas usuários com o papel `ADMIN` podem acessar esta rota.
    - Protegido pelo guard `RolesGuard`.
- **Request Body:**
    - **Nenhum corpo de requisição necessário.**
- **Response (200 OK):**
    
    ```json
    {
      "title": "Quiz Exemplo",
      "description": "Descrição detalhada do quiz.",
      "status": "APPROVED",
      "participant": {
        "id": 123,
        "name": "Participante Exemplo"
      },
      "points": {
        "earnedPoints": 80,
        "maximumPoints": 100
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
    
    ```
    

---

### 

### 🚀 **Criar Aprovação de Submissão de Tarefa**

- **Rota:** `POST /realities/:realityId/challenges/submissions/task-submissions/:taskSubmissionId/approvals`
- **Parâmetros da URL:**
    - `realityId` (number): ID do reality show.
    - `taskSubmissionId` (number): ID da submissão da tarefa.
- **Autenticação e Autorização:**
    - Apenas usuários com o papel `ADMIN` podem acessar esta rota.
    - Protegido pelo guard `RolesGuard`.
- **Request Body:**
    
    ```json
    {
      "approved": true,
      "feedback": "Ótimo trabalho! Continue assim."
    }
    
    ```
    
- **Response (201 Created):**
    
    ```json
    {
      "id": 1,
      "taskSubmission": {
        "id": 123,
        "title": "Submissão de Tarefa Exemplo"
      },
      "user": {
        "id": 456,
        "name": "Administrador Exemplo"
      },
      "approved": true,
      "feedback": "Ótimo trabalho! Continue assim.",
      "createdAt": "2025-04-15T10:00:00.000Z",
      "updatedAt": "2025-04-15T10:00:00.000Z"
    }
    
    ```
    

---

### 

### 🚀 **Atualizar Número de Aprovações de uma Tarefa**

- **Rota:** `PUT /realities/:realityId/tasks/:taskId/approvals`
- **Parâmetros da URL:**
    - `realityId` (number): ID do reality show.
    - `taskId` (number): ID da tarefa.
- **Request Body:**
    
    ```json
    {
      "numberOfApprovals": 5
    }
    
    ```
    
- **Autenticação e Autorização:**
    - Apenas usuários com o papel `ADMIN` podem acessar esta rota.
    - Protegido pelo guard `RolesGuard`.
- **Response (200 OK):**
    
    ```json
    
    ```
    

---

### 

### 🚀 **Criar Avaliação de Submissão de Tarefa**

- **Rota:** `POST /realities/:realityId/challenges/submissions/task-submissions/:taskSubmissionId/ratings`
- **Parâmetros da URL:**
    - `realityId` (number): ID do reality show.
    - `taskSubmissionId` (number): ID da submissão da tarefa.
- **Request Body:**
    
    ```json
    {
      "ratings": [
        {
          "criteria": "Qualidade",
          "score": 8
        },
        {
          "criteria": "Originalidade",
          "score": 9
        }
      ]
    }
    
    ```
    
- **Autenticação e Autorização:**
    - Apenas usuários com o papel `ADMIN` podem acessar esta rota.
    - Protegido pelo guard `RolesGuard`.
- **Response (201 Created):**
    
    ```json
    [
      {
        "id": 1,
        "taskSubmission": {
          "id": 123,
          "title": "Submissão de Tarefa Exemplo"
        },
        "user": {
          "id": 456,
          "name": "Administrador Exemplo"
        },
        "criteria": "Qualidade",
        "score": 8,
        "createdAt": "2025-04-15T10:00:00.000Z",
        "updatedAt": "2025-04-15T10:00:00.000Z"
      },
      {
        "id": 2,
        "taskSubmission": {
          "id": 123,
          "title": "Submissão de Tarefa Exemplo"
        },
        "user": {
          "id": 456,
          "name": "Administrador Exemplo"
        },
        "criteria": "Originalidade",
        "score": 9,
        "createdAt": "2025-04-15T10:00:00.000Z",
        "updatedAt": "2025-04-15T10:00:00.000Z"
      }
    ]
    
    ```
    

---

### 🚀 **Avaliar Submissão Presencial**

- **Rota:** `POST /realities/:realityId/challenges/submissions/:submissionId/grade`
- **Parâmetros da URL:**
    - `realityId` (number): ID do reality show.
    - `submissionId` (number): ID da submissão.
- **Request Body:**
    
    ```json
    {
      "grade": 8
    }
    
    ```
    
- **Autenticação e Autorização:**
    - Apenas usuários com o papel `ADMIN` podem acessar esta rota.
    - Protegido pelo guard `RolesGuard`.
- **Response (200 OK):**
    
    ```json
    
    ```
    

---

### 🚀 **Aprovar Avaliações de Submissão de Tarefa**

- **Rota:** `POST /realities/:realityId/challenges/submissions/task-submissions/:taskSubmissionId/ratings-approvals`
- **Parâmetros da URL:**
    - `realityId` (number): ID do reality show.
    - `taskSubmissionId` (number): ID da submissão da tarefa.
- **Autenticação e Autorização:**
    - Apenas usuários com o papel `ADMIN` podem acessar esta rota.
    - Protegido pelo guard `RolesGuard`.
- **Request Body:**
    - **Nenhum corpo de requisição necessário.**
- **Response (201 Created):**
    
    ```json
    {
      "id": 1,
      "taskSubmission": {
        "id": 123,
        "title": "Submissão de Tarefa Exemplo"
      },
      "user": {
        "id": 456,
        "name": "Administrador Exemplo"
      },
      "createdAt": "2025-04-15T10:00:00.000Z",
      "updatedAt": "2025-04-15T10:00:00.000Z"
    }
    
    ```
    

---