# Ciclo de desenvolvimento

Responsável: Administrador going2
Tags: Software

<aside>
💡 Esta página documenta o processo de desenvolvimento que os engenheiros devem seguir em sua empresa. Ela é útil para atualizar novos colaboradores.

</aside>

# 1. **Ciclo de Desenvolvimento de Software G2**

Dentre todos os benefícios dos ciclos de desenvolvimento de software, um dos mais importantes é a previsibilidade em relação ao planejamento e a execução do que será desenvolvido no software. É uma oportunidade de uma visualização completa e em escala de todo o projeto/produto.

Como o desenvolvimento deve ser realizado dentro de um tempo X custo pré definido entre G2 e cliente, o ciclo de desenvolvimento deve ser extremamente detalhado. Todas as fases devem ter um objetivo específico e garantir a qualidade G2 de entrega de software de alta qualidade, sejam eles Web ou Mobile. Algumas vantagens do SDLC abaixo:

- Visibilidade completa do processo de desenvolvimento para todas as partes envolvidas;
- Objetivo do negócio mais claro e definido;
- Custos e recursos alocados para o projeto com mais assertividade e coerência com a complexidade do projeto;
- Maior transparência entre G2 e clientes em relação as etapas de implementação do software;
- Melhor estimativa e análise de riscos;
- Acelerar o processo de desenvolvimento como um todo;
- Entregas mais assertivas para o cliente, gerando mais confiança e satisfação.
    
    ## 1.1. Fases do Processo
    
    Na G2 o ciclo de desenvolvimento de software será composta por oito principais fases:
    
    1. Viabilidade do Projeto;
    2. Passagem de Bastão;
    3. Levantamento de Requisitos;
    4. Arquitetura de Software;
    5. Design de Interface;
    6. Desenvolvimento do Software;
    7. Fase de Testes;
    8. Deploy;
    9. Manutenção e Melhorias;
    10. Fechamento do Projeto.
    
    Todas as fases propostas no ciclo de desenvolvimento servem para proporcionar uma maior flexibilidade e adaptabilidade em relação as necessidades do cliente.
    
    ## 1.2. Viabilidade do Projeto
    
    É a etapa mais importante de todo e qualquer projeto, na G2 antes de iniciarmos qualquer outra fase do ciclo de desenvolvimento, o estudo de viabilidade deverá ter sua conclusão. Tópicos como: viabilidade financeira, técnica, jurídica e de estruturação de equipe deverá ser e discutida, avaliada e com a aprovação do cliente.
    
    Abaixo alguns tópicos de exemplo de informações que devem ser discutidas, levantadas e ambas as partes devem ter uma visão clara e definida:
    
    - Objetivos e métricas do produto;
    - Descrição detalhada do projeto que será desenvolvido;
    - Análise financeira de acordo com a expectativa do cliente;
    - Levantamento prévio de regras de negócio entre o time comercial e cliente;
    - Requerimentos fiscais e obrigatoriedades jurídicas;
    - Estruturação de equipe e prazo para desenvolvimento;
    - Primeira versão de um plano de entregas por parte da G2;
    
    Existem 5 tipos de estudos de viabilidade: Técnica, Econômica, Jurídica, Operacional e de Planejamento.
    
    - **Estudo Técnico** – Estudo de ferramentas, equipamentos, equipe, habilidades específicas, complexidade, além da avaliação de hardware, software e métricas.
    - **Estudo Econômico** – Entendimento das informações sobre os custos na estruturação das equipes de desenvolvimento e as despesas de hardware, software ou algum outro sistema que seja necessária a contratação ou implantação.
    - **Estudo Jurídico** – Etapa que analisa todos os requisitos legais do projeto, como as leis de proteção de dados (locais), certificado de projeto, licença e direitos autorais.
    - **Estudo Operacional** – Se refere a qualidade do produto que será entregue para o cliente, é importante que todos os softwares desenvolvidos pela G2 tenham alto padrão de qualidade, seja na arquitetura, design e na programação. O objetivo é que todos os produtos desenvolvidos, estejam de acordo com as melhores práticas de cada área, ou seja, questões como usabilidade, documentação de códigos e a estrutura da arquitetura devem ser consideradas.
    - **Roadmap** – O roadmap macro do produto deverá ser construído e compartilhado com o cliente para que as ações principais sejam de conhecimento de ambas as partes, é importante a visão do time técnico para que os prazos sejam viáveis e possíveis de entregar no período definido.
    
    ## 1.3 Passagem de Bastão
    
    Na segunda etapa do desenvolvimento de Software da G2, o time comercial já fez uma primeira triagem e aprofundamento no problema a ser solucionado pelas equipes de desenvolvimento internas.
    
    Após cliente e G2 entrarem em um acordo sobre quais as características do projeto (escopo aberto ou fechado, tamanho de equipe, viabilidade financeira…) é feita a passagem de bastão entre o time comercial e o P.O. responsável pelo projeto. 
    
    A passagem de bastão é um processo interno realizado em todos os projetos que serão iniciados, é uma forma rápida e objetiva do P.O. responsável ter seus primeiros contatos e um aprofundamento inicial no projeto, é realizada toda a explicação dos objetivos e metas que o cliente espera atingir e uma breve passagem por regras de negócios e histórico.
    
    ### Obs.:
    
    O ideal é que a passagem de bastão seja realizada com um mês de antecedência do início da fase de desenvolvimento do projeto, possibilitando tempo suficiente para que o P.O. possa focar no levantamento de requisitos de forma detalhada, facilitando assim o trabalho das escritas das histórias e criação de roadmap.
    
    ## 1.4 Levantamento de Requisitos
    
    Uma das fases mais importantes para o futuro desenvolvimento do software, o levantamento de requisitos é realizado entre o P.O. responsável pelo projeto e os principais envolvidos nos fluxos e processos por parte do cliente, incluindo especialistas em algum setor, vendedores, financeiro, analistas de negócios e etc...
    
    Um levantamento de todas as regras de negócios necessárias para o funcionamento do software e o entendimento do fluxo de informações são realizados. Quanto mais detalhado e quanto maior o número de regras, melhor a qualidade do entendimento e consequentemente do futuro desenvolvimento do software.
    
    Alguns frameworks, principalmente aqueles com base no Design Thinking, podem facilitar no aprofundamento e no agrupamento de informações essenciais. Abaixo alguns exemplos de informações que são extremamente relevantes:
    
    ### Checklist de informações essenciais para o cumprimento dos requisitos:
    
    - Objetivo e escopo total do projeto;
    - Identificar as personas do projeto, quem são os responsáveis por cada etapa do processo;
    - Feedback, pesquisas, entrevistas, questionários, testes e etc…;
    - Listagem de todos os riscos envolvidos;
    - Planejamento de cronogramas de marcos e entregas;
    - Quais são os problemas e pontos fortes e fracos do sistema atual, se houver;
    - Mapeamento e desenho de fluxogramas;
    - Construção do user story mapping;
    - Escrita das user stories.

