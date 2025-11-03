# Escala Padrão de Criticidade de Bug

Responsável: Jonathan Rodrigues

Este documento tem como objetivo padronizar a avaliação da severidade dos bugs identificados no sistema, ajudando **Product Owners (POs)** e **Quality Assurance (QAs)** a definirem a criticidade de cada problema de maneira objetiva.

## 🔥 1. Escala Padrão de Severidade de Bugs

A classificação da severidade de um bug é baseada no impacto que ele causa no sistema e no usuário final.

| Severidade | Descrição | Exemplo |
| --- | --- | --- |
| **Crítico (Critical / Blocker)** | O sistema não funciona ou há um erro que impede completamente seu uso. | Aplicação crashando ao iniciar; falha de segurança grave expondo dados sensíveis. |
| **Alto (High / Major)** | Função essencial apresenta erro, comprometendo o uso normal do sistema. | O checkout de um e-commerce não finaliza compras; login de usuário falha para todos os clientes. |
| **Médio (Medium)** | Função importante apresenta erro, mas há uma alternativa para contornar o problema. | Um botão essencial do sistema não funciona, mas a funcionalidade pode ser acessada por outro caminho. |
| **Baixo (Low / Minor)** | Pequenos erros que não afetam diretamente o funcionamento, mas impactam a experiência do usuário. | Erro de digitação em uma mensagem; desalinhamento visual em um componente. |
| **Cosmético (Trivial)** | Problema estético sem impacto funcional. | Ícone desalinhado; cor errada em um botão que não interfere na usabilidade. |

## 🏗 2. Escala ITIL (Severidade vs. Impacto)

A **ITIL (Information Technology Infrastructure Library)** propõe uma matriz para classificar os bugs considerando dois fatores:

- **Impacto**: O quão grave é o problema para o negócio ou usuário.
- **Urgência**: A velocidade com que o problema precisa ser resolvido.

### 🔍 Matriz de Severidade

| Impacto → | **Baixo** | **Médio** | **Alto** |
| --- | --- | --- | --- |
| **Baixa Urgência** | P4 - Baixa | P3 - Média | P2 - Alta |
| **Média Urgência** | P3 - Média | P2 - Alta | P1 - Crítica |
| **Alta Urgência** | P2 - Alta | P1 - Crítica | P1 - Bloqueante |
|  |  |  |  |

### 📊 Como Utilizar?

- **Baixo Impacto:** Problemas que afetam poucos usuários ou funções não essenciais.
- **Médio Impacto:** Problemas que afetam funções importantes, mas que possuem alternativas.
- **Alto Impacto:** Problemas que impactam diretamente o funcionamento do sistema ou do negócio.
- **Baixa Urgência:** Pode ser resolvido em um ciclo de manutenção normal.
- **Média Urgência:** Deve ser priorizado na próxima sprint.
- **Alta Urgência:** Precisa de uma correção imediata, podendo demandar um **hotfix**.

---

## 🎯 Conclusão

Utilize essa escala para definir a prioridade de correção dos bugs de forma objetiva, garantindo que a equipe de desenvolvimento resolva os problemas de maneira eficiente e alinhada com o impacto no negócio.