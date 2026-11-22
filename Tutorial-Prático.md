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