# 2. Arquitetura de Software

Na fase 04 a equipe responsável pela arquitetura pensará em toda a estrutura geral do sistema e criará toda a documentação necessária para que os desenvolvedores possam atuar no produto (bancos de dados, formulários APIs…), pode ser feita em conjunto ou não com a fase de levantamento de requisitos.

Existem dois tipos principais de tipo de documentação de arquitetura de software:

O **Design de Alto Nível (HLD)** é uma descrição breve da funcionalidade de cada módulo e como a interface e as dependências entre os módulos funcionarão. Também inclui tabelas de banco de dados identificadas com seus elementos-chave e diagramas de arquitetura com detalhes técnicos.

O **Design de Baixo Nível (LLD)** é um documento que descreve a lógica funcional dos módulos, tabelas de banco de dados (tipo e tamanho), detalhes da interface, tipos de problemas de dependência, lista de mensagens de erro e entradas e saídas para cada módulo.

# 3. Design de Interface

Como uma próxima fase do ciclo de desenvolvimento, que também pode ser realizada em conjunto ou não com as duas etapas anteriores, é iniciado o design de experiência do usuário de acordo com o dispositivo e com as características de cada projeto.

Os projetos da Going 2 deverão ter como base na parte de usabilidade os seguintes critérios:

- Identidade visual de acordo com o cliente;
- Usabilidade;
- Navegabilidade;
- Interatividade;
- Responsividade - caso seja necessário;
- Acessibilidade;
- Utilidade;
- Ranqueabilidade

