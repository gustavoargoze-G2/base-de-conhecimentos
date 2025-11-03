# Financial

Responsável: Mateus Seixas

# List Payments

- **Rota:** `GET /payments`
- **Autenticação e Autorização:**
    - Protegido pelo guard `AuthGuard`
- **Parâmetros de Query:**
    - `options`: Objeto contendo `page` (número da página) e `pageSize` (tamanho da página).
    - `search`: Critérios de busca para filtrar pagamentos (ex: por descrição, data, etc.).
    - `sortBy`: Campo e ordem de classificação dos resultados (ex: `"date:asc"`).
    - `userId` (opcional): ID do usuário para filtrar pagamentos associados a ele.
- **Response (200 OK):**

```json
{
  "id": "string (UUID)",
  "createdAt": "string (ISO 8601 date)",
  "updatedAt": "string (ISO 8601 date)",
  "total": "number",
  "isRecurrent": "boolean",
  "isRecurrentActive": "boolean",
  "startDate": "string (optional)",
  "endDate": "string (optional)",
  "interval": "EnumRecurrentPaymentInterval (optional)",
  "typePayment": "PaymentTypeEnum (CreditCard | DebitCard | Pix)",
  "cieloPaymentId": "string (optional)",
  "cieloOrderNumber": "string (optional)",
  "date": "string (optional)",
  "value": "number (decimal)",
  "description": "FinancialDescriptionType (ex: DIZIMO_OFERTA, EVENTO, etc.)",
  "observation": "string (optional, max 150 chars)",
  "status": "PaymentStatusEnum (PENDING, APPROVED, REJECTED, etc.)",
  "user": {
    "id": "string (UUID)",
    "name": "string",
    "email": "string"
  },
  "card": {
    "id": "string (UUID)",
    "lastFourDigits": "string",
    "brand": "string"
  },
  "donation": {
    "id": "string (UUID)",
    "amount": "number",
    "purpose": "string"
  },
  "event": {
    "id": "string (UUID)",
    "name": "string",
    "date": "string"
  },
  "eventId": "string (UUID)",
  "eventType": "EventType (optional)"
}
```

- **Descrição:**
    - Este endpoint permite buscar pagamentos com filtros flexíveis, ordenação e paginação.
    - Se `userId` for fornecido, apenas os pagamentos associados a esse usuário serão retornados.
    - O comportamento da busca e ordenação depende da implementação no serviço financeiro.