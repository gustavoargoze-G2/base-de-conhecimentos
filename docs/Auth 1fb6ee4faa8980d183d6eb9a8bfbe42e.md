# Auth

Responsável: Mateus Seixas

# Login

## Endpoint

`POST /auth/login`

## Descrição

Endpoint para autenticação de usuários utilizando CPF e senha. Realiza validações de segurança e registro de tentativas de acesso.

---

## Request

### Body

```json
{
  "cpf": "string (formato 123.456.789-09)",
  "password": "string"
}
```

## Login Mobile

- **Rota:** `POST /auth`
- **Autenticação e Autorização:**
    - Não requer autenticação prévia.
- **Request Body:**
    - **Formato esperado:**

```json
{
  "email": "string",
  "password": "string"
}
```

- Response (200 OK):

```json
{
  "access_token": "string",
  "userInfo": {
    "id": "string",
    "role": "string"
  }
}
```

**Responses possíveis:**

- `200 OK` — O usuário foi logado com sucesso.
- `401 Unauthorized` — E-mail ou senha incorreta.