Após as telas serem criadas, deverão ser feita uma validação final com o cliente antes dos desenvolvedores iniciarem sua parte no projeto. Garantindo assim que todas as necessidades do cliente sejam atendidas e que o visual do sistema ou aplicativo esteja alinhado com as expectativas.

# 4. Desenvolvimento

A fase do desenvolvimento é a mais longa e também uma das mais importantes no ciclo de desenvolvimento de software, com base nas diretrizes de arquitetura e nas referências do Design.

Para um trabalho mais eficiente, com a divisão de features e a escrita de histórias, as regras de negócios são passadas aos desenvolvedores de acordo com a priorização validada como cliente. Nessa fase todos os componentes do projeto são implementados.

É importante ressaltar que desde o início do desenvolvimento, todas as etapas deverão ser documentadas, fazendo com que o projeto tenha todo o histórico e facilitando o entendimento de todos os profissionais que precisem alterar ou desenvolver uma nova funcionalidade na linha de código.

Além disso, desenvolvedores também precisam utilizar aplicativos de controle de acesso ou gerenciamento de código-fonte, bem como ferramentas de programação que auxiliam os profissionais a rastrear alterações no código, garantir a compatibilidade e assegurar o cumprimento das metas estabelecidas.

Para garantir uma alta qualidade no código por parte dos desenvolvedores, a comunicação entre cliente, P.O. e equipe, deverá ser clara, objetiva e detalhada.

# 5. Fase de Testes

Após a etapa de desenvolvimento, a função mais importante do ciclo de SDLC G2 é o teste de software, onde os principais objetivos são detectar e identificar bugs. O escopo do teste de software inclui a execução do código em dois ambientes diferentes: staging e produção.

Os testers de controle de qualidade (QA) desempenham um papel vital nessa fase, comparando as funcionalidades do software em execução com os requisitos estabelecidos nas etapas anteriores. Além disso, eles são responsáveis por encontrar e relatar bugs e erros aos desenvolvedores e à equipe de revisão do produto. Também podem sugerir e identificar oportunidades de melhoria em segurança ou automação, visando aumentar a satisfação do usuário e a taxa de uso do projeto.

As métricas de software ajudam a:

1. Evitar armadilhas que levam a custos excessivos.
2. Identificar a origem do problema.
3. Esclarecer metas, respondendo a perguntas como:
    - Qual é a estimativa de duração de cada atividade do processo?
    - Qual é a qualidade do código desenvolvido?
    - Como o código insuficiente pode ser melhorado?

# 6. Deploy em Produção

Uma das etapas mais cruciais no processo de desenvolvimento de software por lidar diretamente com software em produção, é importante seguir alguns pontos de fundamental importância para que o deploy seja o mais seguro e bem-sucedido possível:

- Controle de versão: Certifique-se de que o código-fonte que está sendo implantado seja a versão correta, revisada e testada adequadamente.
- Automação: Utilize ferramentas de automação, como scripts de implantação, orquestradores de contêineres ou pipelines de integração contínua (CI) e entrega contínua (CD), para facilitar o processo de implantação.
- Backup e Rollback: Faça backups dos dados e configurações atuais para que seja possível reverter para a versão anterior em caso de problemas durante a implantação.
- Monitoramento: Configure ferramentas de monitoramento e alertas para acompanhar o desempenho do sistema após a implantação, identificando problemas rapidamente.
- Gerenciamento de Configuração: Garanta que todas as configurações do sistema, como variáveis de ambiente, chaves de segurança e configurações de banco de dados, estejam corretamente configuradas.
- Implantação Gradual: Em sistemas de alta disponibilidade, você pode optar por implantar gradualmente, direcionando uma porcentagem dos usuários para a nova versão, monitorando o desempenho e, se tudo estiver bem, aumentando gradualmente a exposição.
- Testes Pós-Deploy: Após a implantação, realize testes para garantir que o sistema esteja funcionando conforme o esperado e que não haja problemas inesperados.
- Documentação: Atualize a documentação, incluindo manuais de usuário, documentação técnica e registros de alterações, para refletir as mudanças na nova versão.

