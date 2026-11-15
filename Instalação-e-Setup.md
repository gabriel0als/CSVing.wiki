# Guia de Instalação Rápida (Quick Start)

Este guia apresenta os requisitos necessários e o passo a passo para instalar e começar a utilizar o CSVing em um projeto PHP.



## Pré-requisitos

Antes de instalar o CSVing, certifique-se de que seu ambiente possui os seguintes programas:

| Ferramenta | Descrição | Instalação |
|:---|:---|:---:|
| **PHP** |  Linguagem necessária para executar o framework. Utilize uma versão compatível com os requisitos definidos pelo CSVing. | [Download](https://www.php.net/downloads) |
| **Composer** | Gerenciador de dependências do PHP, responsável por instalar o framework e carregar suas classes automaticamente. | [Download](https://getcomposer.org/download/) |
| **Git** *(opcional)* | Ferramenta de controle de versão. Não é obrigatória para a instalação convencional, pois o Composer consegue baixar o pacote diretamente do GitHub utilizando arquivos compactados. | [Download](https://git-scm.com/downloads) |


## Verificação do Ambiente

Após instalar as ferramentas, abra o **terminal** e execute os comandos abaixo para verificar se estão funcionando corretamente:

### Verificar o PHP

```bash
php -v
```

### Verificar o Composer

```bash
composer --version
```

### Verificar o Git (opcional)

```bash
git --version
```

Se os comandos retornarem as versões instaladas, o ambiente está preparado. Caso algum comando não seja reconhecido, é possível que a ferramenta não tenha sido instalada corretamente.

## Inicializando o projeto PHP

Primeiramente, entre na pasta do projeto que utilizará o CSVing.
Abra o terminal e execute:  
composer init  
Esse comando criará o arquivo composer.json, responsável por armazenar as configurações e dependências do projeto.

## Instalando o CSVing

Abra o arquivo composer.json criado anteriormente e adicione a seguinte configuração:
{  
    "repositories": [  
        {  
            "type": "vcs",  
            "url": "https://github.com/gabriel0als/CSVing"  
        }  
    ]  
}  

Após salvar o arquivo, execute o comando:  
composer require gabriel0als/csving:dev-main

Pronto! O Composer baixará o framework e disponibilizará suas classes dentro da pasta vendor/.

O Composer também criará ou atualizará o arquivo composer.lock, que registra as versões das dependências instaladas.

## Preparando o projeto para utilizar o CSVing

Após a instalação, o framework estará disponível para ser utilizado no projeto.

Para permitir que o PHP reconheça suas classes, é necessário carregar o autoloader disponibilizado pelo Composer. Esse carregamento é realizado por meio do arquivo vendor/autoload.php.

Dessa forma, as classes do CSVing poderão ser acessadas pelo projeto sem a necessidade de utilizar require_once individualmente para cada arquivo do framework.

O CSVing utiliza uma estrutura orientada a objetos. Isso significa que o desenvolvedor poderá instanciar uma classe do framework e utilizar seus métodos, fornecendo como parâmetros os arquivos CSV e as configurações desejadas para o processamento.

Entre as configurações disponíveis estão opções de delimitadores, tratamento de valores vazios, remoção de espaços e outras regras de transformação.

## Finalização

Com os procedimentos anteriores concluídos, o CSVing estará instalado e integrado ao ambiente PHP, estando pronto para ser utilizado.

Para aprender a instanciar as classes, fornecer configurações e executar o processamento de um arquivo CSV, consulte a próxima página:

[4 - Tutorial Prático: Meu Primeiro Projeto](https://github.com/gabriel0als/CSVing/wiki/Instala%C3%A7%C3%A3o-e-Setup/4---Tutorial-Pratico)

Nela será apresentado um exemplo de utilização do CSVing, demonstrando seu funcionamento e as principais etapas de processamento de um arquivo.

## Inicializando o projeto PHP

[[Voltar | Home]]


