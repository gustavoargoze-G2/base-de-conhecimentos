# BoilerPlate - Going2

Responsável: Jonathan Rodrigues

O **boilerplate** é um ponto de partida padronizado que concentra as melhores práticas, configurações e estruturas essenciais para o desenvolvimento de projetos dentro da empresa. Ele não é apenas um “atalho de código”, mas sim uma base sólida que garante **consistência, qualidade e produtividade** em toda a organização.

Ao utilizar um boilerplate:

- **Padronização:** todos os projetos seguem os mesmos padrões de arquitetura, organização de pastas, estilo de código e boas práticas, facilitando a manutenção e a colaboração entre times.
- **Velocidade:** novos projetos podem ser iniciados rapidamente, sem necessidade de configurar do zero ferramentas de lint, testes, autenticação, logs, CI/CD, entre outros.
- **Qualidade:** por já incluir validações, integrações e regras previamente aprovadas, reduzimos a chance de erros comuns e aumentamos a confiabilidade do sistema.
- **Escalabilidade:** o boilerplate é pensado para sustentar projetos de diferentes tamanhos, garantindo que a base inicial seja flexível para crescer junto com as demandas do negócio.
- **Onboarding ágil:** novos desenvolvedores conseguem entender e contribuir com maior rapidez, já que encontram uma estrutura conhecida e documentada.

Em resumo, o boilerplate é uma peça estratégica que **alinha tecnologia e negócio**, assegurando que cada projeto comece com uma fundação robusta, eficiente e em conformidade com os padrões da empresa.

## BoilerPlate BackEnd