# 7. Manutenção e Melhorias

A fase de manutenção envolve correção de bugs, atualização do aplicativo para as versões mais recentes do software e aprimoramento, adicionando algumas novas especificações mencionadas na primeira fase. Nesse ponto, o ciclo de desenvolvimento está encerrado.

Manutenção de software é o processo de melhorias e correções de um software em desenvolvimento ou já desenvolvido. Ou seja, qualquer alteração após o software estar disponível em produção.

A vida do software não termina após sua implantação. Para um software permanecer útil ao longo do tempo, é necessário investir em manutenção.

Um dos principais objetivos em realizar a manutenção de software é o aperfeiçoamento tecnológico do sistema. Ao realizar essa atividade, o sistema se tornará cada vez mais estável, diminuindo sua velocidade de envelhecimento.

Os negócios estão sempre em mudanças, e o software deve acompanhar esse movimento. Dessa forma, é fundamental que o produto se adapte a novas regras de negócios, e acumule novas funcionalidades de acordo com as necessidades das partes envolvidas.

- Adaptativas - São alterações que visam adaptar o software a uma nova regra de negócio. Ou seja, tem a finalidade de adequar o sistema ao ambiente no qual está inserido. Por exemplo, antes da reforma trabalhista, um sistema de Recursos Humanos não permitia parcelar as férias em três vezes. Com a mudança da lei, isso passou a ser permitido, e o sistema teve que se adequar a esse cenário.
- Corretivas - Como o nome diz, tem como objetivo solucionar defeitos encontrados no software. Os problemas de funcionalidade são comuns e em alguns casos devem ser corrigidos de forma emergencial. Mesmo que equipe de desenvolvimento utilize as melhores técnicas e etapas de testes, os problemas poderão acontecer.
- Evolutivas - São alterações que visam agregar novas funcionalidades e melhorias para o software. Num mercado cada vez mais dinâmico e concorrido, é natural que sejam exigidas novas funcionalidades e mudanças para um produto se manter competitivo.

# 8. Finalização de Projetos

Para que os projetos na G2 tenham uma padronização no processo de finalização, é necessário seguir algumas boas práticas de mercado, garantindo que suas principais funcionalidades foram entregues:

- Defina critérios de sucesso: Antes de encerrar o projeto, certifique-se de que os critérios de sucesso tenham sido claramente definidos desde o início. Isso inclui metas, resultados esperados e métricas de desempenho.
- Encerre formalmente o projeto: Faça uma revisão formal com todas as partes interessadas para revisar e validar o escopo, os resultados e o desempenho do projeto. Certifique-se de que todas as entregas tenham sido concluídas e aprovadas.
- Entregue documentação e ativos: Garanta que toda a documentação relacionada ao projeto, como relatórios, manuais, código-fonte e outros ativos, seja entregue e arquivada de forma adequada.
- Arquive registros: Mantenha registros completos e organizados do projeto, incluindo orçamentos, cronogramas, comunicações e outros documentos relevantes. Isso é importante para fins de auditoria e referência futura.
- Comunique o encerramento do projeto: Informe todas as partes interessadas sobre o encerramento do projeto e os resultados alcançados. Isso pode incluir relatórios de status, apresentações ou reuniões de encerramento.

Seguir algumas das práticas mencionadas ajudará a garantir que o projeto seja concluído de maneira eficaz, que os objetivos sejam alcançados e que todas as partes interessadas estejam satisfeitas com os resultados. Além disso, o processo de finalização fornece uma base sólida para projetos futuros e contribui para o aprendizado contínuo da equipe e da organização.