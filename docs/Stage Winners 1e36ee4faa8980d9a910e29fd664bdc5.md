# Stage Winners

Responsável: Leonardo Coelho Ruas

### 🚀 Selecionar vencedores da etapa / avanço de etapa

- **Rota:** `POST /realities/:realityId/stage-winners-selection`
- **Request Body:**
    
    ```json
    {
    	"currentStageId": 1,
      "nextStageId": 2,
      "notificationTitle": "Parabens, você avançou de etapa",
      "notificationText": "Complete seu perfil";
    }
    ```
    
- **Response (200 OK): void**