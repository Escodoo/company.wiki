## Doodba

* Inicializando uma base de dados, Instalação e Atualização de Módulos

* [Uso Diário Doodba Original](https://github.com/Tecnativa/doodba-copier-template/blob/main/docs/daily-usage.md)

### Inicializando uma base de dados
```
docker-compose -f prod.yaml run --rm odoo --stop-after-init -i base
```

### Instalando módulos via linha de comando
```
docker-compose -f prod.yaml run --rm odoo --stop-after-init -i l10n_br_coa_generic,l10n_br_account
```

### Instalando módulos via linha de comando
```
docker-compose -f prod.yaml run --rm odoo --stop-after-init -u l10n_br_account
```


