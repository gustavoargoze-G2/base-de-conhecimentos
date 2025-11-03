# Documentação Técnica - Saint Gobain Realities Painel Administrativo

Responsável: Leonardo Coelho Ruas

## Introdução

O sistema desenvolvido é um **painel administrativo para gestão de realities**, projetado para facilitar o controle e acompanhamento das etapas do programa. Nele, **administradores podem criar desafios**, acompanhar o desempenho dos participantes e **avaliar suas respostas diretamente na plataforma**. O sistema realiza **a seleção automática dos participantes com as maiores pontuações a cada etapa**, tornando o processo mais ágil, transparente e eficiente.

---

## Links

Git:   [https://bitbucket.org/going2-mobile/sgb-reality-backoffice/src](mailto:git@bitbucket.org)
Url Pedreiro Prod: [https://admin.pedreirotopbrasil.com.br/login](https://admin.pedreirotopbrasil.com.br/login)

Url Mestre Drywall Prod: [https://admin.mestredodrywallplaco.com.br/](https://admin.mestredodrywallplaco.com.br/)

---

## Arquitetura do Sistema

O **painel administrativo do sistema de realities** foi desenvolvido utilizando o **Next.js**, um framework moderno baseado em **React**, que permite a criação de aplicações web rápidas, escaláveis e com renderização híbrida (SSR e SSG). O projeto combina uma arquitetura organizada e modular com uma interface intuitiva, voltada à gestão eficiente das etapas do reality — desde a criação dos desafios até a avaliação e seleção automática dos participantes com melhor desempenho.

A estrutura segue os padrões do **Next.js**, com uma divisão clara entre camadas e responsabilidades:

- **/app:** Contém as páginas principais do painel, como Login, Dashboard, Desafios e Avaliações.
- **/components:** Conjunto de componentes reutilizáveis, como botões, modais, tabelas e formulários.
- **/hooks:** Hooks personalizados para controle de estado, formulários e integração com APIs.
- **/services:** Camada responsável pela comunicação com o backend, utilizando Axios e React Query.
- **/styles:** Estilos globais e configurações do Tailwind CSS.
- **/utils:** Funções auxiliares, manipulação de datas (com **date-fns** e **moment**) e tratamento de dados.

---

## Tecnologias Utilizadas

- **Next.js:** Framework principal utilizado para a construção da aplicação, proporcionando performance otimizada e estrutura robusta para rotas, páginas e componentes.
- **React e React Hook Form:** Utilizados para construção de interfaces dinâmicas e controle eficiente de formulários e validações.
- **Material UI (MUI):** Biblioteca de componentes visuais que garante uma interface moderna, responsiva e consistente.
- **React Query:** Responsável pelo gerenciamento e cache de requisições, otimizando a comunicação com o backend.
- **Axios:** Biblioteca para integração com APIs REST, facilitando o consumo e envio de dados.
- **Firebase:** Utilizado para autenticação, armazenamento e integração de dados em tempo real.
- **Chart.js e React-Chartjs-2:** Empregados para exibição de gráficos e dashboards de desempenho.
- **Tailwind CSS:** Framework CSS que auxilia na estilização rápida e padronizada da interface.

---

## Instalação e Configuração

### Pré-requisitos:

- Node.js 22+

### Instalação:

```bash
git clone git@bitbucket.org:going2-mobile/sgb-reality-backoffice.git
cd sgb-reality-backoffice
npm install
```

### Configuração do `.env`:

```
NEXT_PUBLIC_API_BASE_URL=
NEXT_PUBLIC_REALITY_ID=

NEXT_PUBLIC_COLOR_PRIMARY=
NEXT_PUBLIC_COLOR_SECONDARY=
NEXT_PUBLIC_TITLE=
NEXT_PUBLIC_LOGO=
NEXT_PUBLIC_FAVICON=

NEXT_PUBLIC_FIREBASE_KEY=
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
      --build-arg _ENVIRONMENT=$_ENVIRONMENT 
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
      --update-env-vars=_ENVIRONMENT=$_ENVIRONMENT
    automapSubstitutions: true

timeout: 900s

options:
  logging: CLOUD_LOGGING_ONLY
  dynamicSubstitutions: true
  machineType: E2_HIGHCPU_8

substitutions:
  _SERVICE_NAME: sgb-reality-backoffice
  _SERVICE_REGION: us-central1
  _IMAGE_NAME: sgb-reality-backoffice
  _ARTIFACT_REGISTRY_REPOSITORY: southamerica-east1-docker.pkg.dev/${PROJECT_ID}/sgb-reality-backoffice
```

Dockerfile

```bash
ARG _ENVIRONMENT

FROM node:18-alpine AS base

# Install dependencies only when needed
FROM base AS deps
# Check https://github.com/nodejs/docker-node/tree/b4117f9333da4138b03a546ec926ef50a31506c3#nodealpine to understand why libc6-compat might be needed.
RUN apk add --no-cache libc6-compat
WORKDIR /app

# Install dependencies based on the preferred package manager
COPY package.json yarn.lock* package-lock.json* pnpm-lock.yaml* ./
RUN \
  if [ -f yarn.lock ]; then yarn --frozen-lockfile; \
  elif [ -f package-lock.json ]; then npm ci; \
  elif [ -f pnpm-lock.yaml ]; then corepack enable pnpm && pnpm i --frozen-lockfile; \
  else echo "Lockfile not found." && exit 1; \
  fi

# Rebuild the source code only when needed
FROM base AS builder
ARG _ENVIRONMENT
ENV _ENVIRONMENT $_ENVIRONMENT

WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .

# Next.js collects completely anonymous telemetry data about general usage.
# Learn more here: https://nextjs.org/telemetry
# Uncomment the following line in case you want to disable telemetry during the build.
# ENV NEXT_TELEMETRY_DISABLED 1

RUN \
  if [ -f yarn.lock ]; then yarn run build; \
  elif [ -f package-lock.json ]; then npm run build; \
  elif [ -f pnpm-lock.yaml ]; then corepack enable pnpm && pnpm run build; \
  else echo "Lockfile not found." && exit 1; \
  fi

# Production image, copy all the files and run next
FROM base AS runner
ARG _ENVIRONMENT
ENV _ENVIRONMENT $_ENVIRONMENT

WORKDIR /app

ENV NODE_ENV production
# Uncomment the following line in case you want to disable telemetry during runtime.
# ENV NEXT_TELEMETRY_DISABLED 1

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public

# Set the correct permission for prerender cache
RUN mkdir .next
RUN chown nextjs:nodejs .next

# Automatically leverage output traces to reduce image size
# https://nextjs.org/docs/advanced-features/output-file-tracing
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000

ENV PORT 3000

# server.js is created by next build from the standalone output
# https://nextjs.org/docs/pages/api-reference/next-config-js/output
CMD HOSTNAME="0.0.0.0" node server.js
```

---

## Referências

- [Documentação React](https://react.dev/learn)
- [Documentação Next.js](https://nextjs.org/docs)

---