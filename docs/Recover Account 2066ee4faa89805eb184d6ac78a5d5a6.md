# Recover Account

Responsável: Mateus Seixas

### **📋 Buscar Dados para Finalização de Cadastro**

- **Rota:** `GET /users/complete-registration`
- **Autenticação e Autorização:**
    - **Não protegida** (rota pública).
- **Query Params:**
    - `cred8MemberId` (string, obrigatório): ID do usuário no sistema para recuperar os dados necessários para finalizar o cadastro.
- **Descrição:**
    - Essa rota busca todas as informações necessárias para completar o cadastro de um usuário.
    - Inclui dados pessoais, de contato, congregacionais e dados detalhados de cidade, estado e país de nascimento.
- **Formato de resposta:**
    
    ```json
    {
      "id": "string",
      "name": "string",
      "role": "string",
      "cpf": "string",
      "gender": "string",
      "birthDate": "2020-01-01",
      "civilStatus": "string",
      "cityOfBirth": "string",
      "birthState": "string",
      "countryOfBirth": "string",
      "rg": "string",
      "instructionLevel": "string",
      "profession": "string",
      "fatherName": "string",
      "motherName": "string",
      "register": "string",
      "contact": {
        "id": "string",
        "zipCode": "string",
        "address": "string",
        "number": "string",
        "compliment": "string",
        "district": "string",
        "city": "string",
        "state": "string",
        "referencePoint": "string",
        "email": "string",
        "contactPhone": "string",
        "fixedPhone": "string",
        "numberForErrands": "string"
      },
      "congregation": {
        "id": "string",
        "sector": {
          "id": "number",
          "name": "string"
        },
        "congregation": {
          "churchId": "string",
          "name": "string"
        },
        "waterBaptismDate": "2020-01-01",
        "church": "string",
        "holySpiritBaptismDate": "2020-01-01",
        "admittedBy": "string",
        "issueDate": "2020-01-01"
      },
      "title": {
        "id": "string",
        "name": "string"
      },
      "id": "string",
      "name": "string",
      "state_id": "number",
      "state_name": "string",
      "country_id": "number",
      "country_name": "string",
      "city_id": "number",
      "city_name": "string"
    }
    
    ```
    

### **🔍 Recuperar Conta por Código de Membro**

- **Rota:** `GET /recover/code-member`
- **Autenticação e Autorização:**
    - **Não exige autenticação**.
- **Query Params:**
    - **Formato esperado:**
    
    ```
    h
    CopyEdit
    /recover/code-member?codeMember=123456
    
    ```
    
    - **Campos:**
        - `codeMember` (number, obrigatório): Código único do membro utilizado para localizar a conta.
- **Respostas:**
    - **200 OK**
        
        ```json
        json
        CopyEdit
        {
            "userId": "string"
        }
        
        ```
        
        - `userId` (string): ID do usuário correspondente ao código de membro informado.
    - **400 Bad Request**
        
        ```json
        json
        CopyEdit
        {
            "statusCode": 400,
            "message": "Invalid code format",
            "error": "Bad Request"
        }
        
        ```
        
        - Indica que o parâmetro `codeMember` está em um formato inválido (ex: não numérico).
    - **404 Not Found**
        
        ```json
        json
        CopyEdit
        {
            "statusCode": 404,
            "message": "O código informado não foi encontrado no nosso banco de dados. Por favor, tente a recuperação com seu CPF.",
            "error": "Not Found"
        }
        
        ```
        
        - Indica que nenhum usuário foi encontrado com o código informado.
- **Descrição:**
    - Essa rota permite recuperar o ID de um usuário com base em seu código de membro, para facilitar o processo de recuperação de conta quando o CPF não está disponível.