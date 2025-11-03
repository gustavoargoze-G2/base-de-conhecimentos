# Sprint (Desenvolvimento)

Responsável: Bedenego Junior

## O que é?

O processo de **Desenvolvimento** representa a fase em que as ideias, histórias de usuário e requisitos que foram planejados são efetivamente **transformados em software funcional**.

É neste momento que os desenvolvedores codificam as funcionalidades, os QAs preparam e executam os testes, e todo o time garante que o software atenda aos critérios esperados de qualidade técnica, funcional e de documentação.

## Propósito

Realizar o desenvolvimento de tudo o que foi cuidadosamente planejado e priorizado, transformando requisitos em código com qualidade.

## Entradas Necessárias (Pré-Requisitos)

Antes de qualquer pessoa começar a desenvolver algo, é **obrigatório que algumas condições estejam atendidas**:

- **Histórias refinadas e estimadas** (com clareza do que será feito)
- **Status do card atualizado** (por exemplo: “Pronto para Desenvolvimento”)
- **Projeto disponível no Clockfy** para poder lançar as horas de trabalho.

Esses critérios garantem que o desenvolvedor **não comece a trabalhar no escuro** ou com requisitos incompletos.

## Fluxo de Atividades

![Captura de Tela 2025-07-13 às 08.07.37.png](Captura_de_Tela_2025-07-13_as_08.07.37.png)

Abaixo está o passo a passo completo da etapa de desenvolvimento, com explicações claras:

### 1. **Pronto para Desenvolvimento**

O item entra na fila aguardando que um desenvolvedor o inicie. Tudo já deve estar claro: objetivo da história/tarefas técnicas, design e critérios de aceite.

### 2. **Criar Casos de Teste (QA)**

Antes mesmo do código ser escrito, o profissional de qualidade (QA) já prepara os **casos de teste** com base nos critérios de aceite. Isso ajuda o time a pensar na qualidade **desde o início**.

### 3. **Desenvolvimento (Dev)**

O desenvolvedor executa a codificação conforme definido na história/tarefa. 

> 🔁 Bloqueio?
> 
> 
> Se durante o processo surgir algum bloqueio (dependência externa, problema técnico, falta de informação), o desenvolvedor deve:
> 
- Documentar o bloqueio na história
- Mover para status Impedimento
- Monitorar até a resolução

### 4. **Teste Unitário (Dev)**

Após o código estar pronto, o desenvolvedor escreve e executa testes automatizados de backend que garantem que a funcionalidade está funcionando isoladamente.

### 5. **Documentação Técnica (Dev)**

Com o código funcionando, o dev atualiza os documentos técnicos para garantir que a squad, o cliente e outras pessoas saibam como a funcionalidade foi implementada.

### 6. **Code Review (TL ou outro Dev)**

Outro desenvolvedor ou o Tech Lead (TL), revisa o código:

- O código está bem escrito?
- Está seguindo boas práticas?

Se o código não for aprovado, ele volta para ajustes.

### 7. **Pronto para Teste (QA)**

Se o código foi aprovado, ele entra na fila para ser testado pelo QA.

### 8. **Teste de Integração (QA)**

O QA verifica se a nova funcionalidade funciona bem junto com o restante do sistema e se os critérios de aceite foram atendidos.

> ❌ Teste não aprovado?
> 
> 
> Volta para o desenvolvedor corrigir e reiniciar o ciclo.
> 

### 9. **Pronto para Deploy**

Quando tudo está aprovado, o item é liberado para publicação nos ambientes de homologação ou produção.

### 10. **Deploy (Dev)**

O desenvolvedor realiza a publicação da funcionalidade, conforme o processo da empresa.

> Caso a data de Deploy seja na sexta-feira em ambiente de produção
> 
> 
> ⚠️ **Importante:**
> 
> Como prática padrão, não realizamos deploys em ambiente de produção às sextas-feiras, pois não há expediente da equipe técnica aos sábados, o que comprometeria a capacidade de resposta em caso de incidentes.
> 
> Essa restrição não se aplica a deploys em ambientes de homologação, que podem ser realizados normalmente.
> 
> Exceções poderão ser feitas, desde que:
> 
> - O cliente esteja ciente dos riscos operacionais.
> - A solicitação do cliente seja formalizada com autorização explícita e ciência documentada do risco envolvido.

### 11. **Revisar em Produção (QA)**

O QA valida se a publicação ocorreu corretamente, sem erros ou falhas.

> ❌ Validação não aprovada?
> 
> - Abre um Hotfix para o desenvolvimento.
> - Comunica o PM para avaliar necessidade de rollback junto ao cliente.

## Quem Participa?

| Papel | Responsabilidades |
| --- | --- |
| **Dev (Desenvolvedor)** | Codifica a solução, realiza teste unitário, revisa o código, atualiza documentação técnica. |
| **QA (Quality Assurance)** | Cria os casos de teste e valida as entregas com testes manuais e automatizados. |
| **TL (Tech Lead)** | Revisa o código e orienta tecnicamente o time. |

## Ferramentas Utilizadas

- **Notion**: Gestão das histórias e status do trabalho
- **Clockify**: Controle de tempo gasto nas tarefas
- **Figma**: Consulta de design e protótipos aprovados

## Regras do Processo

- Só se pode desenvolver histórias que estejam com todos os requisitos prontos (refinadas e estimadas)
- Se for necessária incluir algum item História/Bug/Tarefa após a Planning, ela deve ser classificada no campo Origem como Interrupção.
- Nenhuma etapa pode ser pulada: precisa cumprir tudo que veio antes.
- Desenvolvedores e QAs devem registrar as horas no Clockify a cada atividade e revisar diariamente.
- O Code Review é obrigatório.
- A documentação técnica deve ser atualizada antes do deploy.

## Riscos Comuns

- **Cards sem especificação clara**: dificultam o entendimento técnico e geram retrabalho ou desenvolvimento desalinhado.
- **Code Review ineficaz**: permite que falhas técnicas e más práticas passem despercebidas, gerando débito técnico.
- **Testes insuficientes**: aumentam a chance de bugs em produção e reduzem a confiabilidade da entrega.
- **Bloqueios não resolvidos rapidamente**: travam o fluxo de desenvolvimento e comprometem o cumprimento da Sprint.

## Saídas Esperadas

- Código implementado e integrado.
- Casos de teste executados e aprovados.
- Documentação técnica atualizada.

## Critério de Sucesso

O software foi corretamente implementado e está rodando em ambiente de homologação ou produção, com a qualidade esperada e sem retrabalho.