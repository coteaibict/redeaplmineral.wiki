Como as informações de conteúdos e configurações são gravadas em banco de dados, a melhor forma de exibir conteúdo dinâmico é por consultas no banco. O módulo Views provê uma interface poderosa e cheia de possibilidades que, basicamente, faz consultas na base de dados e exibe um HTML dos resultados. 

Note que precisará habilitar o Views UI para acessar a administração das views pela interface. Com o Views UI instalado, pelo menu [Gerenciar > Estrutura > Views](www.redeaplmineral.org.br/admin/structure/views).

#### ATENÇÃO: As views existentes, providas pelas features específicas do projeto e padrões do sistema não devem ser alteradas. Caso haja essa necessidade, consultar o responsável pelo desenvolvimento do sistema.

Podemos ver algumas views padrão, desabilitadas. Para conhecer um pouco do funcionamento, vamos habilitar e/ou clicar "editar" em views existentes, somente para verificar os resultados e quais as configurações usadas para atingi-los, como forma de estudo.

Por exemplo, a view **Glossário**, que nos dá uma página com listagem de todo o conteúdo, formatado em tabela, incluindo um agrupamento navegável pela primeira letra do título do conteúdo. A navegação mostra a quantidade de conteúdos com título iniciado pela letra correspondente e a tabela é composta pelas colunas Título, Autor e Última atualização do conteúdo.

### Página de administração das views

