## Conceito

Os arquivos do tipo **Media** têm características diferentes dos arquivos tipo **File**. O tipo **Media** é uma entidade, provida pelo módulo **Media entity**. O tipo **File** é provido pelo módulo de mesmo nome, que por sua vez, é uma extensão do módulo **Field** e também tratado como um **tipo de campo**.

Os tipo **Media** podem ser considerados como um **Tipo de conteúdo** e usam um campo **File** para manipular o arquivo em si. No entanto, também usam outros campos para manipular outras informações.

Foram determinados dois tipos de **Media**:

### Arquivo (Documento)

* Usado em campos **Corpo** e/ou quando o **formato do texto** de um campo disponibiliza o editor de texto. Atualmente, os formatos com editor de texto são **Full HTML** e **Basic HTML**.  
* Uma **Media** deste tipo é tratada como item único para múltiplos arquivos. Ou seja, é um "conjunto de arquivos", que pode ser enviado em massa pelo campo de upload e reutilizados em outros campos com o **Navegador de documentos**. Por exemplo, para nomear de uma media deste tipo, seria útil "Documentos para o Edital X" ou "Arquivos de consulta do evento Y".  
* Extensões de arquivos permitidas: jpg jpeg gif png txt doc xls pdf ppt pps odt ods odp.

### Imagem

* Usado em campos **Imagem** e **Corpo**, e/ou quando o **formato do texto** de um campo disponibiliza o editor de texto. Atualmente, os formatos com editor de texto são **Full HTML** e **Basic HTML**.  
* Uma **Media** dete tipo é tratada como item único para único arquivo. Ou seja, o envio permite apenas um arquivo no campo de upload e pode ser reutilizados em outros campos com o **Navegador de imagens**.  
* Em campos **Imagem** é fornecido uma ferramenta para "cortar" a imagem, definindo uma área diferente da imagem enviada para exibição em locais determinados, atualmente "Conteúdo completo", "Slideshow" e "Resumo (listagens)".  
* Extensões de arquivos permitidas: png gif jpg jpeg.