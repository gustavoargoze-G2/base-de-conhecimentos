# Documentação Técnica - Saint Gobain - Wordpress - Mestre Drywall e Pedreiro Top

Responsável: Bruno Donvito

## Introdução

O sistema desenvolvido é relacionado a  página de comunicação sobre os realities Pedreiro Top e Mestre do Drywall

---

## **FICHA TÉCNICA – MESTRE DO DRYWALL PLACO**

Domínio: https://mestredodrywallplaco.com.br

Hospedagem: Hostinger

Provedor DNS: Google Domains

Proprietário WHOIS: Saint-Gobain do Brasil Produtos Industriais

Contato técnico: technical@nameshield.net

Criação: 18/04/2024 | Expiração: 18/04/2026

Nameservers: ns-cloud-c1 a ns-cloud-c4.googledomains.com

---

## **1. Acesso e Infraestrutura**

- Instalação e Configuração
- Painel admin: https://mestredodrywallplaco.com.br/wp-admin/
- WordPress 6.8.3 | PHP 8.1.27
- Banco MySQL (versão a confirmar)
- Prefixo: wp_
- Charset: utf8
- Collate: vazio
- FS_METHOD: direct
- WP_DEBUG: false
- E-mails hospedados: a confirmar
- CDN/Cloudflare: não

---

## **2. Plugins Ativos**

- Advanced Custom Fields 6.6.0 – Campos personalizados
- All-In-One Security (AIOS) 5.4.3 – Segurança
- All-In-One WP Migration 7.100 – Backup e migração
- Copy & Delete Posts 1.5.0 – Duplicar posts
- Elementor 3.23.2 – Construtor visual
- PRO Elements 3.13.2 – Extensão Elementor
- GTM4WP 1.22.1 – Google Tag Manager
- SSL Insecure Content Fixer 2.7.2 – Corrige HTTPS
- WP Activity Log 5.1.5 – Auditoria

## **3. Usuários**

alexandre.estevam@going2.com.br – Administrador

ericalexandervitor@gmail.com – Administrador

felipe.eiji@going2.com.br – Administrador

## **4. Banco de Dados**

DB_NAME: drywall_prod

DB_USER: drywall_prod

DB_HOST: localhost

table_prefix: wp_

DB_CHARSET: utf8

DB_COLLATE: vazio

FS_METHOD: direct

WP_DEBUG: false

## **5. Observações Técnicas**

- Site leve, sem cache ativo.
- Baseado em Elementor + PRO Elements.
- Backup via All-In-One WP Migration.
- DNS controlado pela Saint-Gobain.
- PHP 8.1.27 funcional, mas ideal atualizar para 8.2.

## **FICHA TÉCNICA – PEDREIRO TOP BRASIL**

Domínio: https://pedreirotopbrasil.com.br

Hospedagem: Hostinger

Provedor DNS: Google Domains

Proprietário WHOIS: Saint-Gobain do Brasil

Contato técnico: technical@nameshield.net

Criação: 11/09/2023 | Expiração: 11/09/2026

Nameservers: ns-cloud-d1 a ns-cloud-d4.googledomains.com

## **1. Acesso e Infraestrutura**

- Painel admin: https://pedreirotopbrasil.com.br/topadm
- WordPress 6.8.3 | PHP 8.1.33
- Banco MySQL (versão a confirmar)
- Prefixo: wp_
- Charset: utf8
- Collate: vazio
- FS_METHOD: direct
- WP_DEBUG: false
- WP_CACHE: true
- WP_AUTO_UPDATE_CORE: minor
- WP_HOME e WP_SITEURL definidos (HTTP – ajustar para HTTPS)
- E-mails hospedados: a confirmar
- CDN/Cloudflare: não

## **2. Plugins Ativos**

- Advanced Custom Fields 6.6.0 – Campos personalizados
- All-In-One Security (AIOS) 5.4.3 – Segurança
- All-In-One WP Migration 7.100 – Backup e migração
- Better Search Replace 1.4.0 – Substituição de URLs
- Click to Chat 4.0.24 – WhatsApp
- Copy & Delete Posts 1.5.0 – Duplicar posts
- Elementor 3.23.4 – Construtor visual
- PRO Elements 3.13.2 – Extensão Elementor
- GTM4WP 1.22.1 – Google Tag Manager
- Hostinger Integração Fácil 1.0.2 – Integração painel
- Hostinger Tools 3.0.53 – Ferramentas Hostinger
- AI Hostinger 2.0.34 – IA Hostinger
- jQuery Updater 3.7.1.3 – Atualiza jQuery
- LiteSpeed Cache 5.7.0.1 – Cache e performance
- Search Regex 3.0.12 – Busca e substituição
- SSL Insecure Content Fixer 2.7.2 – Corrige HTTPS
- WP Activity Log 5.5.1 – Auditoria

## **3. Usuários**

alexandro.monteiro@going2.com.br – Administrador

amanda.ferraz.silva@saint-gobain.com – Assinante

ericalexandervitor@gmail.com – Administrador

going2admin@going2.com.br – Administrador

guilherme.antonio@going2.com.br – Administrador

## **4. Banco de Dados**

DB_NAME: u930269085_0R7Z4

DB_USER: u930269085_XJooA

DB_HOST: 127.0.0.1

table_prefix: wp_

DB_CHARSET: utf8

DB_COLLATE: vazio

FS_METHOD: direct

WP_DEBUG: false

WP_CACHE: true

WP_AUTO_UPDATE_CORE: minor

WP_HOME/SITEURL: http://pedreirotopbrasil.com.br

## **5. Observações Técnicas**

- Site com cache ativo (LiteSpeed Cache).
- Estrutura Elementor + PRO Elements.
- DNS sob gestão Saint-Gobain (Google Domains).
- Plugins nativos da Hostinger ativos.
- PHP 8.1.33 – funcional, mas recomendado atualizar para 8.2.
- URLs configuradas em HTTP – ajustar para HTTPS.

---

## Referências

- [Documentação Wordpress](https://wordpress.org/documentation/)

---