![Página de administração das views](https://www.diigo.com/file/image/babopeoqzdsrseepcczcrrpeqse/Views+%7C+APL+Mineral.jpg)

#### Definição dos conceitos iniciais

## Tipos de views

**1.** Uma view pode ser de diferentes tipos, que determina a estrutura inicial da consulta. Dependendo do tipo as possibilidades mudam. Módulos também podem prover tipos de views. 

#### Tipos de view possíveis com as funções implementadas até agora:

    1.1. Comentários: Pela entidade "comment" (módulo Comment).  
    1.2. Log entries: Por mensagens de registro no sistema (módulo Database Logging).  
    1.3. Files: Por "arquivos" (módulo File).  
    1.4. Media: Pela entidade "arquivos" (módulo Media entity).  
    1.5. Media revisions: Por revisões da entidade "arquivos" (módulo Media entity).  
    1.6. Revisões de conteúdo: Por revisões da entidade "node" (módulo Node).  
    1.7. Conteúdo: Pela entidade "node" (módulo Node).  
    1.8. Termos de taxonomia: Pela entidade “taxonomy” (módulo Taxonomy).  
    1.9. Users: Pela entidade "user" (módulo User).  
    1.10. Custom block revisions: Por revisões da entidade "block_content" (módulo Custom Block).  
    1.11. Custom block: Pela entidade "block_content" (módulo Custom Block).  
    1.12. Index Busca padrão: Pelos resultados providos pelo índice de pesquisa "Busca padrão" (módulo Search API).

![Tipos de views](https://www.diigo.com/file/image/babopeoqzdssbababezcrrqbpra/Captura+de+Tela+2017-05-14+a%CC%80s+00.44.13.jpg?k=51319c0160d5b079affbd83d51bba7c9)

## Tipos de displays

**2.** Uma view é formada por uma consulta base (display master/default), determinada inicialmente pelo tipo, e por outros displays opcionais, que geralmente contém pequenas variações da consulta base e podem ser complementares entre si. Cada display tem seu propósito, algumas particularidades, e módulos podem prover outros tipos de displays.

#### Tipos de displays possíveis com as funções implementadas até agora:

    2.1. Padrão: Obrigatório. É base na criação de displays adicionais.  
    2.2. Anexo: Anexo a um ou mais displays. Geralmente complementar.  
    2.3. Bloco: Cria uma exibição na estrutura de bloco, podendo ser gerenciado na página de administração de blocos.  
    2.4. Embed: Permite incorporar um outro display ou view.  
    2.5. Entity Reference: Referencia diferentes tipos de entidade.  
    2.6. Entity Browser: Usada para criar navegadores de arquivos/media personalizados.  
    2.7. Feed: Gera resultado em formato XML. Obrigatório informar uma URL para exibição do resultado.  
    2.8. Página: Resulta em uma página. Obrigatório informar uma URL para exibição do resultado.

![Tipos de displays](https://www.diigo.com/file/image/babopeoqzdssbabqddzcrrqbqcd/Captura+de+Tela+2017-05-14+a%CC%80s+00.54.19.jpg?k=b507062a74a71ad906e11c00a4275e1b)

## Reescrita páginas com views

**3.** Uma view pode sobrescrever a exibição de uma página já existente no sistema. Por exemplo, se for criado um display do tipo Página e definido que a URL do display é igual a uma URL do sistema, o HTML gerado para tal URL será composto pela view. Caso tenha mais de um display do tipo Página com a mesma definição de URL, será considerada a view que foi salva mais recente.

## Opções de configurações das views

#### 4. Características comuns entre os displays de uma view:

    4.1. Mostrar o nome: Exibido no topo da administração da view.  
    4.2. Título: O título a ser exibido no resultado.  
    4.3. Formato: O formato do resultado. Cada formato tem configurações específicas.  
    4.4. Campos: Os campos a serem exibidos no resultado, caso o formato permita.  
    4.5. Critério de filtragem: Dados determinados para limitar os resultados. Podem ser colocados como “expostos”, possibilitando o usuário alterar o filtro.  
    4.6. Critérios de ordenação: Informações para ordenação dos resultados.  
    4.7. Cabeçalho: Conteúdo do cabeçalho.  
    4.8. Rodapé: Conteúdo do rodapé.  
    4.9. Comportamento quando sem resultados: Exibido quando a consulta não retornar resultados.  
    4.10. Paginador: Configurações do paginador dos resultados.

    Avançado

    4.11. Filtros contextuais: Dados determinados contextualmente, com parâmetros avançados na consulta, para tratar os resultados.  
    4.12. Relacionamentos: Relações adicionais à consulta. Pode possibilitar mais opções de campos, filtros contextuais e outras configurações não disponíveis na consulta inicial.  
    4.13. Formulário exposto: Configurações do comportamento das opções dos filtros expostos, caso haja algum.

    Outros

        4.13.1. Identificador textual: Nome de máquina do display, para identificação no sistema.  
        4.13.2. Administrative comment: Comentários administrativos.  
        4.13.3. Usar AJAX: Processa as requisições via AJAX.  
        4.13.4. Esconder anexos no sumário: Trata exibição dos displays do tipo attachment no resumo.  
        4.13.5. Links contextuais: Trata exibição de links contextuais.  
        4.13.6. Usar agregação: Configura agregação dos dados da consulta nos resultados.  
        4.13.7. Configurações da query: Configurações adicionais da consulta.  
        4.13.8. Armazenamento de cache: Configura cache para os resultados.  
        4.13.9. Classe CSS class: Determina classes CSS para o display.

## Opções de configurações de displays

#### 5. Características próprias dos principais tipos de display:

    5.1. Anexo

        5.1.1. Anexar a: Determina a relação dos displays.
        5.1.2. Posição do anexo: Determina a posição do anexo.
        5.1.3. Filtros contextuais herdados: Determina herança de valores dos filtros contextuais.
        5.1.4. Herdar filtros expostos: Determina herança das configurações de filtros expostos.
        5.1.5. Acesso: Configura controle de acesso.

    5.2. Bloco

        5.2.1. Nome do bloco: Determina o nome do bloco.
        5.2.2. Categoria de bloco: Categoriza o bloco para referências administrativas.
        5.2.3. Allow settings: Permite que configurações sejam alteradas na administração de blocos.
        5.2.4. Acesso: Configura controle de acesso.
        5.2.5. Esconder o bloco se a saída da view for vazia: Determina se o bloco será exibido quando a view não retorna resultados.

    5.3. Feed

        5.3.1. Endereço: Configura a URL para o resultado.
        5.3.2. Anexar a: Determina os displays para exibição do ícone de feed.
        5.3.3. Acesso: Configura controle de acesso.

    5.4. Página

        5.4.1. Endereço: Configura a URL para o resultado.
        5.4.2. Menu: Configura um item de menu com destino para o resultado.
        5.4.3. Acesso: Configura controle de acesso.

## Análise das particularidades da view **Glossário** (para estudo)

* Tipo: Conteúdo.  
* Displays (2): Página e Anexo.

    * Display Página

        * Filtros contextuais: Conteúdo: Título  
        QUANDO O VALOR DO FILTRO NÃO ESTÁ NA URL  
        Fornecer um valor padrão  
        Type: Fixo  
        Valor fixo: a  
        QUANDO O VALOR DO FILTRO ESTÁ NA URL OU FOI DEFINIDO UM VALOR PADRÃO  
        Especifique o critério de validação  
        Validador: Basic validation  
        Ação a prosseguir caso o valor do filtro não seja validado: Exibir "Página não encontrada"  
        MAIS: Modo glossário

    * Display Anexo

        * CONFIGURAÇÕES DE ANEXOS  
        Anexar a: Múltiplos displays (todos selecionados)

        * FILTROS CONTEXTUAIS: Conteúdo: Título  
        QUANDO O VALOR DO FILTRO NÃO ESTÁ DISPONÍVEL  
        Exibir contagem de registros com link  
        Exibir itens na mesma linha  
        QUANDO O VALOR DO FILTRO ESTÁ DISPONÍVEL OU É FORNECIDO UM DEFAULT  
        Especifique o critério de validação  
        Validador: Basic validation  
        Ação a prosseguir caso o valor do filtro não seja validado: Esconder view  
        MAIS: Modo glossário

#### Display Página da view Glossário

![Display Página da view Glorssário](https://www.diigo.com/file/image/babopeoqzdssbacaarzcrrqbqer/Gloss%C3%A1rio+%28Content%29+%7C+APL+Mineral.jpg)

#### Display Anexo da view Glossário

![Display Anexo da view Glossário](https://www.diigo.com/file/image/babopeoqzdssbaceedzcrrqbqpo/Gloss%C3%A1rio+%28Content%29+%7C+APL+Mineral.jpg)

## Criação de um bloco "Conteúdo relacionado" através de uma view

Para exemplificar uma possibilidade de **Listagens e exibição de conteúdo dinâmico**, segue um passo a passo ilustrado da implementação de um bloco **Conteúdo relacionado**, que usará as **Tags (categorias)** definidas nos conteúdos para listar "conteúdos relacionados" quando um conteúdo for exibido por completo, como por exemplo, uma notícia.

Pelo menu [Gerenciar > Estrutura > Views > Adicionar view(www.redeaplmineral.org.br/admin/structure/views/add)

### 1. Configurações na criação da view

    1.1. Nome da view: Conteúdo relacionado  
    1.2. Exibir (tipo): Conteúdo  
    1.3. Criar um bloco (display

#### Página de pré-criação da view

![Página de pré-criação da view](https://www.diigo.com/file/image/babopeoqzdssbbabaqzcrrqcasb/Adicionar+view+%7C+Drupal.jpg)

### 2. Especificações necessárias

    2.1. Um relacionamento com Conteúdo: Termos de taxonomia do node.  
    2.2. Um filtro contextual Termo de taxonomia: ID do termo, a partir do relacionamento criado anteriormente.  
    2.3. Um filtro contextual Conteúdo: Identificador.  
    2.4. Distinto marcado em Configurações da query.

#### Visualização geral das configurações

![Visualização geral das configurações](https://www.diigo.com/file/image/babopeoqzdssbbecdszcrrqcdsr/Conte%C3%BAdo+relacionado+%28Conte%C3%BAdo%29+%7C+Drupal.jpg)

### 3. Detalhes das especificações necessárias

    3.1. Relacionamento Conteúdo: Termo de taxonomia do node  
    Escolher qual(is) vocabulário(s) contém os termos para exibição do conteúdo relacionado.  
    Marcar a relação como obrigatória.

#### Relacionamento Conteúdo: Termo de taxonomia do node

![Relacionamento Conteúdo: Termo de taxonomia do node](https://www.diigo.com/file/image/babopeoqzdssbcscorzcrrqcsrq/Conte%C3%BAdo+relacionado+%28Conte%C3%BAdo%29+%7C+Drupal.jpg)

    3.2. Filtro contextual Termo de taxonomia: ID do termo, a partir do relacionamento criado anteriormente  
    Fornecer um valor padrão.  
    Tipo: ID do termo de taxonomia a partir da URL.  
    Carregar o filtro padrão da página de termos.  
    Carregar o filtro padrão da página do node, isso é bom para blocos de taxonomia relacionados.  
    Limitar termos por vocabulário.  
    Vocabulários: Tags.  
    Manipulação de múltiplos valores: Filtro para itens que compartilham algum termo.  
    Mais: Permite múltiplos valores.

#### Filtro contextual Termo de taxonomia: ID do termo, a partir do relacionamento criado anteriormente

![Filtro contextual Termo de taxonomia: ID do termo, a partir do relacionamento criado anteriormente](https://www.diigo.com/file/image/babopeoqzdssbdacsczcrrqdaoa/Conte%C3%BAdo+relacionado+%28Conte%C3%BAdo%29+%7C+Drupal.jpg)
![Filtro contextual Termo de taxonomia: ID do termo, a partir do relacionamento criado anteriormente](https://www.diigo.com/file/image/babopeoqzdssbdadcozcrrqdaob/Conte%C3%BAdo+relacionado+%28Conte%C3%BAdo%29+%7C+Drupal.jpg)

    3.3. Filtro contextual: Conteúdo: Identificador  
    Fornecer um valor padrão.  
    Tipo: ID do conteúdo pela URL.  
    Mais: Excluir.

#### Filtro contextual: Conteúdo: Identificador

![Filtro contextual: Conteúdo: Identificador](https://www.diigo.com/file/image/babopeoqzdssbdboeezcrrqdbdb/Conte%C3%BAdo+relacionado+%28Conte%C3%BAdo%29+%7C+Drupal.jpg)

    3.4. Configurações da query  
    Distinto.

#### Configurações da query

![Configurações da query](https://www.diigo.com/file/image/babopeoqzdssbdbsoozcrrqdbeo/Conte%C3%BAdo+relacionado+%28Conte%C3%BAdo%29+%7C+Drupal.jpg)

### Finalização

Feito isso, é preciso acessar a página de **administração de blocos** e inserir o bloco criado em uma região. Os parâmetros de contextualização estão configurados na view, de forma que o bloco só será carregado/exibido se atender a todos os parâmetros.

Outras configurações da view dependerá das necessidades de escopo. Por exemplo, os parâmetros **Critérios de ordenação**, **Campos** e **Quantidade de itens a exibir**, entre outros, não interferem na função de "Conteúdo relacionado".

## Detalhes do funcionamento das especificações

### 1. Relacionamento Conteúdo: Termos de taxonomia no node

Com esse relacionamento inserido na view, é possível inserir mais itens em outros lugares na própria view. Sem esse relacionamento, a opção para o filtro contextual que vem a seguir, não aparece. O módulo views, dependendo do tipo de informação que é adicionada como relacionamento, cria possibilidade de campos, filtros contextuais e novos relacionamentos, que podem ser usados a partir da definição de um relacionamento. Esse é um comportamento padrão de views, importante para que as consultas sejam feitas corretamente, sem precisar carregar ou consultar informações desnecessárias que poderiam sobrecarregar a consulta.

### 2. Filtro contextual Termo de taxonomia: ID do termo, a partir do relacionamento criado anteriormente

Esse filtro usa o relacionamento que criamos para fazer uma condição complexa na consulta. No entanto, nós só precisamos marcar alguns checkboxes, eliminando a complexidade da programação. Com a condição criada, é aqui que a view nos dá o resultados de conteúdo relacionado. Todos os parâmetros para que as condições sejam feitas são passados por argumentos através de valores contidos na URL, tanto das páginas de listagem padrão das taxonomias quanto das páginas dos nodes. Algumas das opções que o filtro contextual nos dá acabam sendo um pouco redundantes, o que acaba aumentando um pouco o processamento da consulta, se fosse comparar com uma consulta feita programaticamente. Mas essa diferença de processamento da consulta é mínima, não interfere no resultado final do trabalho, nem mesmo se houver uma série de outras consultas que requerem alto processamento.

### 3. Filtro contextual: Conteúdo: Identificador

Essa é uma configuração mais simples, mas que também é importante para o resultado final da consulta feita pela view. A única coisa que essa parte faz, é verificar qual é o node atual. Caso o node atual esteja na lista de conteúdos gerados pela consulta da view, o node é excluído da exibição. Assim, isso evita mostrar como conteúdo relacionado, o conteúdo que estamos visualizando no momento.

### 4. Distinto marcado nas configurações da query

Não menos importante que as outras configurações, aqui a gente diz pra view, que force um pouco a consulta para que não retorne o mesmo conteúdo na listagem. Assim garantimos que não teremos duplicação de itens na lista de conteúdo relacionado, já que estamos trabalhando com múltiplos valores e interligando conteúdos que já estão relacionados mais de uma vez, quando eles têm mais de um termo de taxonomia em comum.