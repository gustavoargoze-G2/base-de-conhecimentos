# Documentação Técnica

Responsável: Vinícius Basílio

## Introdução

O SOSMA Portal é o principal portal da organização, aonde eles publicam notícias, recebem doações, disponibilizam compras de mudas de árvores e outros. O objetivo é ser o principal contato entre os interessados em colaborar com a organização e com o planeta

---

## Links

Git:   

Cloud: `https://plesk.sosma.org.br:8443/smb/web/view`
Url Prod: `www.sosma.org.br`

---

## Tecnologias Utilizadas

- **Linguagem:** PHP
- **Framework Backend:** Laravel
- **Banco de Dados:** MySQL
- **ORM:** Eloquent
- **Autenticação:** JWT
- **Hospedagem:** Plesk

---

## Instalação e Configuração

### Pré-requisitos:

- PHP 8.2+
- Node 18+
- MySQL

### Instalação:

```bash
git clone URL
php artisan install
npm run install

php artisan migrate:fresh
php artisan db:seed
```

### Configuração do `.env`:

```
APP_NAME=Laravel
APP_ENV=local
APP_KEY=base64:iKdrUBIkPKRlyA7KaYOLqzeufrLvW217geRKt8VQPas=
APP_DEBUG=true
APP_URL=http://localhost

LOG_CHANNEL=stack
LOG_DEPRECATIONS_CHANNEL=null
LOG_LEVEL=debug

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=sosma_portal
DB_USERNAME=sosma_user
DB_PASSWORD=sosma_pass_2024

BROADCAST_DRIVER=log
CACHE_DRIVER=file
FILESYSTEM_DISK=local
QUEUE_CONNECTION=sync
SESSION_DRIVER=file
SESSION_LIFETIME=120

MEMCACHED_HOST=127.0.0.1

REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379

MAIL_MAILER=smtp
MAIL_HOST=mailpit
MAIL_PORT=1025
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_ENCRYPTION=null
MAIL_FROM_ADDRESS="hello@example.com"
MAIL_FROM_NAME="${APP_NAME}"

AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_DEFAULT_REGION=us-east-1
AWS_BUCKET=
AWS_USE_PATH_STYLE_ENDPOINT=false

PUSHER_APP_ID=
PUSHER_APP_KEY=
PUSHER_APP_SECRET=
PUSHER_HOST=
PUSHER_PORT=443
PUSHER_SCHEME=https
PUSHER_APP_CLUSTER=mt1

VITE_APP_NAME="${APP_NAME}"
VITE_PUSHER_APP_KEY="${PUSHER_APP_KEY}"
VITE_PUSHER_HOST="${PUSHER_HOST}"
VITE_PUSHER_PORT="${PUSHER_PORT}"
VITE_PUSHER_SCHEME="${PUSHER_SCHEME}"
VITE_PUSHER_APP_CLUSTER="${PUSHER_APP_CLUSTER}"

SOSMA_CONTACT_EMAIL=leandro@kinglystudio.com.br
CDN_URL=http://localhost:8088
VITE_APP_URL=http://localhost:8088

MUNDIPAGG_CONTRIBUTION_PUBLIC_KEY=
MUNDIPAGG_CONTRIBUTION_SECRET_KEY=
MUNDIPAGG_SEEDING_PUBLIC_KEY=
MUNDIPAGG_SEEDLING_SECRET_KEY=

DONATION_ATTEMPTS_LIMIT=
SOSMA_BANK_CODE=

DINAMIZE_CLIENT_CODE=
DINAMIZE_USER=
DINAMIZE_PASSWORD=

GOOGLE_RECAPTCHA_V3_SECRET_KEY=
VITE_GOOGLE_RECAPTCHA_V3_PUBLIC_KEY=

EXPORT_LINK_CUSTO=
EXPORT_LINK_CONTASARECEBER=
EXPORT_LINK_CONTASAPAGAR=
EXPORT_LINK_FORNECEDOR=
EXPORT_LINK_PESQUISAR=
EXPORT_LINK_PRENOTA=
EXPORT_LINK_CLIENTES=

KICKBOX_KEY=
```

### Rodando o projeto:

```bash
php artisan serve
npm run dev
```

---

## Como fazer deploy do projeto?

Atualmente, não existe versionamento para este projeto no Plesk, então realizamos o deploy do projeto de forma manual, segue instruções de como realizar:

### 1. Conecte no servidor via SSH

`ssh [portaladmin@172.178.120.145](mailto:portaladmin@172.178.120.145)
Senha: kH3.*SOS&hRbw42@`

### 2. Vire o usuário ‘sosma’

`sudo su sosma`

### 3. Vá para o diretório do projeto

`cd /var/www/sosma.org.br/public_html`

### 4. Atualize o código

`git pull`

### Se mexeu no front (Vue), rode o build

`npm run build`

Pronto! Acesse o site pra garantir que tá tudo certo.

---

## Quebrei o deploy, e agora?

Existe a possibilidade, pela falta de versionamento, do deploy quebrar. Neste momento, o importante é manter a calma e seguir os seguintes passos:

### 1. Acesse o arquivo .env

O arquivo .env fica dentro da raiz do projeto, neste caso o public_html

`sudo nano .env`

### 2. Ative o APP_DEBUG do .env para TRUE

`APP_DEBUG=true`

Este modo possibilita que a gente enxergue os problemas que o portal está enfrentando direto pelo site deles.

### 3. Acesse o Portal

`sosma.org.br`

Você vai abrir a URL de produção e já bater os olhos nos erros, normalmente os erros apresentados pelo portal são erros de permissões, precisando rodar novamente o CHMOD para corrigir.

### 4. Pesquise/corrija o erro

Caso não seja erro de permissão, igual supracitado, precisamos identificar e corrigir o problema da forma mais eficiente possível. Em caso de dúvidas, contate @Vinícius Basílio ou outro desenvolvedor com experiência no projeto.