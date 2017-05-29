Pelo menu [Gerenciar > Estrutura > Layout de blocos](http://www.redeaplmineral.org.br/admin/structure/block)

Os blocos são elementos que podem ser inseridos, organizados e contextualizados em determinadas **regiões** das páginas do site. Existem blocos padrão, providos por funções diversas do sistema, e também blocos personalizados, onde o conteúdo exibido pelo elemento é definido pelo usuário administrador.

As **regiões** disponíveis são determinadas de acordo necessidades do layout.

## Inserção de blocos
Na página de administração de blocos, existe uma opção **Place block** relacionada a cada região. Ao clicar nessa opção, deve abrir a listagem dos blocos existentes, incluindo os personalizados, e ao inserir o bloco, deve mostrar as opções de contextualização.

### Página de administração de blocos

![Página de administração de blocos](https://www.diigo.com/file/image/babopeoqzdsrsceborzcrrpdqee/Layout+de+blocos+%7C+APL+Mineral.jpg)

### Seleção de bloco para inserção

![Seleção de bloco para inserção](https://www.diigo.com/file/image/babopeoqzdsrsceepszcrrpdqoq/Layout+de+blocos+%7C+APL+Mineral.jpg)

### Opções de configuração e contextualização do bloco

![Opções de configuração e contextualização do bloco](https://www.diigo.com/file/image/babopeoqzdsrscesddzcrrpdqqs/Configurar+bloco+%7C+APL+Mineral.jpg)

## Lista e criação de blocos personalizados
Pelo menu [Gerenciar > Estrutura > Layout de blocos > Custom block library](http://www.redeaplmineral.org.br/admin/structure/block/block-content)

A criação de um bloco personalizado funciona bem semelhante à criação de um conteúdo do tipo **Página Básica**. Com o bloco criado, é possível inserí-lo em uma **região**.

### Formulário de criação de bloco personalizado
![Formulário de criação de bloco personalizado](https://www.diigo.com/file/image/babopeoqzdsrscpabdzcrrpdrbd/Adicionar+bloco+customizado+%7C+APL+Mineral.jpg)

### Criando botão 'veja mais' com custom block
Crie um novo bloco personalizado conforme o manual de [criação de bloco personalizado](https://github.com/coteaibict/redeaplmineral/wiki/Administra%C3%A7%C3%A3o-de-blocos#lista-e-cria%C3%A7%C3%A3o-de-blocos-personalizados).

No Corpo, clique em Código Fonte e adicionei o seguinte código

```
<div class="more-link">
  <a href="http://google.com">Veja mais</a>
</div>
```