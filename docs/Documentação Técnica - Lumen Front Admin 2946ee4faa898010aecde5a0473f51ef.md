# Documentação Técnica - Lumen Front Admin

Responsável: Leonardo Coelho Ruas

## Introdução

O objetivo deste projeto é o desenvolvimento de um painel administrativo de uma plataforma digital moderna para a Lumen Peregrinações e Turismo, que permita a compra automatizada de pacotes de viagens, junto a um sistema sólido e inteligente de gestão administrativa.

## Links

Git: [https://github.com/Going2Custom/lumen-front-admin](https://github.com/Going2Custom/lumen-front-admin)
Url Prod: Não definido

Url Stag: [https://lumen-admin-frontend-74644375897.us-east1.run.app/](https://lumen-admin-frontend-74644375897.us-east1.run.app/)

---

## Arquitetura do Sistema

O painel administrativo foi desenvolvido utilizando o **Next.js**, um framework moderno baseado em **React**, que permite a criação de aplicações web rápidas, escaláveis e com renderização híbrida (SSR e SSG). O projeto combina uma arquitetura organizada e modular com uma interface voltada à gestão de pacotes de viagem, na qual é possível criar pacotes e fornecedores, adicionar cupons de descontos, enviar notificações, customizar imagens dos banners mostrados no site, entre outras funcionalidades.

A estrutura segue os padrões do **Next.js**, com uma divisão clara entre camadas e responsabilidades:

- **/app:** Contém as páginas principais do painel, como Login, Dashboard, Desafios e Avaliações.
- **/components:** Conjunto de componentes reutilizáveis, como botões, modais, tabelas e formulários.
- **/hooks:** Hooks personalizados para controle de estado, formulários e integração com APIs.

---

## Tecnologias Utilizadas

- **Next.js:** Framework principal utilizado para a construção da aplicação, proporcionando performance otimizada e estrutura robusta para rotas, páginas e componentes.
- **React e React Hook Form:** Utilizados para construção de interfaces dinâmicas e controle eficiente de formulários e validações.
- **React Query:** Responsável pelo gerenciamento e cache de requisições, otimizando a comunicação com o backend.
- **Axios:** Biblioteca para integração com APIs REST, facilitando o consumo e envio de dados.
- **Tailwind CSS:** Framework CSS que auxilia na estilização rápida e padronizada da interface.
- **ShadCN/UI:** Biblioteca de componentes construída sobre o Radix UI e estilizada com Tailwind CSS. Fornece componentes acessíveis, consistentes e altamente personalizáveis, facilitando a criação de interfaces modernas e coesas com menor esforço de design.
- **Lucide React:** Conjunto de ícones otimizados em SVG para React, utilizados em conjunto com o ShadCN/UI. Permite a fácil integração de ícones leves, escaláveis e personalizáveis, garantindo consistência visual e melhor experiência de usuário.
- **Orval:** Ferramenta de geração automática de clientes API a partir de especificações OpenAPI (Swagger). Facilita a integração entre frontend e backend ao criar automaticamente funções tipadas para requisições HTTP, reduzindo erros, melhorando a produtividade e garantindo consistência no consumo das APIs.

---

## Instalação e Configuração

### Pré-requisitos:

- Node.js 22+

### Instalação:

```bash
git clone git@github.com:Going2Custom/lumen-front-admin.git
cd lumen-front-admin
npm install
```

### Configuração do `.env`:

```bash
API_URL=
APP_URL=
NEXTAUTH_URL=
NEXTAUTH_SECRET=
```

### Rodando o projeto:

```bash
npm run dev
```

---

## Deployment

Feito no Cloud Build e Cloud Run com os seguintes arquivos de configuração:

cloudbuild.yaml

```bash
steps:
  - id: Build and tag container image
    name: gcr.io/cloud-builders/docker
    script: >
      docker build --no-cache 
      --build-arg API_URL=$_API_URL 
      --build-arg NEXTAUTH_SECRET=$_NEXTAUTH_SECRET 
      --build-arg NEXTAUTH_URL=$_NEXTAUTH_URL 
      --build-arg APP_URL=$_APP_URL 
      -t $_ARTIFACT_REGISTRY_REPOSITORY/$_IMAGE_NAME:latest 
      -t $_ARTIFACT_REGISTRY_REPOSITORY/$_IMAGE_NAME:$COMMIT_SHA 
      . -f Dockerfile
    automapSubstitutions: true

  - id: Push container images to Artifact Registry
    name: 'gcr.io/cloud-builders/docker'
    script: |
      docker push $_ARTIFACT_REGISTRY_REPOSITORY/$_IMAGE_NAME:latest 
      docker push $_ARTIFACT_REGISTRY_REPOSITORY/$_IMAGE_NAME:$COMMIT_SHA
    automapSubstitutions: true

  - id: Deploy service to Cloud Run
    name: 'gcr.io/google.com/cloudsdktool/cloud-sdk'
    script: >
      gcloud run services update $_SERVICE_NAME 
      --region=$_SERVICE_REGION 
      --image=$_ARTIFACT_REGISTRY_REPOSITORY/$_IMAGE_NAME:$COMMIT_SHA 
      --platform=managed
    automapSubstitutions: true

timeout: 900s

options:
  logging: CLOUD_LOGGING_ONLY
  dynamicSubstitutions: true
  machineType: E2_HIGHCPU_8

substitutions:
  _SERVICE_NAME: lumen-admin-frontend
  _SERVICE_REGION: us-east1
  _IMAGE_NAME: lumen-admin-frontend
  _ARTIFACT_REGISTRY_REPOSITORY: ${_SERVICE_REGION}-docker.pkg.dev/${PROJECT_ID}/lumen-admin-frontend
```

Dockerfile:

```bash
ARG API_URL 
ARG APP_URL 
ARG NEXTAUTH_URL 
ARG NEXTAUTH_SECRET

FROM node:22-alpine AS builder

ARG API_URL 
ARG APP_URL 
ARG NEXTAUTH_URL 
ARG NEXTAUTH_SECRET

ENV API_URL=$API_URL
ENV APP_URL=$APP_URL 
ENV NEXTAUTH_URL=$NEXTAUTH_URL 
ENV NEXTAUTH_SECRET=$NEXTAUTH_SECRET

WORKDIR /app

COPY package.json pnpm-lock.yaml* ./
RUN npm install -g pnpm && pnpm install

COPY . .

RUN pnpm orval && pnpm build

FROM node:22-alpine AS runner

ARG API_URL 
ARG APP_URL 
ARG NEXTAUTH_URL 
ARG NEXTAUTH_SECRET

ENV API_URL=$API_URL
ENV APP_URL=$APP_URL 
ENV NEXTAUTH_URL=$NEXTAUTH_URL 
ENV NEXTAUTH_SECRET=$NEXTAUTH_SECRET

WORKDIR /app

RUN npm install -g pnpm

COPY --from=builder /app/public ./public
COPY --from=builder /app/.next ./.next
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./package.json

EXPOSE 3000
ENV NODE_ENV=production

CMD ["pnpm", "start"]
```

---

## Referências

**Documentações Oficiais**

- [Documentação React](https://react.dev/learn)
- [Documentação Next.js](https://nextjs.org/docs)
- [Documentação Orval](https://orval.dev/overview)

---