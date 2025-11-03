# Documentação Técnica - Saint Gobain Realities Portal do Participante

Responsável: Leonardo Coelho Ruas

## Introdução

O sistema desenvolvido é um portal voltado para os participantes de um reality show baseado em desafios. Nele, os usuários podem acessar as etapas do programa, visualizar e realizar os desafios propostos, acompanhar seus resultados e progressão ao longo da competição. O portal foi projetado para oferecer uma experiência interativa e intuitiva, permitindo que os participantes se envolvam ativamente em cada fase até a etapa final do reality.

---

## Links

Git:   [https://bitbucket.org/going2-mobile/sgb-reality-frontend/src/](mailto:git@bitbucket.org)
Url Pedreiro Prod: [https://portal.pedreirotopbrasil.com.br/dashboard](https://portal.pedreirotopbrasil.com.br/sign-in)

Url Mestre Drywall Prod: [https://portal.mestredodrywallplaco.com.br/dashboard](https://portal.mestredodrywallplaco.com.br/dashboard)

---

## Arquitetura do Sistema

O portal do participante foi desenvolvido utilizando **React**, em conjunto com o ecossistema moderno de ferramentas JavaScript. O sistema tem como objetivo permitir que os participantes de um reality show acessem os desafios de cada etapa, enviem suas respostas, acompanhem seu progresso e avancem ao longo da competição até a fase final.

A aplicação foi construída com **Vite** como bundler e **TypeScript** para garantir segurança de tipos e melhor manutenção do código. O design da interface utiliza o **Material UI (MUI)** e **styled-components**, proporcionando uma experiência visual consistente e personalizável. A comunicação com o backend é feita por meio de **Axios**, enquanto o gerenciamento de estado e dados assíncronos é realizado com **React Query**, garantindo eficiência e reatividade nas atualizações.

O projeto também integra **Firebase**, utilizado para autenticação e armazenamento de dados, além de bibliotecas auxiliares como **react-toastify** (para notificações), **react-router-dom** (para navegação entre páginas) e **swiper** (para componentes interativos e carrosséis).

A estrutura do projeto segue uma organização modular, dividida em:

- **Pages:** Cada página representa uma área do portal (ex: LoginPage, ChallengeListPage, ChallengeDetailPage).
- **Components:** Elementos reutilizáveis da interface, como botões, formulários e modais.
- **Hooks:** Funções personalizadas em React para lógica de negócio reutilizável.
- **Services:** Camada responsável pelas integrações com APIs e Firebase.
- **Context e Query Clients:** Controle global de estado e cache de dados.

---

## Tecnologias Utilizadas

- **Linguagem:** Typescript
- **Framework:** React
- **Autenticação:** Firebase Auth (ReCaptcha)

---

## Instalação e Configuração

### Pré-requisitos:

- Node.js 22+

### Instalação:

```bash
git clone git@bitbucket.org:going2-mobile/sgb-reality-frontend.git
cd sgb-reality-frontend
npm install
```

### Configuração do `.env`:

```
VITE_PAGE_TITLE=
VITE_FAVICON_URL=

VITE_API_URL=

VITE_FIREBASE_KEY=

VITE_RESALE_API_URL=
VITE_RESALE_API_USER=
VITE_RESALE_API_PASSWORD=

VITE_REALITY_ID=
VITE_HELP_PHONENUMBER=

SENTRY_AUTH_TOKEN=
SENTRY_ORG=
SENTRY_PROJECT=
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
  - id: Install dependencies
    name: node:lts
    entrypoint: npm
    args: ['install']
    automapSubstitutions: true

  - id: Build website
    name: node:lts
    entrypoint: npm
    args: ['run', 'build:$_ENVIRONMENT']
    automapSubstitutions: true

  - id: Deploy to Firebase Hosting
    name: node:lts
    script: |
      npm install -g firebase-tools
      firebase deploy \
      --project=$PROJECT_ID \
      --only=functions,hosting:$_FIREBASE_HOSTING_TARGET \
      --config=firebase.json
    automapSubstitutions: true

timeout: 900s

options:
  logging: CLOUD_LOGGING_ONLY
  dynamicSubstitutions: true
  machineType: E2_HIGHCPU_8
```

---

## Referências

- [Documentação React](https://react.dev/learn)
- [Documentação Vite](https://vite.dev/guide/)

---