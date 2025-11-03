# Documentação Técnica

Responsável: Jonathan Rodrigues

## 📝 Introdução

Lista de repositorios e sistemas do PTS: [https://docs.google.com/spreadsheets/d/1kZBNA1co7J0zJvyriz1fYdd1d0L65YiQU1NNlF54KPU/edit?gid=0#gid=0](https://docs.google.com/spreadsheets/d/1kZBNA1co7J0zJvyriz1fYdd1d0L65YiQU1NNlF54KPU/edit?gid=0#gid=0)

---

## 🎯 Objetivo do Projeto

---

## 🔗 Links

GIt:

Cloud:
Url Prod: [https://www.parquetecsorocaba.com.br](https://www.parquetecsorocaba.com.br/)

---

## 🏗 Arquitetura do Sistema

---

## 🚀 Tecnologias Utilizadas

---

## 🛠 Instalação e Configuração

### ✅ Pré-requisitos:

### 📦 Instalação:

### ⚙️ Configuração do `.env`:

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

```

### **🚀 Deploy no Docker**

```bash

```

📌 **Hospedagem recomendada:** 

---

## 🛠 Manutenção e Suporte

---

## 📚 Referências

Inclua links úteis e documentação relevante.

- Documentação NestJS
- [TypeORM](https://typeorm.io/)
- [JWT](https://jwt.io/)

---

### 🎯 Conclusão

Seguir essa estrutura garante que sua documentação seja **completa, clara e útil para qualquer desenvolvedor** que precise entender ou contribuir com o projeto.

[https://docs.google.com/spreadsheets/d/1kZBNA1co7J0zJvyriz1fYdd1d0L65YiQU1NNlF54KPU/edit?gid=0#gid=0](https://docs.google.com/spreadsheets/d/1kZBNA1co7J0zJvyriz1fYdd1d0L65YiQU1NNlF54KPU/edit?gid=0#gid=0)

**Documentação da Implementação do JSON Local**

```markdown
# Documentação da Implementação do JSON Local

## Visão Geral

Este documento descreve a modificação realizada para substituir as chamadas de API pelo uso de dados estáticos em JSON local. A alteração foi implementada para permitir que a aplicação funcione sem depender de chamadas a um backend, utilizando um arquivo JSON estático para alimentar os dados das empresas.

## Arquivos Modificados

1. `/src/pages/Empresas/index.jsx` - Listagem de empresas
2. `/src/pages/Empresa/index.jsx` - Página de detalhes de uma empresa específica

## Alterações Detalhadas

### 1. Listagem de Empresas (`/src/pages/Empresas/index.jsx`)

O componente `Empresas` foi modificado para usar dados do arquivo JSON local (`empresas.json`) em vez de fazer chamadas à API. As principais alterações incluem:

- Importação do arquivo JSON local:
  ```javascript
  import * as DataEmpresas from '../Empresas/empresas.json';
  ```

- Substituição da chamada de API para obter filtros:
  ```javascript
  const { data: filtros } = useQuery([`empresas/filtro`], async () => {
    // Creating filter data from the JSON
    const conexoes = [...new Set(DataEmpresas.data.flatMap(empresa => 
      empresa.conexoes.map(conexao => ({ id: conexao.id, tipo: conexao.tipo }))
    ))].reduce((acc, current) => {
      if (!acc.find(item => item.id === current.id)) {
        acc.push(current);
      }
      return acc;
    }, []);

    const areas = [...new Set(DataEmpresas.data.map(empresa => empresa.areaAtuacao))]
      .map((area, index) => ({ id: index + 1, area }));

    // For competencias, since it's not in the JSON, we'll provide an empty array
    const competencias = [];

    return { conexoes, areas, competencias };
  }, {
    initialData: {
      conexoes: [],
      areas: [],
      competencias: []
    }
  });
  ```

- Substituição da função `fetchEmpresas` para realizar filtragem local dos dados:
  ```javascript
  const fetchEmpresas = async ({ pageParam = 0 }) => {
    // Filter the data from DataEmpresas.json based on the filters
    let filteredData = [...DataEmpresas.data];

    if (filtro) {
      const searchTerm = filtro.toLowerCase();
      filteredData = filteredData.filter(empresa => 
        empresa.nome.toLowerCase().includes(searchTerm) || 
        empresa.nomeFantasia.toLowerCase().includes(searchTerm) ||
        empresa.descricao.toLowerCase().includes(searchTerm)
      );
    }

    if (competencia) {
      // Note: This would need to be implemented if competencias were in the JSON
    }

    if (checked.length > 0) {
      filteredData = filteredData.filter(empresa => 
        empresa.conexoes.some(conexao => checked.includes(String(conexao.id)))
      );
    }

    if (area) {
      filteredData = filteredData.filter(empresa => 
        empresa.areaAtuacao.includes(area.area)
      );
    }

    // Implement pagination similar to API
    const PAGE_SIZE = 10;
    const startIndex = pageParam * PAGE_SIZE;
    const endIndex = startIndex + PAGE_SIZE;
    const paginatedData = filteredData.slice(startIndex, endIndex);
    
    return {
      data: paginatedData,
      current_page: pageParam,
      last_page: Math.ceil(filteredData.length / PAGE_SIZE) - 1,
      total: filteredData.length,
    };
  };
  ```

### 2. Página de Detalhes da Empresa (`/src/pages/Empresa/index.jsx`)

O componente `Empresa` foi modificado para buscar os detalhes da empresa diretamente do JSON local:

```javascript
import * as DataEmpresas from '../Empresas/empresas.json';

// ...

// Use local JSON data instead of API fetch
const { data: empresa, isSuccess } = useQuery([`empresa/${id}`], async () => {
  // Find the company in the local JSON data
  const foundEmpresa = DataEmpresas.data.find(company => company.id === id);
  
  // If company is found, return it, otherwise return null
  if (foundEmpresa) {
    return foundEmpresa;
  } else {
    console.error(`Empresa com ID ${id} não encontrada no JSON local`);
    return null;
  }
});
```

### 3. Componentes de Exibição dos Detalhes da Empresa

Os componentes `OutrasInformacoes` e `Mobile` foram adaptados para trabalhar com a estrutura do JSON local, exibindo apenas os campos disponíveis (site, areaAtuacao e conexoes).

## Estrutura do JSON

O arquivo JSON (`empresas.json`) utilizado segue a seguinte estrutura:

```json
{
  "data": [
    {
      "id": "string",
      "nome": "string",
      "nomeFantasia": "string",
      "logotipo": "string (URL)",
      "descricao": "string",
      "site": "string (URL)",
      "conexoes": [
        {
          "id": number,
          "tipo": "string"
        }
      ],
      "areaAtuacao": "string"
    }
  ]
}
```

## Como Atualizar os Dados

Para atualizar os dados das empresas, edite o arquivo `/src/pages/Empresas/empresas.json`. Certifique-se de manter a mesma estrutura para que os componentes continuem funcionando corretamente.

## Considerações

1. A implementação mantém a mesma interface de usuário e funcionalidades que a versão que utilizava a API.
2. A paginação é realizada no lado do cliente, simulando o comportamento da API.
3. Os filtros de busca, área de atuação e tipo de conexão são gerados dinamicamente a partir dos dados do JSON.
4. O campo "competencias" foi mantido na interface, mas não realiza filtragem, pois essa informação não está presente no JSON atual.

## Como Voltar para Usar a API

Se for necessário voltar a utilizar a API em vez do JSON local, reverta as alterações nos arquivos mencionados acima, substituindo as referências ao `DataEmpresas.json` pelas chamadas originais à API.
```

A documentação acima já foi revertida. Como não possuíamos acesso ao back-end antes, ela foi utilizada de forma temporária para que algumas listagens fossem feitas. Agora, já retornamos a integração com a API e ajustamos o que havia sido feito nos filtros.