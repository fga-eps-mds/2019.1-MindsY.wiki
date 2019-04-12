|Data|Versão|Descrição|Autor|
|----|------|---------|-----|
|11/04/2019|1.0.0|Primeira versão do documento|Amanda Pires e Filipe Dias|

## Tutorial básico sobre Git

<p align="center">
    <img src="https://www.add-for.com/wp-content/uploads/2017/01/octocat-wave-dribbble.gif" width=200px>
</p>

Resumidamente, Git é um mini-sistema de arquivos com algumas poderosas ferramentas construídas em cima dele.

Para trabalhar com o Git, você precisa tê-lo em sua máquina, e para isso instale com um dos seguintes comandos:

### Instalação

* Debian/Ubuntu

```
$ apt-get install git
```

* Fedora(até o 21)

```
$ yum install git
```
* Fedora(a partir do 22)

```
$ dnf install git (Fedora 22 and later) 
```

[Outros](https://git-scm.com/download/linux)

### Iniciando com o Git

Para começar a contribuir com um projeto que já esteja versionado em algum repositório Git, basta baixá-lo para sua máquina com o seguinte comando:

``` 
$ git clone <url-projeto>
```

Verficar todas as ***branchs*** do projeto:

```
$ git branch -a
```

Criando uma nova branch:

```
$ git checkout -b <nome-branch>
```

Deletando localmente a branch criada:

1. Faça checkout em outra branch

```
$ git checkout <outra-branch>
```

2. Delete a branch desejada:

```
$ git branch -D feature
```

Deletando remotamente (do GitHub por exemplo) uma branch existente:

```
$ git push --delete origin <branch-name>
```

Obter do repositório remoto as modificações de uma branch:

```
$ git pull origin <branch-name>
```
OBS: Esse comando já faz o merge quando necessário.

Fazer um merge entre branchs locais:

```
$ git merge <branch-desejada>
```

Verificar o status do repositório local, se desejar ver se existem alterações:

```
$ git status
```

Para monitorar arquivos (adicionar arquivos para comitar):

```
$ git add <nome-arquivo>
```

OBS: Depois que um arquivo é adicionado, ele passa a ser monitorado pelo git, e então executando o comando git status, o arquivo passa a ser visto em alterações para ser comitadas.

Para comitar as alterações:

```
$ git commit -m"Mensagem do commit"
```

Para comitar pareado:

1.

```
$ git commit
```

2. Aperta ENTER

3. Adicione a mensagem do commit e na linha debaixo quem vai comitar pareado com você:

Ex:

Mensagem do commit 

Co-authored by: id-github <email-da-pessoa.exemplo>

Para adicionar o commit ao repositório remoto:

```
$ git push origin <branch-name>
```

**DEVE-SE UTILIZAR O [GITFLOW](./Gitflow).**

-----

### Referências

> 1. https://git-scm.com/book/pt-br/v1/Git-Essencial-Gravando-Altera%C3%A7%C3%B5es-no-Reposit%C3%B3rio
> 2. https://git-scm.com/download/linux