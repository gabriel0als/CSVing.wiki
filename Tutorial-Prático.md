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

## Instanciando o CSVing

Após definir as configurações, é necessário criar o objeto da classe principal CSVing, responsável por coordenar os componentes internos do framework.

```bash
$csving = new CSVing();
```

A instanciação cria o objeto que será utilizado para iniciar o processamento do arquivo.

## Processando o arquivo CSV

Com os objetos CSVConfig e CSVing criados, o processamento pode ser iniciado por meio do método process().

```bash
$csving->process($config, 'dados.csv');
```

O método recebe dois parâmetros:

* $config: objeto contendo as configurações definidas para o processamento.
* dados.csv: caminho do arquivo CSV que será processado.

A chamada ao método process() inicia o fluxo de processamento, utilizando as configurações fornecidas para orientar as operações realizadas sobre o arquivo.

## Exemplo completo

Abaixo está o código reunindo todas as etapas apresentadas neste tutorial:

```bash
<?php

require_once __DIR__ . '/vendor/autoload.php';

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

$csving = new CSVing();

$csving->process($config, 'dados.csv');
```

O exemplo consiste em:
1. Carregar o autoloader do Composer.
2. Criar as configurações de processamento com CSVConfig.
3. Instanciar a classe principal CSVing.
4. Chamar o método process(), informando as configurações e o arquivo CSV de entrada.

## Problemas comuns

| Problema | Possível solução |
|:---|:---|
| Arquivo CSV não encontrado | Verifique se o caminho está correto e se o arquivo existe |
| Classes não reconhecidas | Confira a inclusão do vendor/autoload.php e a configuração do autoload no Composer. |
| Campos interpretados incorretamente | Verifique se o delimitador configurado corresponde ao utilizado no arquivo. |
| Caracteres especiais ou pontuação incorretos | Confira a codificação do arquivo CSV e a configuração de encoding. |
| Configurações incorretas | Verifique a ordem dos parâmetros e os tipos de valores enviados ao construtor CSVing. |

## Conclusão

Neste tutorial, foram apresentados os procedimentos básicos para preparar a utilização do CSVing, definir suas configurações e iniciar o processamento de um arquivo CSV por meio da classe principal.

A partir dessa estrutura, o desenvolvedor poderá utilizar as funcionalidades do framework para tratar e transformar seus dados, de acordo com as configurações estabelecidas.

[[Voltar | Home]]