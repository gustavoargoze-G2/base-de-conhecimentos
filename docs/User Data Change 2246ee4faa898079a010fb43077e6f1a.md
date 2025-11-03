# User Data Change

Responsável: Mateus Seixas

### **📝 Solicitar Alteração de Dados Cadastrais**

- **Rota:** `POST /user-data-change`
- **Autenticação e Autorização:**
    - Protegido pelo guard `AuthGuard`.
- **Request Body:**
    - **Formato esperado:**

```jsx
{
  "personal": {
    "name": "string",
    "birthDate": "2024-01-01",
    "civilStatus": "SINGLE",
    "gender": "MALE",
    "fatherName": "string",
    "motherName": "string",
    "nameOfTheSpouse": "string",
    "spouseDateOfBirth": "2024-01-01",
    "weddingDate": "2024-01-01",
    "origin": "INTERNAL",
    "instructionLevel": "HIGH_SCHOOL",
    "profession": "string",
    "nationality": "string",
    "cityOfBirth": "string",
    "birthState": "string",
    "countryOfBirth": "string",
    "rg": "string",
    "dateRgOfIssue": "string",
    "issuingRg": "string",
    "reason": { /* objeto com o motivo */ },
    "register": "string",
    "registerLocal": "string",
    "cgadb": "string",
    "getINSS": 123456
  },
  "contact": {
    "contactPhone": "string",
    "fixedPhone": "string",
    "numberForErrands": "string",
    "email": "email@example.com",
    "observation": "string",
    "zipCode": "string",
    "address": "string",
    "number": "string",
    "compliment": "string",
    "district": "string",
    "city": "string",
    "state": "string",
    "referencePoint": "string"
  },
  "signature": "base64string",
  "documents": [
    {
      "typeDocument": "CPF",
      "url": "https://exemplo.com/documento.pdf",
      "side": "FRONT"
    }
  ],
  "sectorId": "abc123",
  "congregationId": 456
}
```

- **Campos:**
    - `personal` (objeto, opcional): Dados pessoais atualizados. Ex.: nome, data de nascimento, RG, CGADB etc.
    - `contact` (objeto, opcional): Dados de contato atualizados. Ex.: telefone, endereço, e-mail etc.
    - `signature` (string, opcional): Assinatura digitalizada em base64.
    - `documents` (array, opcional): Lista de documentos anexados à solicitação.
        - `typeDocument` (string): Tipo do documento (ex.: CPF, RG).
        - `url` (string): Link do arquivo enviado.
        - `side` (string): Lado do documento (`FRONT` ou `BACK`).
    - `sectorId` (string, opcional): ID do setor relacionado à congregação informada.
    - `congregationId` (number, opcional): ID da congregação solicitada.
- **Descrição:**
    - Essa rota cria uma solicitação de alteração de dados cadastrais para o usuário autenticado.
    - Caso já exista uma solicitação em andamento, a nova requisição será rejeitada.
    - Os dados preenchidos substituem os dados antigos após aprovação.
    - Documentos anexados podem ser removidos automaticamente se houver erro no processamento.