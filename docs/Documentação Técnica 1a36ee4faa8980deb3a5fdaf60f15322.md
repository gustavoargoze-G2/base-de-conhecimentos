# Documentação Técnica

Responsável: Jonathan Rodrigues

## 📝 Introdução

---

## 🎯 Objetivo do Projeto

---

## 🔗 Links

Git:

Cloud:
Url Prod:

---

## 🏗 Arquitetura do Sistema

---

## 🚀 Tecnologias Utilizadas

---

## 🛠 Instalação e Configuração

### ✅ Pré-requisitos:

- Node 20+
- 

### 📦 Instalação:

### ⚙️ Configuração do `.env`:

### 🏗 Rodando o projeto:

---

## 🗄 Banco de Dados

📌 **Diagrama de Entidades e Relacionamentos (ER)**

![saev-der.png](saev-der.png)

📌 **Exemplo de Tabela (SQL):**

![saev-mer.png](saev-mer.png)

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

---

## Preciso de uma Exportação de Dados apenas para a Três Rios, e agora?

Utilize do código SQL abaixo para que a gente possa pegar os dados e exportar para o cliente e/ou para fazer um relatório dentro da própria base de dados.

```jsx
SELECT 
    meses.mes,
    2025 AS ano,
    COALESCE(alu.ALU_STATUS, 'Não informado') AS status_aluno,
    alu.ALU_NOME AS nome,
    alu.ALU_INEP AS inep,
    
    -- COLUNA "INFREQUÊNCIA" com lógica diferente por período:
    CASE 
        WHEN meses.mes IN (2, 3, 4, 5) THEN 
            -- FEVEREIRO A MAIO: Usa tabela infrequencia
            COALESCE(inf.IFR_FALTA, 0)
        WHEN meses.mes IN (6, 7, 8, 9) THEN 
            -- JUNHO A SETEMBRO: Calcula faltas da tabela frequencias_escolares
            CASE 
                WHEN freq_stats.total_dias IS NOT NULL THEN 
                    freq_stats.total_dias - freq_stats.dias_presente
                ELSE 0
            END
        ELSE 0
    END AS infrequencia,
    
    mun.MUN_NOME AS municipio,
    esc.ESC_NOME AS escola,
    COALESCE(ser.SER_NOME, 'Não informado') AS escolaridade,
    COALESCE(tur.TUR_NOME, 'Não informado') AS turma,
    
    -- Campo adicional para identificar a fonte dos dados
    CASE 
        WHEN meses.mes IN (2, 3, 4, 5) THEN 'Tabela Infrequencia'
        WHEN meses.mes IN (6, 7, 8, 9) THEN 'Tabela Frequencias Escolares'
        ELSE 'Outro'
    END AS fonte_dados

FROM 
    -- CROSS JOIN com todos os meses (fev-set)
    (SELECT 2 AS mes UNION ALL SELECT 3 AS mes UNION ALL SELECT 4 AS mes UNION ALL SELECT 5 AS mes UNION ALL 
     SELECT 6 AS mes UNION ALL SELECT 7 AS mes UNION ALL SELECT 8 AS mes UNION ALL SELECT 9 AS mes) meses
    
    -- Buscar o município de Três Rios
    CROSS JOIN municipio mun
    
    -- Buscar todas as escolas ativas do município
    INNER JOIN escola esc ON esc.ESC_MUN_ID = mun.MUN_ID
    -- Buscar todos os alunos ativos das escolas
    INNER JOIN aluno alu ON alu.ALU_ESC_ID = esc.ESC_ID
    -- Buscar dados da série do aluno
    LEFT JOIN series ser ON ser.SER_ID = alu.ALU_SER_ID
    -- Buscar dados da turma do aluno
    LEFT JOIN turma tur ON tur.TUR_ID = alu.ALU_TUR_ID
    -- Buscar dados de infrequência para fevereiro a maio
    LEFT JOIN infrequencia inf ON inf.IFR_ALU_ID = alu.ALU_ID 
        AND inf.IFR_MES = meses.mes 
        AND inf.IFR_ANO = 2025
        AND meses.mes IN (2, 3, 4, 5)
    -- Buscar dados de frequência para junho a setembro
    LEFT JOIN (
        SELECT 
            fe.studentId,
            MONTH(fe.date) AS mes,
            YEAR(fe.date) AS ano,
            COUNT(*) AS total_dias,
            SUM(CASE WHEN fe.isPresent = 1 THEN 1 ELSE 0 END) AS dias_presente
        FROM frequencias_escolares fe
        WHERE YEAR(fe.date) = 2025
            AND MONTH(fe.date) IN (6, 7, 8, 9)
        GROUP BY fe.studentId, MONTH(fe.date), YEAR(fe.date)
    ) freq_stats ON freq_stats.studentId = alu.ALU_ID 
        AND freq_stats.mes = meses.mes 
        AND freq_stats.ano = 2025
        AND meses.mes IN (6, 7, 8, 9)

WHERE 
    -- Filtrar apenas município de Três Rios
    mun.MUN_NOME = 'Três Rios'
    
    -- Apenas escolas ativas
    AND esc.ESC_ATIVO = 1
    
    -- Apenas alunos ativos
    AND alu.ALU_ATIVO = 1

ORDER BY 
    meses.mes,
    esc.ESC_NOME,
    tur.TUR_NOME,
    alu.ALU_NOME;
```