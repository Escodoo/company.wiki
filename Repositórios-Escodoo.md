## Criando novo repositório

```
copier copy gh:oca/oca-addons-repo-template ./path/repo-name
```
Acesse Settiungs/Security/Secrets and Variables/Actions e crie dois secrets:
* CODECOV_TOKEN (obtenha o token acessando o repositório pelo https://app.codecov.io/gh/Escodoo)
* GIT_PUSH_TOKEN (este é utilizado para gerar o arquivo .pot dos módulos)


## Exportando GITHUB_TOKEN
```
export GITHUB_TOKEN=seutoken
```

## Criando uma branch vazia
```
oca-migrate-branch-empty -p stock-addons -e marcel.savegnago@gmail.com -t Escodoo 12.0 14.0
```

## Criando Issue de Migração
```
oca-create-migration-issue -p stock-addons -e marcel.savegnago@gmail.com -t Escodoo 12.0 14.0
```

Depois de criar uma branch vazia, execute o copier dentro da pasta para que os arquivos do template do repositório sejam criados.

