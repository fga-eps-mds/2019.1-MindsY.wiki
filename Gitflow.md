

Será adotado o [Gitflow](https://br.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) (com uma pequena adaptação) para gerenciar as branches do projeto. O **Gitflow Workflow** apenas define como e quando as branches vão se interagir.

A imagem abaixo faz um resumo da nomenclatura e da interação das branches:

<img src="/images/gitflow.png" width="500px">

---

### Develop e Master branches

A branch **master** é a padrão e guarda o histórico das releases oficiais. Todas as **tags** (com exceção de correção de *bug*) são geradas na master. A branch **develop** serve para fazer a integração das **features**.

Inicialmente deve-se criar a branch **master**. A partir dela, é criada a **develop**

```
$ git checkout -b develop
$ git push -u origin develop
```

### Feature Branches

As **features** são criadas a partir da **develop** e quando finalizadas são mergiadas de volta para a **develop** Elas nunca podem interagir diretamente com a master.

```
$ git checkout develop
$ git checkout -b feature_branch

```

Exemplos:

* feature/projeto-inicial
* feature/criacao-cliente


### Finalizando uma Feature Branch

Deve ser feito o merge da **develop** com a **feature**.

```
$ git checkout develop
$ git merge feature_branch
```

### Fizalizando um ciclo de Develop

Depois que todas as alterações tiveram na **develop** faz-se o merge com a **master** para a geração de uma futura versão.

```
$ git checkout master
$ git merge develop
```

### Hotfix branches

As **hotfix** servem para corrigir um *bug* (seja em produção ou homologação). Elas são criadas a partir de uma tag, é gerada uma versão a partir dela e depois é mergiada com a master e **develop**.

```
$ git checkout tag-0.0.1 -b hotfix-branch
$ git checkout master
$ git merge hotfix_branch
$ git checkout develop
$ git merge hotfix_branch
$ git branch -D hotfix_branch
```

Exemplos: 

* hotfix/correcao-falha-cadastro
* hotfix/correcao-autenticacao

---

### Referências

* [https://br.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow](https://br.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)











