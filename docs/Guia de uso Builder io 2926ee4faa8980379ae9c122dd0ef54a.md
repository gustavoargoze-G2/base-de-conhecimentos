# Guia de uso Builder.io

Responsável: Caio Souza

# Sobre

O **Builder.io** é uma plataforma que utiliza Inteligência Artificial para converter layouts do **Figma** em código front-end real, economizando tempo no desenvolvimento de interfaces. 

Ele analisa o design e gera componentes alinhados ao nosso padrão de código, facilitando o início dos projetos. Assim, o time pode focar na integração e nas regras de negócio em vez de recriar telas manualmente.

# Etapas

## Encontrando o alvo

No Figma, encontre a tela que você deseja exportar para o código usando o Builder e clique no título para selecionar. (Nesse caso o título é “Meu Perfil -> Histórico de Compras”). Após selecionar, copie com CTRL+V.

![image.png](image%201.png)

## Colando a tela em um projeto seu

No Figma, em um projeto que você tenha total acesso/permissões, cole a tela e clique no botão “actions”, no menu inferior

![image.png](image%202.png)

![image.png](image%203.png)

## Encontrando o builder

Dentro do conteúdo mostrado após o clique no botão actions, acesse a aba “Plugins & widgets” e pesquise por builder.io

![image.png](image%204.png)

## Executando o smart export

Ao selecionar a opção do passo anterior, será carregado outro conteúdo, contendo 2 opções de exportação, selecione Smart Export, é mais rápido e com maior qualidade

![image.png](image%205.png)

![image.png](image%206.png)

## Após a exportação

Depois de exportar, clique em “Click to Copy” e depois copie o comando npx gerado com os tokens do export em questão.

![image.png](image%207.png)

![image.png](image%208.png)

Exemplo de um comando npx gerado:

```sql
npx "@builder.io/dev-tools@latest" code  --url vcp://quickcopy/vcp-e1a743313a6e41198a5f8354b0ea3464 --spaceId 0a154f148cda41fe8f76d8010d0f6953
```

## Rodando no terminal

**Dentro da pasta do projeto**, cole o comando npx e aperte enter.

![image.png](image%209.png)

> Nessa etapa, se for a primeira vez, ele vai te pedir para efetuar o login na sua conta.
Pode pedir também para instalar o dev-tools do builder. Aceite.
> 
> 
> ![image.png](image%2010.png)
> 

## Descrevendo como ele vai integrar a base de código

Nessa etapa, descreva (preferencialmente em inglês) como a tela exportada deve ser integrada no código, exemplos:

- Add a new user profile page (Adicionar nova página de perfil de usuário)
- Update the home carousel component (Atualizar o componente carrossel na home)
- Add a header to the layout the layout of the app (Adicione um cabeçalho ao layout do aplicativo)

Fique a vontade para dar promps adicionais nesse momento, principalmente de detalhes/diretrizes, como por exemplo:

- Don't create a new header or footer, use Layout component (Não crie um novo cabeçalho ou rodapé, use o componente Layout)
- There is already a card component in /components/ui/card.tsx, use it (já existe um componente de card em /components/ui/card.tsx, use-o)

![image.png](image%2011.png)

![image.png](image%2012.png)

## Pensando e Desenvolvendo

O Builder vai ler o package.json para ver quais tecnologias estão sendo utilizadas no projeto e após algum tempo pensando vai começar a executar, em outro terminal, você pode rodar o projeto para ir vendo isso em tempo real.

## Output da IA

Sempre que ele finaliza um processo, ele gera um texto informando o que foi feito e coisas que foram melhoradas, exemplo:

![image.png](image%2013.png)

## Concluindo o processo

Ao fim de cada processo, após as explicações, serão exibidas 3 opções de como proceguir:

- Aceitar e continuar (Dar novos prompts com melhorias ou correções).
- Refinar o que foi feito.
- Desfazer tudo o que foi feito.

Caso esteja satisfeito com o resultado e deseje finalizar, basta apertar CTRL+C, para matar o processo.

![image.png](image%2014.png)

## Conclusão

Após essa fácil integração, você terá uma tela muito próxima do figma.