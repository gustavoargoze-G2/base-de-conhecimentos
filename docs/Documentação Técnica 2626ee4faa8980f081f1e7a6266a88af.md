# Documentação Técnica

Responsável: Vinícius Basílio

## 📝 Introdução

O SOS Mata Atlântica Extranet —

---

## 🎯 Objetivo do Projeto

O objetivo é —

---

## 🔗 Links

Bitbucket: [`https://bitbucket.org/going2-mobile/extranet/src/main/`](https://bitbucket.org/going2-mobile/extranet/src/main/)

Cloud: [`https://plesk.sosma.org.br`](https://plesk.sosma.org.br/)
URL Produção: [`extranet.sosma.org.br`](http://extranet.sosma.org.br/)

URL Homologação: [`homologaextranet.sosma.org.br`](http://homologaextranet.sosma.org.br/)

Plesk: [https://plesk.sosma.org.br:8443/smb/web/view](https://plesk.sosma.org.br:8443/smb/web/view)

---

## 🏗 Arquitetura do Sistema

- **Tecnologias:** PHP.
- **Banco de Dados:** MySQL.

---

## 🚀 Tecnologias Utilizadas

- **Linguagem:** PHP
- **Framework Backend:** N/A
- **Banco de Dados:** MySQL
- **ORM:** Não utiliza ORM, utilizado MySQL Query (Usado MD5 para Hash)
- **Autenticação:** Autenticação baseada em sessões PHP nativas
- **Gerenciamento de Estado:** Sessões PHP nativas
- **Hospedagem:** Plesk

---

## 🛠 Instalação e Configuração

### ✅ Pré-requisitos:

- PHP 5.6
- MySQL instalado (caso não utilize Docker)

### 📦 Instalação:

```bash
git clone https://viniciusbasilio@bitbucket.org/going2-mobile/extranet.git
```

---

### 📦 Importação de Banco de dados de Produção para Homologação

Quando houver a necessidade de criar um novo banco de homologação a partir da produção, deve-se rodar a seguente query abaixo para atualizar os usuários com um domínio de homologação, isso evita que o sistema enviei emails para os usuários.

```bash
UPDATE usuarios
SET usuarios_email = REPLACE(usuarios_email, '@sosma.org.br', '@sosmahomolog.org.br')
WHERE usuarios_email LIKE '%@sosma.org.br';
```

Ao fazer a importação do dump de produção para homologação deve-se alterar a tabela `config_ws` a query abaixo, essa query vai alterar os endpoints da api do sistema Protheus de produção para o ambiente de Homologação 

```sql
UPDATE config_ws SET config_valor = 'http://fundacaosos168362.protheus.cloudtotvs.com.br:1806/ws01/SOSWSCTTCONS.apw?WSDL' WHERE config_nome = 'link_ccusto';
UPDATE config_ws SET config_valor = 'http://fundacaosos168362.protheus.cloudtotvs.com.br:1806/ws01/SOSWSCTRC.apw?WSDL' WHERE config_nome = 'link_contasareceber';
UPDATE config_ws SET config_valor = 'http://fundacaosos168362.protheus.cloudtotvs.com.br:1806/ws01/SOSWSCTPG.apw?WSDL' WHERE config_nome = 'link_contasapagar';
UPDATE config_ws SET config_valor = 'http://fundacaosos168362.protheus.cloudtotvs.com.br:1806/ws01/SOSWSFORCONS.apw?WSDL' WHERE config_nome = 'link_fornecedor';
UPDATE config_ws SET config_valor = 'http://fundacaosos168362.protheus.cloudtotvs.com.br:1806/ws01/SOSWSFORCONS.apw?WSDL' WHERE config_nome = 'link_pesquisar';
UPDATE config_ws SET config_valor = 'http://fundacaosos168362.protheus.cloudtotvs.com.br:1806/ws01/SOSWSPNOTA.apw?WSDL' WHERE config_nome = 'link_prenota';
UPDATE config_ws SET config_valor = 'http://fundacaosos168362.protheus.cloudtotvs.com.br:1806/ws01/SOSWSCLICONS.apw?WSDL' WHERE config_nome = 'link_clientes';
UPDATE config_ws SET config_valor = 'http://fundacaosos168362.protheus.cloudtotvs.com.br:1806/ws01/SOSWSCTTCONS.apw?WSDL' WHERE config_nome = 'link_financiador';
```

## 📏 Padrões e Convenções

- **Commits:** Conventional Commits (`feat:`, `fix:`, `chore:`)
- **Branches:** Git Flow (`main`, `develop`, `feature/*`, `hotfix/*`)

---

## 🚀 Deployment

Ao acessar o Plesk ([vide acessos)](Acessos%202626ee4faa8980979773fab33985ba78.md), vá em

```jsx

```

---

## 📚 Referências

[Documentação SOS Mata Atlântica](https://www.notion.so/Documenta-o-SOS-Mata-Atl-ntica-92370e0b406744baba9369e6c747bb8f?pvs=21)

---