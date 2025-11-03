# Documentação Técnica

Responsável: Jonathan Rodrigues

## 📝 Introdução
Projeto em django para geração de QRCodes

---

## 🎯 Objetivo do Projeto
Gerar QRCodes. O QRCode aponta para o servidor django, que possui o link verdadeiro, se o qrcode estiver habilitado ele redireciona para a link certo

---

## 🔗 Links

GIt: [https://bitbucket.org/going2-mobile/mkcodes/src/master/](https://bitbucket.org/going2-mobile/mkcodes/src/master/)

Cloud: gcp going2-platform
Url Prod: [https://www.mkcodes.com](https://www.mkcodes.com/)

---

## 🏗 Arquitetura do Sistema
Django padrão com mysql e um pvc para imagens qrcode

---

## 🚀 Tecnologias Utilizadas
Django, mysql

---

## 🛠 Instalação e Configuração

execute o docker-compose up -d

### ✅ Pré-requisitos: docker compose

### 📦 Instalação:

### ⚙️ Configuração do `.env`:

[BI_EMAIL=](mailto:BI_EMAIL=mkcodes@going2.com.br)
BI_PASSWORD=
BRAINTREE_MERCHANT_ID=
BRAINTREE_PRIVATE_KEY=
BRAINTREE_PRODUCTION=
BRAINTREE_PUBLIC_KEY=
DEBUG="True"
DEFAULT_DB_ENGINE=mysql
DEFAULT_DB_HOST=
DEFAULT_DB_NAME=qrtarget
DEFAULT_DB_PWD=test@123
DEFAULT_DB_USER=qrtarget
EMAIL_HOST=
EMAIL_PASSWORD=
EMAIL_PORT="587"
EMAIL_TLS="True"
[EMAIL_USER=](mailto:EMAIL_USER=mail@going2.com.br)
HOSTNAME=https://hostdoserverdjango
PAG_SANDBOX="False"
SECRET_KEY=
TOKEN_REAL_PAG=
TOKEN_SANDBOX_PAG=
STRIPE_PUBLISHABLE_KEY=
STRIPE_SECRET_KEY=
STRIPE_ENDPOINT_SECRET=

### 🏗 Rodando o projeto:

---

## 🗄 Banco de Dados

📌 **Diagrama de Entidades e Relacionamentos (ER)**

📌 **Exemplo de Tabela (SQL):**

---

## 🔌 Endpoints da API

---

## 🔒 Autenticação e Segurança

- **Método:**
- **Esquema:**
- **Exemplo de uso:**

---

## 📏 Padrões e Convenções

- **Padrão de código:**
- **Linting:**
- **Commits:**
- **Branches:**

---

## ✅ Testes

Detalhe como testar o projeto.

- **Testes unitários:** Jest
- **Testes de integração:** Supertest
- **Rodar todos os testes:**

---

## 🚀 Deployment

Explique como fazer o deploy do projeto.

### **📦 Build da aplicação**

```bash
está no dockerfile do projeto

```

### **🚀 Deploy no Docker**

```bash

```

📌 **Hospedagem recomendada:** 

---

## 🛠 Manutenção e Suporte

Para acessar o pod do mkcodes:
- gcloud config set project going2-platform
- gcloud container clusters get-credentials going2-platform-cluster-001 --region=us-central1-a
- kubectl get pods -n g2-mkcodes-prod
- kubectl exec -it g2-mkcodes-web-6c4b4b77c5-jwf5z -n g2-mkcodes-prod -- /bin/sh
!!!!!! utilize o pod correto !!!!!

- Credenciais do mysql, entre no pod e execute:
echo $DEFAULT_DB_HOST
echo $DEFAULT_DB_PWD
echo $DEFAULT_DB_USER

- Pasta de qrcode:
/code/media/qrcodes

- Deploy:
Há um cloud build que é triggado ao subir pra master. Esse cloud build é responsável por criar uma nova imagem no gcr do projeto da gcp going2-platform. Após criado a imagem ele pega a tag e salva no kustomize do projeto no bitbucket going2-platform-gitops

Entre no ArgoCD e dê Sync caso ele não tenha ativado a atualização. Os novos deployments serão gerados e sua aplicação com a nova imagem deve rodar sem problemas. O ArgoCD é ativado sempre que um novo

---

## 📚 Referências

Inclua links úteis e documentação relevante.

- Documentação Django
- Mysql
- Kubernetes
- ArgoCD
- Cloud Build

---

### 🎯 Conclusão

Seguir essa estrutura garante que sua documentação seja **completa, clara e útil para qualquer desenvolvedor** que precise entender ou contribuir com o projeto.