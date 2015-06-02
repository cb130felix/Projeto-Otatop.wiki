### Requisitos funcionais:

**RF001:** Ler modelo Entidade-Relacionamento. 
*  **Descrição:** Ler um arquivo padronizado para carregar informações de um modelo ER proposto. 
*  **Prioridade:** Essencial.

**RF002:** Converter modelo E-R para um modelo relacional.
*  **Descrição:** Dado o modelo E-R carregado, o programa irá converter -lo para um modelo relacional normalizado correspondente.
*  **Prioridade:** Essencial.

**RF003:** Gerar Script MYSQL.
*  **Descrição:** O programa irá, a partir do modelo relacional, gerar um script MYSQL , com a criação das tabelas e com os seus respectivos campos e  relações.
*  **Prioridade:** Essencial.

**RF004:** Gerar arquivo index.
*  **Descrição:** O programa irá gerar um arquivo index.php que redireciona o usuário à página home do site (home.php).
*  **Prioridade:** Importante.

**RF005:** Gerar Menu do site.
*  **Descrição:** O programa irá gerar o menu para ligar as páginas do site. Esse menu irá conter as opções: Home, Cadastros, Pesquisa e Sobre. A opção “cadastro” e “pesquisa” se estendem criando  um submenu quando o mouse se posiciona sobre essas opções. Os itens desse submenu invocam as funções que chama ps formulários de inserção e pesquisa. 
*  **Prioridade:** Essencial.

**RF006:** Gerar página home.
*  **Descrição:** O programa irá gerar a página inicial do site.
*  **Prioridade:** Importante.

**RF007:** Gerar página de cadastro.
*  **Descrição:** O programa irá gerar uma página de cadastro que inclui o arquivo .js que chama os formulários e o menu do site. A página contem também uma tag Div com a propriedade ID igual a form_cad.   
*  **Prioridade:** Essencial.

**RF008:** Gerar formulário.
*  **Descrição:** O programa irá gerar um  arquivo  java script que terá funções  que contem um formulário para cada tabela do modelo relacional, exceto as tabelas que representem dados multivalorados. Esses formulários serão inseridos numa tag que contenha o ID igual a form_cad localizado no corpo do HTML. A assinatura das funções criadas seguem um padrão form_cad_NOMEDATABELA. 
Os fomulários irão conter todos os campos das tabelas, mais as colunas das tabelas de dados mutivalorados. E não irá conter os campos de auto-incremento e os campos referentes às chaves estrangeiras das tabelas multivaloradas.
*  **Prioridade:** Essencial.

**RF009:** Gerar página de inserção.
*  **Descrição:** O programa irá gerar um script php, chamado pelo formulário de inserção na página de cadastro, que irá inserir os dados digitados pelo usuário no banco de dados.
*  **Prioridade:** Essencial.

**RF010:** Gerar página de pesquisa.
*  **Descrição:** O programa irá gerar uma página de pesquisa  que inclui o arquivo .js que chama os formulários e o menu do site. A página contem também uma tag Div com a propriedade ID igual a form_pesquisa.
*  **Prioridade:** Essencial.

**RF011:** Gerar formulário de pesquisa.
*  **Descrição:** O programa irá gerar um  arquivo  java script que terá funções  que contem um formulário para cada tabela do modelo relacional, exceto as tabelas que representem dados multivalorados. Esses formulários serão inseridos numa tag que contenha o ID igual a form_cad localizado no corpo do HTML. A assinatura das funções criadas seguem um padrão form_cad_NOMEDATABELA.
*  **Prioridade:** Essencial.

**RF012:** Gerar Classes e Camadas .
*  **Descrição:** O programa irá gerar o código php organizado em camadas, são elas: fachada, regras de negócio e persistência. Também irá gerar as classes das entidades e a classe do banco de dados. Todos esses arquivos deverão ter seus métodos organizados de acordo com o sistema CRUD.
*  **Prioridade:** Essencial.

**RF013:** Gerar classes em PHP para cada tabela.
*  **Descrição:** O programa irá gerar, para cada tabela presente no modelo relacional, uma classe em PHP. Cada coluna da tabela será um atributo da classe, e caso a tabela possua atributos multivalorados, serão adicionados vetores com os mesmos.
*  **Prioridade:** Essencial.

**RF014:** Gerar camadas para o programa.
*  **Descrição:** O programa irá gerar as classes das camadas, em PHP, para organizar melhor a arquitetura do programa. Essas camadas são: Fachada, regra de negócio e persistência. Cada camada possui seus métodos específicos e atributos.
*  **Prioridade:** Essencial.

**RF015:** Gerar classe banco de dados.
*  **Descrição:** O programa irá gerar uma classe que contém todos os métodos para cadastrar, listar, atualizar e deletar dados no banco de dados MySql.
*  **Prioridade:** Essencial.