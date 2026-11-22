# Tutorial Pratico - Meu primeiro projeto

Este tutorial demonstra como utilizar o CSVing após sua instalação, apresentando a criação das configurações, instanciação das classes e execução do processamento de um arquivo CSV.

## Preparando o projeto

Após instalar o CSVing, crie um arquivo PHP no diretório do seu projeto, como index.php.

Para permitir o carregamento automático das classes do framework, inclua o autoloader do Composer:  

```bash
<?php
require_once __DIR__ . '/vendor/autoload.php';
```

O autoload.php permite que as classes do CSVing sejam carregadas automaticamente, sem a necessidade de incluir individualmente cada arquivo PHP.

## Configurando o processamento

O CSVing utiliza a classe CSVConfig para definir as configurações que serão utilizadas durante o processamento do arquivo.

Seu construtor __construct() recebe os seguintes parâmetros, nesta ordem:

| Parâmetro | Tipo | Descrição |
|:---|:---|:---:|
| $delimiter |  string | Caractere utilizado para separar os campos do CSV. |
| $enclosure| string | Caractere utilizado para delimitar os dados, geralmente aspas duplas. |
| $encoding | string | Codificação utilizada no arquivo, como UTF-8. |
| $remove_whitespace | bool | Define se os espaços necessários devem ser removidos. |
| $required_columns | array | Lista de colunas obrigatórios no arquivo. |
| $column_types | array | Define o tipo de dado esperado para cada coluna. |

Para criar o objeto de configuração, utilize:
```bash
$config = new CSVConfig(
    ';',
    '"',
    'UTF-8',
    true,
    ['Nome', 'Idade'],
    [
        'Nome' => 'string',
        'Idade' => 'integer'
    ]
);
```

Neste exemplo, o arquivo CSV utiliza ; como delimitador, aspas duplas para delimitar campos e codificação UTF-8.

Também foi definido que os espaços desnecessários devem ser removidos, as colunas Nome e Idade são obrigatórias e seus dados devem seguir os tipos especificados.

**Atenção:** os parâmetros devem ser informados na ordem apresentada, pois o construtor utiliza argumentos posicionais.