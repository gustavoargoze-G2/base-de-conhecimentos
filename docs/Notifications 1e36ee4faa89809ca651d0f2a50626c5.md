# Notifications

Responsável: Leonardo Coelho Ruas

### 🚀 Pegar notificações do usuário atual

- **Rota:** `GET /realities/:realityId/notifications`
- **Request Body:**
    
    ```json
    {}
    ```
    
- **Response (200 OK):**
    
    ```json
    [
        {
            "id": 4201,
            "createdAt": "2025-04-25T19:23:59.377Z",
            "type": "CHALLENGE_REJECTED",
            "title": "Desafio reprovado",
            "text": "Desafio 2 reprovado. Tente novamente para conquistar mais pontos até a finalização desta etapa.",
            "seen": true,
            "challenge": {
                "id": 7,
                "createdAt": "2024-06-05T13:18:12.987Z",
                "updatedAt": "2025-04-25T21:40:21.877Z",
                "thumbnailUrl": "https://storage.googleapis.com/sgb-reality-prod/assets/realities/pedreiro-top/challenge_thumbnails/stage1_challenge2_2025.png",
                "title": "Envie 5 fotos da sua obra",
                "shortTitle": "Envie 5 fotos da sua obra",
                "description": "Envie fotos de 5 obras diferentes que você tenha trabalhado.",
                "type": "MediaChallenge",
                "startDate": "2025-04-16",
                "isOpenForStart": true,
                "order": 2,
                "points": 100,
                "mediaTutorial": "https://storage.googleapis.com/sgb-reality-prod/assets/realities/pedreiro-top/media-tutorials/stage1_challenge2_2025.png",
                "stageId": 2
            }
        },
        {
            "id": 4200,
            "createdAt": "2025-04-25T19:23:55.613Z",
            "type": "CHALLENGE_REJECTED",
            "title": "Desafio reprovado",
            "text": "Desafio 2 reprovado. Tente novamente para conquistar mais pontos até a finalização desta etapa.",
            "seen": true,
            "challenge": {
                "id": 7,
                "createdAt": "2024-06-05T13:18:12.987Z",
                "updatedAt": "2025-04-25T21:40:21.877Z",
                "thumbnailUrl": "https://storage.googleapis.com/sgb-reality-prod/assets/realities/pedreiro-top/challenge_thumbnails/stage1_challenge2_2025.png",
                "title": "Envie 5 fotos da sua obra",
                "shortTitle": "Envie 5 fotos da sua obra",
                "description": "Envie fotos de 5 obras diferentes que você tenha trabalhado.",
                "type": "MediaChallenge",
                "startDate": "2025-04-16",
                "isOpenForStart": true,
                "order": 2,
                "points": 100,
                "mediaTutorial": "https://storage.googleapis.com/sgb-reality-prod/assets/realities/pedreiro-top/media-tutorials/stage1_challenge2_2025.png",
                "stageId": 2
            }
        },
        {
            "id": 4199,
            "createdAt": "2025-04-25T19:23:11.676Z",
            "type": "CHALLENGE_REJECTED",
            "title": "Desafio reprovado",
            "text": "Desafio 2 reprovado. Tente novamente para conquistar mais pontos até a finalização desta etapa.",
            "seen": true,
            "challenge": {
                "id": 7,
                "createdAt": "2024-06-05T13:18:12.987Z",
                "updatedAt": "2025-04-25T21:40:21.877Z",
                "thumbnailUrl": "https://storage.googleapis.com/sgb-reality-prod/assets/realities/pedreiro-top/challenge_thumbnails/stage1_challenge2_2025.png",
                "title": "Envie 5 fotos da sua obra",
                "shortTitle": "Envie 5 fotos da sua obra",
                "description": "Envie fotos de 5 obras diferentes que você tenha trabalhado.",
                "type": "MediaChallenge",
                "startDate": "2025-04-16",
                "isOpenForStart": true,
                "order": 2,
                "points": 100,
                "mediaTutorial": "https://storage.googleapis.com/sgb-reality-prod/assets/realities/pedreiro-top/media-tutorials/stage1_challenge2_2025.png",
                "stageId": 2
            }
        },
        {
            "id": 4198,
            "createdAt": "2025-04-25T19:23:10.859Z",
            "type": "CHALLENGE_REJECTED",
            "title": "Desafio reprovado",
            "text": "Desafio 2 reprovado. Tente novamente para conquistar mais pontos até a finalização desta etapa.",
            "seen": true,
            "challenge": {
                "id": 7,
                "createdAt": "2024-06-05T13:18:12.987Z",
                "updatedAt": "2025-04-25T21:40:21.877Z",
                "thumbnailUrl": "https://storage.googleapis.com/sgb-reality-prod/assets/realities/pedreiro-top/challenge_thumbnails/stage1_challenge2_2025.png",
                "title": "Envie 5 fotos da sua obra",
                "shortTitle": "Envie 5 fotos da sua obra",
                "description": "Envie fotos de 5 obras diferentes que você tenha trabalhado.",
                "type": "MediaChallenge",
                "startDate": "2025-04-16",
                "isOpenForStart": true,
                "order": 2,
                "points": 100,
                "mediaTutorial": "https://storage.googleapis.com/sgb-reality-prod/assets/realities/pedreiro-top/media-tutorials/stage1_challenge2_2025.png",
                "stageId": 2
            }
        },
        {
            "id": 4197,
            "createdAt": "2025-04-25T19:23:10.147Z",
            "type": "CHALLENGE_REJECTED",
            "title": "Desafio reprovado",
            "text": "Desafio 2 reprovado. Tente novamente para conquistar mais pontos até a finalização desta etapa.",
            "seen": true,
            "challenge": {
                "id": 7,
                "createdAt": "2024-06-05T13:18:12.987Z",
                "updatedAt": "2025-04-25T21:40:21.877Z",
                "thumbnailUrl": "https://storage.googleapis.com/sgb-reality-prod/assets/realities/pedreiro-top/challenge_thumbnails/stage1_challenge2_2025.png",
                "title": "Envie 5 fotos da sua obra",
                "shortTitle": "Envie 5 fotos da sua obra",
                "description": "Envie fotos de 5 obras diferentes que você tenha trabalhado.",
                "type": "MediaChallenge",
                "startDate": "2025-04-16",
                "isOpenForStart": true,
                "order": 2,
                "points": 100,
                "mediaTutorial": "https://storage.googleapis.com/sgb-reality-prod/assets/realities/pedreiro-top/media-tutorials/stage1_challenge2_2025.png",
                "stageId": 2
            }
        },
        {
            "id": 4196,
            "createdAt": "2025-04-25T19:23:03.876Z",
            "type": "CHALLENGE_REJECTED",
            "title": "Desafio reprovado",
            "text": "Desafio 2 reprovado. Tente novamente para conquistar mais pontos até a finalização desta etapa.",
            "seen": true,
            "challenge": {
                "id": 7,
                "createdAt": "2024-06-05T13:18:12.987Z",
                "updatedAt": "2025-04-25T21:40:21.877Z",
                "thumbnailUrl": "https://storage.googleapis.com/sgb-reality-prod/assets/realities/pedreiro-top/challenge_thumbnails/stage1_challenge2_2025.png",
                "title": "Envie 5 fotos da sua obra",
                "shortTitle": "Envie 5 fotos da sua obra",
                "description": "Envie fotos de 5 obras diferentes que você tenha trabalhado.",
                "type": "MediaChallenge",
                "startDate": "2025-04-16",
                "isOpenForStart": true,
                "order": 2,
                "points": 100,
                "mediaTutorial": "https://storage.googleapis.com/sgb-reality-prod/assets/realities/pedreiro-top/media-tutorials/stage1_challenge2_2025.png",
                "stageId": 2
            }
        },
        {
            "id": 4195,
            "createdAt": "2025-04-25T19:22:59.709Z",
            "type": "CHALLENGE_REJECTED",
            "title": "Desafio reprovado",
            "text": "Desafio 2 reprovado. Tente novamente para conquistar mais pontos até a finalização desta etapa.",
            "seen": true,
            "challenge": {
                "id": 7,
                "createdAt": "2024-06-05T13:18:12.987Z",
                "updatedAt": "2025-04-25T21:40:21.877Z",
                "thumbnailUrl": "https://storage.googleapis.com/sgb-reality-prod/assets/realities/pedreiro-top/challenge_thumbnails/stage1_challenge2_2025.png",
                "title": "Envie 5 fotos da sua obra",
                "shortTitle": "Envie 5 fotos da sua obra",
                "description": "Envie fotos de 5 obras diferentes que você tenha trabalhado.",
                "type": "MediaChallenge",
                "startDate": "2025-04-16",
                "isOpenForStart": true,
                "order": 2,
                "points": 100,
                "mediaTutorial": "https://storage.googleapis.com/sgb-reality-prod/assets/realities/pedreiro-top/media-tutorials/stage1_challenge2_2025.png",
                "stageId": 2
            }
        },
        {
            "id": 2473,
            "createdAt": "2025-04-09T20:16:42.121Z",
            "type": "CHALLENGE_APPROVED",
            "title": "Desafio aprovado",
            "text": "Parabéns, Desafio 1 aprovado. Sua pontuação aumentou, e está mais próximo de avançar para a próxima etapa",
            "seen": true,
            "challenge": {
                "id": 6,
                "createdAt": "2024-06-05T13:18:12.646Z",
                "updatedAt": "2025-04-09T03:14:41.092Z",
                "thumbnailUrl": "https://storage.googleapis.com/sgb-reality-prod/assets/realities/pedreiro-top/challenge_thumbnails/stage1_challenge1.png?v=0",
                "title": "Comece enviando uma foto sua",
                "shortTitle": "Comece enviando uma foto sua",
                "description": "Siga as instruções abaixo para escolher a melhor foto.",
                "type": "MediaChallenge",
                "startDate": "2025-04-04",
                "isOpenForStart": true,
                "order": 1,
                "points": 50,
                "mediaTutorial": "https://storage.googleapis.com/sgb-reality-prod/assets/realities/pedreiro-top/media-tutorials/stage1_challenge1.png?v=0",
                "stageId": 2
            }
        }
    ]
    ```