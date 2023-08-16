## Criando novo repositório

```
copier copy gh:oca/oca-addons-repo-template ./path/repo-name
```
Acesse Settiungs/Security/Secrets and Variables/Actions e crie dois secrets:
* CODECOV_TOKEN
* GIT_PUSH_TOKEN (este é utilizado para gerar o arquivo .pot dos módulos

## Criando uma branch vazia

```
oca-migrate-branch-empty -p stock-addons -t Escodoo -e <email@email.com.br> 12.0 14.0
```

