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

## Inicializando o projeto PHP

[[Voltar | Home]]


