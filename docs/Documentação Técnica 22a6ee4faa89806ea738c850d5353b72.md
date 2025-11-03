# Documentação Técnica

Responsável: Vinícius Basílio

## 📝 Introdução

Aqui deve ser feita uma breve descrição sobre o projeto, seu contexto e a motivação para sua criação.

---

## 🎯 Objetivo do Projeto

Explique o que o projeto faz e qual problema ele resolve.

---

## 🔗 Links

GIt:   `git@bitbucket.org:going2-mobile/maker-lp.git`

Cloud:  `cloud`
Url Prod: `https://prod.d2ydgc03vgfxfc.amplifyapp.com`

---

## 🏗 Arquitetura do Sistema

Descreva a arquitetura geral do projeto, incluindo diagramas se necessário.

**Exemplo de estrutura:**

- **Backend: C#**
- **Frontend:** HTML & CSS / Blazor
- **Banco de Dados:** MySQL
- **Infraestrutura: AWS**

📌 **Diagrama de Arquitetura:**

---

## 🚀 Tecnologias Utilizadas

Liste todas as tecnologias utilizadas no projeto.

**Exemplo:**

- **Linguagem:** C#
- **Framework: Entity Framework**
- **Banco de Dados:** MySQL
- **ORM:** Entity ORM
- **Autenticação:**
- **Gerenciamento de Estado:**
- **Hospedagem:**

---

## 🛠 Instalação e Configuração

Explique como instalar e configurar o projeto.

### ✅ Pré-requisitos:

- NET 7.0

### 📦 Instalação:

```jsx
1. Instalar .NET 7.0 SDK
2. Instalar MySQL
3. Criar banco gestao_lp_dev
4. Configurar connection string
5. Rodar migrations
```

---

### ⚙️ Configuração do `.env`:

```jsx
Abra o appsettings.Development.json:

{
  "JwtSecret": "bXktc3VwZXItc2VjcmV0LWp3dC1rZXktMTIzNDU2Nzg5MDEyMzQ1Ng==",
  "ConnectionStrings": {
    "MySqlConnection": "Server=localhost;Database=gestao_lp_dev;Uid=root;Pwd=root;"
  },
  "Serilog": {
    "Using": [ "Serilog.Sinks.Console" ],
    "MinimumLevel": { "Default": "Information" },
    "WriteTo": [ { "Name": "Console" } ]
  },
  "API_STORAGE": "http://localhost:5001/",
  "API_ENV": "Dev",
  "CorsHosts": [ "https://localhost:5020", "http://localhost:5020" ],
  "DbMigrate": true,
  "CreateAdminUser": true,
  "SeedTemplates": true,
  "SeedConsultors": true,
  "JwtExpMinutes": 120
}
```

### 🏗 Rodando o projeto:

```jsx
1. Rodar API com o run do Visual Studio
2. Em outro terminal, rodar frontend com run do Visual Studio
3. Executar scripts SQL para dados iniciais
4. Acessar https://localhost:5020
```

---

## 🗄 Banco de Dados

O banco de dados é gerado pelo próprio ORM, o que serve para nós a nível de testes.

---

## 📚Referências

Inclua links úteis e documentação relevante.

- Documentação NestJS
- [TypeORM](https://typeorm.io/)
- [JWT](https://jwt.io/)

---

# Como fazer deploy na AWS?

[Fazendo deploy na AWS.md](Fazendo_deploy_na_AWS.md)

```markdown

# 📘 Policoders Gestão LP - API

API .NET 7 preparada para execução como função Lambda em ambiente AWS com deploy via container Docker e suporte ao AWS SAM.

---

## 🐳 Build da imagem Docker

Dentro da pasta `src/Policoders.LP.API`, execute:

docker build -t policoders.lp.api:gestaolpapifunction-latest .

---

## 🚀 Publicando a imagem no Amazon ECR

1. Autentique-se no ECR:

```bash
aws ecr get-login-password --region sa-east-1 | docker login --username AWS --password-stdin 457845783911.dkr.ecr.sa-east-1.amazonaws.com
```

2. Envie a imagem:

```bash
docker tag policoders.lp.api:gestaolpapifunction-latest 457845783911.dkr.ecr.sa-east-1.amazonaws.com/policoders.lp.api:gestaolpapifunction-latest
docker push 457845783911.dkr.ecr.sa-east-1.amazonaws.com/policoders.lp.api:gestaolpapifunction-latest
```

---

## ⚙️ Deploy com AWS SAM CLI

1. Execute o build da aplicação:

```bash
sam build
```

2. Realize o deploy com:

```bash
sam deploy   --stack-name gestao-lp-sp-api   --capabilities CAPABILITY_IAM   --region sa-east-1   --template-file .aws-sam/build/template.yaml   --guided
```

---

## 🧪 Testes Locais (Opcional)

Para testar localmente a API containerizada:

```bash
docker run -it policoders.lp.api:gestaolpapifunction-latest
```

---

## 🛠️ Observações

- O projeto está configurado para utilizar variáveis de ambiente como `JwtSecret`, `CorsHosts`, entre outras.
- O deploy assume que a imagem está corretamente configurada com o handler:

```json
CMD ["Policoders.LP.API::Policoders.LP.API.LambdaEntryPoint::FunctionHandlerAsync"]
```

- CORS e autenticação devem estar devidamente configurados no `Startup.cs`.

---

Desenvolvido por [Policoders Soluções em TI](https://policoders.com)

```