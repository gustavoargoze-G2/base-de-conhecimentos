# Guia de Padronização de Desenvolvimento

Responsável: Jonathan Rodrigues

Este guia documenta as **melhores práticas e padrões** adotados em nossos projetos para garantir **consistência, legibilidade e eficiência** no desenvolvimento de software.

O objetivo é facilitar a colaboração entre equipes e assegurar que nosso código seja escalável, manutenível e confiável.

---

---

## 📌 Introdução

A **padronização** no desenvolvimento de software visa garantir **qualidade, eficiência e colaboração** entre os times. Seguir um padrão bem definido evita retrabalho, melhora a escalabilidade dos sistemas e torna o código mais compreensível para qualquer desenvolvedor.

Abaixo, explicamos a importância da padronização em três aspectos principais: **código, arquitetura e desenvolvimento de sistemas**.

---

## 🎯 Importância da Padronização

### 💻 Importância da Padronização de Código

Manter um código padronizado traz diversas vantagens:

✅ **Legibilidade**: Facilita a leitura e compreensão por qualquer desenvolvedor.

✅ **Depuração rápida**: Um código organizado facilita a identificação e correção de bugs.

✅ **Consistência**: Reduz conflitos de estilo e melhora a colaboração entre times.

📌 **Boas práticas sugeridas:**

- Utilize **nomes descritivos** para variáveis e funções.

- Prefira **constantes e enums** a valores mágicos no código.

- Mantenha a **indentação e formatação consistentes** (ex: Prettier, ESLint).

---

### 🏗️ Importância da Arquitetura de Sistemas

A arquitetura define **como os componentes do software se comunicam** e se estruturam.

🏆 **Benefícios de uma boa arquitetura:**

- **Escalabilidade**: Permite expansão sem comprometer a performance.

- **Facilidade de manutenção**: Código modular torna atualizações mais simples.

- **Performance**: Organização eficiente reduz desperdício de recursos.

🔎 **Padrões recomendados:**

✔ Use **Clean Architecture** para modularizar responsabilidades.

✔ Adote **Injeção de Dependência** para desacoplar componentes.

✔ Separe **domínio, aplicação e infraestrutura**.

---

### 🛠️ Importância do Desenvolvimento de Sistemas

Desde a concepção até a entrega do software, boas práticas garantem **qualidade e longevidade** do projeto.

📍 **Por que seguir boas práticas de desenvolvimento?**

- **Evita retrabalho** e problemas técnicos futuros.

- **Reduz custos** com manutenção e suporte.

- **Melhora a adaptabilidade** do software a novos requisitos.

🚀 **Diretrizes sugeridas:**

- Priorize **desenvolvimento iterativo** com entregas contínuas.

- **Automatize testes** para garantir qualidade.

- Utilize **ferramentas de CI/CD** para otimizar deploys.

---

## 📜 Princípios de Padronização no Mercado de Software

### 🔥 DRY (*Don’t Repeat Yourself*)

Evite **duplicação de código**. Centralize lógicas em **funções reutilizáveis**.

📌 **Exemplo de código incorreto:**

```jsx
// Código duplicadofunction calcularPrecoComDesconto(preco) {
  return preco - (preco * 0.10);}
function calcularPrecoComTaxa(preco) {
  return preco + (preco * 0.15);}
```

📌 **Solução melhor:**

```jsx
function calcularPreco(preco, percentual) {
  return preco + (preco * percentual);}
```

---

### 🎯 KISS (*Keep It Simple, Stupid*)

Mantenha o código simples e direto. **Evite abstrações desnecessárias**.

✔ Código curto e fácil de entender é **mais eficiente e menos propenso a erros**.

---

### 🚀 YAGNI (*You Aren’t Gonna Need It*)

📌 **Não implemente funcionalidades antes da hora!**

Apenas adicione código **quando houver real necessidade**.

❌ **Errado:**

```jsx
function configurarModoAvancado() {
  // Ainda não precisamos desse recurso...}
```

✔ **Certo:**

```jsx
// Adicione apenas quando for necessário!
```

---

## 🔀 Convenção de Utilização do Git

### 📂 Estrutura de Branches

📌 **Padrão de nomenclatura:**

- **feat/[itemId]** - Nova funcionalidade.
- **bugfix/[itemId]** - Correção de bug.
- **hotfix/[itemId]** - Correção urgente em produção.
- **chore/[itemId]** - Ajustes menores ou refatorações.
- **doc/[itemId]** - Atualização de documentação.

📌 **Exemplo de commit bem escrito:**

```bash
git commit -m "feat/123 - Adiciona suporte a múltiplos idiomas na plataforma"
```

---

## ⚙️ Padronização de Configuração do `.gitconfig`

📌 **Exemplo de `.gitconfig` padronizado:**

```markdown
[user]    email = seu-email@empresa.com    name = Seu Nome[alias]    s = !git status -s    c = !git add --all && git commit -m    l = !git log --pretty=format:'%h %s - %cn, %cr'
```

---

## 📡 Padrão dos Controladores (*Controller*)

📌 **Boas práticas em Controllers no NestJS:**

```tsx
@ApiOperation({
  summary: 'Descrição breve da funcionalidade',
})
@ApiOkResponse({ status: 200, description: 'Resposta bem-sucedida' })
@ApiOkResponse({ status: 400, description: 'Bad Request' })
@ApiOkResponse({ status: 500, description: 'Internal Server Error' })

@Post('/listUser')
async listUser(...) { /* lógica de criação */ }

@Get('/getUser')
async getUser(...) { /* lógica de leitura */ }

@Put('/putUser')
async putUser(...) { /* lógica de atualização */ }

@Delete('/deleteUser')
async deleteUser(...) { /* lógica de exclusão */ }
```

✔ **Endpoints bem nomeados** aumentam a clareza.

✔ **Documentação via Swagger** melhora a usabilidade da API.

---

## 🎯 Conclusão

A adoção desses padrões assegura um ambiente de desenvolvimento **coeso, organizado e produtivo**.

✅ **Mantenha a documentação atualizada**

✅ **Siga as boas práticas**

✅ **Colabore com melhorias contínuas**

🚀 **Juntos, construímos software de alto nível!** 🚀

---