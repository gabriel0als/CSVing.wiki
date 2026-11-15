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

Primeiramente, entre na pasta do projeto que utilizará o CSVing. Depois, abra o terminal e execute:

```
composer init
```


Esse comando criará o arquivo composer.json, responsável por armazenar as configurações e dependências do projeto.

## Instalando o CSVing

Abra o arquivo composer.json criado anteriormente e adicione a seguinte configuração:
```
{  
    "repositories": [  
        {  
            "type": "vcs",  
            "url": "https://github.com/gabriel0als/CSVing"  
        }  
    ]  
}
```

Após salvar o arquivo, execute o comando:
```
composer require gabriel0als/csving:dev-main
```

Pronto! O Composer baixará o framework e disponibilizará suas classes dentro da pasta ```vendor/```.

## Preparando o projeto para utilizar o CSVing

Após a instalação, o framework estará disponível para ser utilizado no projeto.

Após a instalação, o framework estará disponível para ser utilizado no projeto.

O Composer disponibiliza o arquivo vendor/autoload.php, responsável por carregar automaticamente as classes do CSVing, dispensando a inclusão manual de cada arquivo PHP por meio de require_once.

O CSVing possui uma estrutura orientada a objetos, permitindo que o desenvolvedor utilize suas funcionalidades por meio da instanciação de classes e da chamada de seus métodos.

A utilização prática dessas funcionalidades, incluindo a configuração e a execução do processamento de arquivos CSV, será apresentada na próxima página.

## Finalização

Com os procedimentos anteriores concluídos, o CSVing estará instalado e integrado ao ambiente PHP, estando pronto para ser utilizado.

Para aprender a instanciar as classes, fornecer configurações e executar o processamento de um arquivo CSV, consulte a página:

[Tutorial Prático](https://github.com/gabriel0als/CSVing/wiki/Instala%C3%A7%C3%A3o-e-Setup/Tutorial-Pratico)

Nela será apresentado um exemplo de utilização do CSVing, demonstrando seu funcionamento e as principais etapas de processamento de um arquivo.

## Inicializando o projeto PHP

[[Voltar | Home]]