[Boilerplate Git](https://bitbucket.org/going2-mobile/boilerplate-backend/src/main/)
API backend para gestão de usuários, autenticação, permissões e envio de e-mails, construída com NestJS, TypeORM, PostgreSQL e CASL.

---

---

# **Padrões e Convenções**

- **Linguagem:** TypeScript
- **Framework:** NestJS
- **ORM:** TypeORM
- **Validação:** class-validator
- **Autenticação:** JWT (Bearer Token)
- **Documentação:** Swagger (OpenAPI)
- **Lint/Format:** Biome, Prettier, ESLint (Airbnb)
- **Commits:** Conventional Commits (`feat:`, `fix:`, `chore:`, etc.)

### **Estrutura de Pastas**

`src/
  auth/           # Autenticação e login
  users/          # Usuários, DTOs, entidades, repositórios
  code-validations/ # Validação de códigos (ex: e-mail)
  mailer/         # Envio de e-mails
  common/         # Utilitários, enums, helpers
  casl/           # Controle de permissões (CASL)
  database/       # Configuração do banco
  jwt/            # Estratégias e decorators JWT`

### **Convenções de Código**

- Use `PascalCase` para classes e entidades.
- Use `camelCase` para variáveis e métodos.
- DTOs terminam com `Dto` (ex: `CreateUserDto`).
- Controllers terminam com `Controller`.
- Services terminam com `Service`.
- Use decorators do NestJS para validação e autenticação.

---

# **Instalação**

`git clone <repo>
cd api-backend
npm install`

---

# **Configuração**

Crie um arquivo `.env` na raiz com as variáveis necessárias:

`POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_DB=erp_igreja
JWT_SECRET=your_jwt_secret
EMAIL_HOST=smtp.example.com
EMAIL_PORT=587
EMAIL_USERNAME=your@email.com
EMAIL_PASSWORD=yourpassword`

---

# **Google OAuth**

1. Crie um Client ID na Google Console: Vá em https://console.cloud.google.com/

Crie um projeto ou selecione um existente

Vá em APIs e serviços > Credenciais

Clique em Criar credencial > ID do cliente OAuth

Tipo de aplicativo: Aplicativo da Web

Adicione o URI de redirecionamento (ex: http://localhost:3000/auth/google/redirect)

Para criar o secretkey, siga as instruções da Google Console ao criar o OAuth Client ID.

---

# **Scripts**

- `npm run start:dev` — inicia em modo desenvolvimento
- `npm run build` — build do projeto
- `npm run test` — executa testes
- `npm run format` — formata o código com Biome
- `npm run lint` — lint do código
- `npm run seed` — roda os seeders (/src/database/run-seeder.ts)

---

# **Padrão de Commits**

- `feat:` Nova funcionalidade
- `fix:` Correção de bug
- `chore:` Tarefas de manutenção
- `docs:` Documentação
- `refactor:` Refatoração de código
- `test:` Testes

Exemplo:

`feat(user): add user registration endpoint`

---

# **Padrão de Rotas**

- Todas as rotas protegidas usam Bearer Token (`Authorization: Bearer <token>`)
- Use o botão "Authorize" no Swagger para autenticar

---

# **Swagger**

Acesse a documentação interativa em:

`http://localhost:3000/api/docs`

---

# **Licença**

Este projeto é privado e não possui licença aberta.

---

# **Documentação Técnica**

Este projeto é uma API backend para um sistema de gestão de igreja, construída com NestJS, TypeORM, PostgreSQL e CASL para permissões. Abaixo você encontrará detalhes técnicos para ajudar qualquer desenvolvedor a entender e contribuir para a base de código.

---

### **Visão Geral da Arquitetura**

- **Framework:** [NestJS](https://nestjs.com/) (modular, injeção de dependência, escalável)
- **Banco de Dados:** PostgreSQL (via TypeORM)
- **Autenticação:** JWT (Bearer Token)
- **Autorização:** CASL (baseada em função e política)
- **Email:** Nodemailer via @nestjs-modules/mailer
- **Validação:** class-validator, class-transformer
- **Docs da API:** Swagger (OpenAPI)

---

### **Principais Pastas & Responsabilidades**

- `src/auth/` — Lógica de autenticação, login, estratégia JWT, Google OAuth
- `src/users/` — Entidade de usuário, DTOs, serviço, controlador, repositório
- `src/code-validations/` — Validação de código para ações do usuário (ex: verificação de e-mail)
- `src/mailer/` — Módulo e configuração de envio de e-mails
- `src/common/` — Utilitários compartilhados, enums, helpers, classes base
- `src/casl/` — Sistema de permissões (CASL), guards, fábrica de habilidades
- `src/database/` — Conexão e provedores do banco de dados
- `src/jwt/` — Decoradores, guards e helpers JWT

---

### **Principais Convenções**

- **DTOs:** Todos os objetos de transferência de dados terminam com `Dto` (ex: `CreateUserDto`).
- **Controllers:** Terminam com `Controller` e são responsáveis pela camada HTTP.
- **Services:** Terminam com `Service` e contêm a lógica de negócio.
- **Repositories:** Repositórios personalizados para consultas e lógica avançadas.
- **Guards:** Usados para autenticação e autorização (ex: `PoliciesGuard`).
- **Decorators:** Decoradores personalizados para rotas públicas, políticas, etc.

---

### **Autenticação & Autorização**

- **JWT:** Todas as rotas protegidas requerem um token Bearer no cabeçalho `Authorization`.
- **CASL:** As permissões são definidas em `casl-ability.factory.ts` e aplicadas via `PoliciesGuard` e decorador `@CheckPolicies`.
- **Swagger:** Use o botão "Authorize" para definir seu JWT para testar endpoints protegidos.

---

### **Variáveis de Ambiente**

Toda a configuração sensível é gerenciada via arquivo `.env`. Exemplo:

`POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_DB=erp_igreja
JWT_SECRET=your_jwt_secret
EMAIL_HOST=smtp.example.com
EMAIL_PORT=587
EMAIL_USERNAME=your@email.com
EMAIL_PASSWORD=yourpassword`

---

### **Configuração do Google OAuth**

1. Acesse https://console.cloud.google.com/
2. Crie ou selecione um projeto
3. Vá para APIs & Serviços > Credenciais
4. Clique em "Criar Credenciais" > ID do Cliente OAuth
5. Tipo de aplicativo: Aplicativo Web
6. Adicione o URI de redirecionamento (ex: `http://localhost:3000/auth/google/redirect`)
7. Use o ID e a chave secreta gerados no seu arquivo `.env`

---

### **Execução & Desenvolvimento**

- `npm run start:dev` — Inicia em modo de desenvolvimento (auto-reload)
- `npm run build` — Compila o projeto
- `npm run test` — Executa os testes
- `npm run format` — Formata o código com Biome
- `npm run lint` — Analisa o código

---

### **Estilo de Commit & Código**

- Use [Commits Convencionais](https://www.conventionalcommits.org/)
- Formate e analise antes de enviar
- Mantenha os controllers enxutos, coloque a lógica nos serviços
- Use DTOs para toda validação de entrada

---

### **Documentação da API**

- Swagger UI: [http://localhost:3000/api/docs](http://localhost:3000/api/docs)
- Todos os endpoints, modelos e fluxos de autenticação estão documentados lá.

---

### **Licença**

Este projeto é privado e não possui uma licença aberta.

---

Para quaisquer dúvidas, consulte os comentários do código, siga a estrutura de pastas e use os scripts e convenções fornecidos. Se você precisar estender o sistema, siga os padrões existentes para módulos, serviços, controllers e DTOs.

---

# **Gerando entidades automaticamente**

Este projeto possui um gerador de entidades no NestJS. O comando cria **controller, service, repository, interface, entity, module e DTOs** de forma padronizada.

### **Como usar**

`pnpm make:entity <EntityName>`

Exemplo:

`pnpm make:entity Product`

### **Estrutura gerada**

Ao rodar o comando acima, será criada a seguinte estrutura dentro de `src/product/`:

`src/product/
  ├── dto/
  │   ├── create-product-dto.ts
  │   └── update-product-dto.ts
  ├── product.controller.ts
  ├── product.service.ts
  ├── product.service.spec.ts
  ├── product.repository.ts
  ├── product.interface.ts
  ├── product.entity.ts
  └── product.module.ts`

## BoilerPlate FrontEnd

[Boilerplate Git](https://bitbucket.org/going2-mobile/boilerplate-backend/src/main/)

# **📦 Requisitos**

- **Node.js** 22+
- **pnpm**

---

# **🔥 Instalação**

Clone o projeto e instale as dependências:

`git clone https://bitbucket.org/going2-mobile/boilerplate-frontend/src/main/
cd boilerplate-frontend
pnpm install`

---

# **🏗️ Rodando em Desenvolvimento**

`pnpm dev`

Acesse: [http://localhost:3000](http://localhost:3000/)

---

# **🎨 Tailwind + shadcn**

- Tailwind V4 já vem configurado.
- shadcn/ui já está no esquema: Adicionar componente:

`pnpm shadcn add <componente>`

- **Componentes genéricos** como `Button`, `Dialog`, `Badge`, `Switch`, `Tabs` e outros ficam em [`components/ui`](https://bitbucket.org/going2-mobile/boilerplate-frontend/src/f33fc8c735ae25b2c398e75c6a75fddd43108605/components/ui), prontos para serem reutilizados no projeto.

---

# **🔌 Orval (API Client)**

O Orval gera o cliente da API, schemas do zod e interfaces a partir do swagger do backend em `/src/gen`.

- Gerar cliente:

`pnpm orval`

- Configuração: `orval.config.ts`

---

# **🧪 Testes com Cypress**

- Abrir UI do Cypress:

`pnpm cypress:open`

---

# **🛠️ Scripts Úteis**

`pnpm dev         *# Rodar local*
pnpm build       *# Build de produção*
pnpm start       *# Rodar build*
pnpm lint        *# Lint*
pnpm test        *# Rodar testes (se configurados no Cypress ou Vitest)*
pnpm orval       *# Regenerar API client*`

---

# **🎨 Cores do Tema (globals.css)**

Todas as variáveis de cor do projeto estão definidas em:

`src/styles/globals.css`

Essas variáveis seguem a paleta **OKLCH** e estão divididas em **modo claro (light)** e **modo escuro (dark)**.

### **📋 O que pedir para o designer**

Você precisa solicitar **11 cores** para cada modo (total 22 cores):

| Variável | Hex (Light) | Hex (Dark) |
| --- | --- | --- |
| Background/Primary | #FFFFFF | #292E36 |
| Background/Secondary | #F3F4F6 | #0E0F12 |
| Content/Primary | #080B12 | #FFFFFF |
| Content/Secondary | #374151 | #9DA2AA |
| Content/Brand | #0670B5 | #588AC4 |
| Content/AlwaysLight | #FFFFFF | #FFFFFF |
| Content/Tertiary | #9CA3AF | #5B6471 |
| Alert/Error | #EB4B5B | #EB4B5B |
| Alert/Success | #119860 | #44CB93 |
| Alert/Information | #2A89EF | #55A1F2 |
| Border/Secondary | #E5E7EB | #373E48 |

💡 **Dica:** Peça ao designer os valores em **hexadecimal** (ex: `#FFFFFF`).

---

### **🔄 Convertendo Hex para OKLCH**

1. Acesse: [https://oklch.com/#0.7,0.1,179,100](https://oklch.com/#0.7,0.1,179,100)
2. Cole o valor **Hex** que o designer passou.
3. Copie o valor OKLCH gerado (exemplo: `oklch(0.967 0.0029 264.54)`).
4. Substitua no `globals.css` na variável correspondente.