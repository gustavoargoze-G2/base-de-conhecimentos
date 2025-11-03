
# 📘 Policoders Gestão LP - API

API .NET 7 preparada para execução como função Lambda em ambiente AWS com deploy via container Docker e suporte ao AWS SAM.

---

## 🐳 Build da imagem Docker

Dentro da pasta `src/Policoders.LP.API`, execute:

```bash
docker build -t policoders.lp.api:gestaolpapifunction-latest .
```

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
