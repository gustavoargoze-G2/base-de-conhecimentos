# Documentação Técnica - Saint Gobain Realities Cursos

Responsável: Leonardo Coelho Ruas

## Introdução

O sistema desenvolvido é um portal educacional voltado para participantes de um reality show, permitindo que eles acessem aulas dos cursos disponíveis e realizem provas para avaliar seu aprendizado. A plataforma foi projetada para oferecer uma experiência interativa e intuitiva, combinando conteúdo educativo com mecanismos de acompanhamento de desempenho e progresso individual.

---

## Links

Git:   [https://bitbucket.org/going2-mobile/sgb-reality-cursos/src/](mailto:git@bitbucket.org)
Url: [https://cursos.pedreirotopbrasil.com.br/wp-login.php?redirect_to=https%3A%2F%2Fcursos.pedreirotopbrasil.com.br%2Fwp-admin%2F&reauth=1](https://portal.pedreirotopbrasil.com.br/sign-in)

---

## Tecnologias Utilizadas

- **Linguagem:** PhP
- **Framework:** Wordpress
- **Plugins Wordpress:**
    - **Kadence Blocks 3.5.12**
    - **LearnDash LMS 4.20.0.2**
    - LearnDash LMS - Certificate Builder 1.1.3.1
    - Pedreiro Top Rotas 1.0.0
    - Starter Templates by Kadence WP 2.1.6
    - Wordfence Security 8.0.5
    - WP 2FA - Two-factor authentication for WordPress 2.8.0

---

## Instalação e Configuração

### Pré-requisitos:

- PhP 8.2+
- MariaDB 11.8+

### Configuração do `.env`:

```
DB_NAME=
DB_USER=
DB_PASSWORD=
DB_HOST=
DB_CHARSET=
DB_COLLATE=

AUTH_KEY=
SECURE_AUTH_KEY=
LOGGED_IN_KEY=
NONCE_KEY=
AUTH_SALT=
SECURE_AUTH_SALT=
LOGGED_IN_SALT=
NONCE_SALT=

WP_DEBUG=
WP_DEBUG_LOG=
WP_DEBUG_DISPLAY=
```

---

## Deployment

Feito manualmente através de conexão SSH na hostinger:

1. Conexão com a Hostinger via SSH

O primeiro passo consiste em acessar o servidor da Hostinger utilizando o protocolo SSH (Secure Shell). Essa conexão permite o controle remoto do ambiente de hospedagem, possibilitando a execução de comandos diretamente no terminal do servidor. Utiliza-se um cliente SSH (como o terminal do próprio sistema operacional ou ferramentas como o PuTTY) com as credenciais fornecidas pela Hostinger.

1. Atualização do código através do repositório (git pull)

Após o acesso via SSH, o próximo passo é atualizar o código do site WordPress executando um git pull dentro do diretório do projeto. Esse comando sincroniza os arquivos locais do servidor com a versão mais recente do repositório remoto. Assim, quaisquer modificações realizadas no código são automaticamente aplicadas no ambiente hospedado na Hostinger.

---

## Referências

- [Documentação Wordpress](https://wordpress.org/documentation/)
- [Documentação Hostinger](https://www.hostinger.com/br/tutoriais/)

---