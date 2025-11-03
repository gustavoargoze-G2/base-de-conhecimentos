# Courses

Responsável: Caio Souza

### 🚀 **Obter Cursos de um Reality**

- **Rota:** `GET /realities/:realityId/courses`
- **Parâmetros da URL:**
    - courses.controller.ts ) (number): ID do reality show.
- **Autenticação e Autorização:**
    - Protegido pelo guard [`RealityAccessGuard`](https://www.notion.so/going2thefuture/src/realities/guards/reality-access.guard.ts).
- **Request Body:**
    - **Nenhum corpo de requisição necessário.**
- **Response (200 OK):**
    
    ```json
    {
      "data": [
        {
          "title": "Curso Exemplo",
          "thumbnailUrl": "<https://example.com/thumbnail.jpg>",
          "courseUrl": "<https://example.com/course>",
          "examPoints": 50,
          "coursePoints": 100,
          "points": 150,
          "status": "COMPLETED",
          "percentage": 100
        },
        {
          "title": "Curso Exemplo 2",
          "thumbnailUrl": "<https://example.com/thumbnail2.jpg>",
          "courseUrl": "<https://example.com/course2>",
          "examPoints": null,
          "coursePoints": 80,
          "points": 80,
          "status": "IN_PROGRESS",
          "percentage": 50
        }
      ]
    }
    
    ```
    

---

### 🚀 **Obter Contagem de Cursos Completados pelo Usuário**

- **Rota:** `GET /realities/:realityId/completed-courses`
- **Parâmetros da URL:**
    - courses.controller.ts ) (number): ID do reality show.
- **Autenticação e Autorização:**
    - Protegido pelo guard [`RealityAccessGuard`](https://www.notion.so/going2thefuture/src/realities/guards/reality-access.guard.ts).
- **Request Body:**
    - **Nenhum corpo de requisição necessário.**
- **Response (200 OK):**
    
    ```json
    {
      "completedCourses": 5
    }
    
    ```
    

---