## Empresa

Conheça um pouco mais sobre a Escodoo: [A Empresa](https://www.escodoo.com.br/aboutus)


## Ecossistema Odoo/OCA

* [Odoo](https://github.com/odoo/odoo)
* [OCA](https://github.com/oca)
* [Localização OCA/l10n-brazil](https://github.com/oca/l10n-brazil)
* [Biblioteca erpbrasil](https://github.com/erpbrasil)

## Contribuindo com o Odoo

* [OCA](https://github.com/OCA/l10n-brazil/blob/12.0/CONTRIBUTING.md)
* [OCA Guidelines](https://github.com/OCA/odoo-community.org/blob/master/website/Contribution/CONTRIBUTING.rst)
* [Coding Guidelines](https://www.odoo.com/documentation/14.0/developer/misc/other/guidelines.html)
* [Git Guidelines](https://www.odoo.com/documentation/14.0/contributing/development/git_guidelines.html)
* [Tradução OCA](https://odoo-community.org/page/translate)
* [Tradução Odoo](https://github.com/odoo/odoo/wiki/Translations)
* [OCA CLA](https://odoo-community.org/page/cla)
* [OCA Contribuindo com Código](https://odoo-community.org/page/code)


## Primeiro dia na empresa

### Geral (WIP)

* Criação de conta no GitHub
* [Assinatura da CLA](https://odoo-community.org/about/cla)
* Começar a seguir projetos da OCA como https://github.com/oca/l10n-brazil
* Criar conta no telegram
* Entrar nos grupos Odoo do Telegram

### Se você trabalha no desenvolvimento

* [Estagiários devem começar por aqui](https://github.com/Escodoo/escodoo.github.io/wiki/Jornada-do-Desenvolvedor)

## Informações sobre o Odoo

* [Fórum Odoo](https://www.odoo.com/pt_BR/forum/help-1)
* [Documentação](https://www.odoo.com/documentation/14.0/)
* [Documentação Usuário](https://www.odoo.com/documentation/14.0/applications.html)
* [Documentação Desenvolvedor](https://www.odoo.com/documentation/14.0/developer.html)
* [Documentação Instalação e Manutenção](https://www.odoo.com/documentation/14.0/administration.html)
* [Valoração de Inventário no Odoo](https://www.odoo.com/documentation/14.0/applications/inventory_and_mrp/inventory/management/reporting/inventory_valuation_config.html)
* [Contabilização Odoo](https://www.odoo.com/documentation/user/14.0/accounting/overview/main_concepts/memento.html)
* [valuation_methods_anglo_saxon](https://www.odoo.com/documentation/user/11.0/inventory/management/reporting/valuation_methods_anglo_saxon.html)
* [valuation_methods_continental](https://www.odoo.com/documentation/user/11.0/inventory/management/reporting/valuation_methods_continental.html)
* [Cybrosys Odoo Books](https://www.cybrosys.com/odoo/odoo-books/)
* [Importação e Exportação de Dados via Odoo](https://www.odoo.com/documentation/14.0/applications/general/export_import_data.html)


## Canais You Tube
* [Odoo](https://www.youtube.com/c/Odooapps)
* [OCA](https://www.youtube.com/c/OdooCommunity)
* [Odoo Mates](https://www.youtube.com/c/OdooMates)
* [Cybrosys](https://www.youtube.com/user/cybroproduct)
* [Escodoo](https://www.youtube.com/c/Escodoo)

## Cursos
* [Getting Started](https://www.odoo.com/slides/getting-started-15)
* [Features and global settings](https://www.odoo.com/slides/features-and-global-settings-34)
* [CRM](https://www.odoo.com/slides/crm-16)
* [Accounting](https://www.odoo.com/slides/accounting-19)
* [Sales](https://www.odoo.com/slides/sales-17)
* [Purchase](https://www.odoo.com/slides/purchase-23)
* [Invoicing](https://www.odoo.com/slides/invoicing-18)
* [Project and Timesheet](https://www.odoo.com/slides/project-and-timesheets-21)
* [Inventory](https://www.odoo.com/slides/inventory-24)
* [MRP](https://www.odoo.com/slides/mrp-29)
* [Website](https://www.odoo.com/slides/website-25)
* [E-Commerce](https://www.odoo.com/slides/ecommerce-26)
* [Events](https://www.odoo.com/slides/events-63)
* [Human Resources](https://www.odoo.com/slides/human-resources-32)
* [Business Cases](https://www.odoo.com/slides/business-cases-37)
* [Onboarding Accounting](https://www.odoo.com/pt_BR/slides/onboarding-accounting-67)

## Leituras Diversas
### Python

### Git
* http://git-scm.com/docs/gittutorial
* https://github.com/PauloGoncalvesBH/treinamento-git
* https://rogerdudler.github.io/git-guide/index.pt_BR.html

### Odoo
* [Instalação Odoo](https://www.odoo.com/documentation/14.0/administration/install/install.html)
* [Working with domain and polish notations](https://www.surekhatech.com/blog/working-with-domain-and-polish-notations-in-od-1)

### OCA
* [Happy New Year to our OCA Community!](https://odoo-community.org/blog/the-oca-blog-1/post/happy-new-year-to-our-oca-community-115)

## Ferramentas

### Desenvolvimento
* [pycharm](https://www.jetbrains.com/pycharm/)
* [pre-commit](https://pre-commit.com/)
* [git-aggregator](https://github.com/acsone/git-aggregator)
* [escodoo-bobtemplates](https://github.com/Escodoo/bobtemplates.odoo)
* [escodoo-maintainer-tools](https://github.com/Escodoo/maintainer-tools)
* [oca-addons-repo-template](https://github.com/OCA/oca-addons-repo-template)
* [OdooTerminal](https://github.com/Tardo/OdooTerminal)
* [Doodba](https://github.com/Escodoo/escodoo.github.io/wiki/Doodba)

### Doodba
* [Uso diário](https://github.com/Tecnativa/doodba-copier-template/blob/main/docs/daily-usage.md)

#### Preparando Host

```
sudo apt update
sudo apt upgrade
```

```
sudo apt install apt-transport-https ca-certificates curl software-properties-common
```

```
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```

```
sudo echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

```
sudo apt update
```

```
sudo apt-cache policy docker-ce
```

```
sudo apt install docker-ce docker-compose python3-pip python3-venv
```

```
python3 -m pip install --user pipx
```

```
export PATH=$PATH:/home/escodoo/.local/bin
```

```
pipx install invoke
```

```
pipx install pre-commit
```

```
pipx install copier
```

```
pipx ensurepath
```

Se seu usuário não for o root, execute a linha abaixo e reinicie a maquina.

```
sudo usermod -aG docker $(whoami)
```

#### Rodando o Copier

```
copier copy https://github.com/Escodoo/doodba-copier-template /path/project_name --UNSAFE
```
Exemplo domains_prod e domains_test
```
domains_prod:
-   cert_resolver: le
    entrypoints:
    - websecure
    hosts:
    - escodoo.com.br
    - www.escodoo.com.br
    redirect_to: escodoo.com.br
domains_test:
-   hosts:
    - test1.escodoo.com.br
    - test2.doodba.escodoo.com.br
```

#### Iniciando Serviços Docker

```
cd /path/project_name
```

```
invoke develop
```

```
invoke img-build
```

```
invoke git-aggregate
```

```
docker-compose run odoo -i l10n_br_coa,l10n_br_account --stop-after-init
```

```
docker-compose run odoo -i l10n_br_coa_simple,l10n_br_coa_generic --stop-after-init
```

```
docker-compose run odoo -i l10n_br_sale,l10n_br_purchase,l10n_br_zip,l10n_br_resource --stop-after-init
```

```
invoke preparedb
```

```
invoke start
```

#### Acessando os Serviços

Para acessar os serviços, informe a URL correspondente. Note que a numeração da porta varia conforme a versão do Odoo. Por exemplo, para a versão 14.0 do Odoo, a porta é 14069; já para a versão 16.0, a porta é 16069.

* Acessando Odoo: https://localhost:14069

* Acessando Mailhog: https://localhost:14025 - [Saiba mais](https://github.com/mailhog/MailHog)

* Acessando pgweb: https://localhost:14081 - [Saiba mais](https://github.com/sosedoff/pgweb)

* Acessando wdb: https://localhost:14984 - [Saiba mais](https://github.com/Kozea/wdb)

#### Backups

Backups are only available in the production environment. They are provided by
[docker-duplicity](https://github.com/Tecnativa/docker-duplicity). The structure of the
backed up folder:

```
├── prod.sql
└── odoo/
    ├── addons/
    └── filestore/
        └── prod/
            ├── ...
            └── ...

```

To make backup immediatly execute following command:

```sh
# Executes all jobs scheduled for daily run.
# With default configuration it's equal to making full backup
docker-compose -f prod.yaml exec backup /etc/periodic/daily/jobrunner
```

To restore backup:

```sh
# stop odoo if it's running
docker-compose -f prod.yaml stop odoo

# start backup and db
docker-compose -f prod.yaml up -d backup

# switch to some version
docker-compose -f prod.yaml exec backup restore --time TIME_IN_BACKUP_NAME --force

# ⚠️ DELETE PRODUCTION database
docker-compose -f prod.yaml exec backup dropdb DATABASENAME

# create new empty database
docker-compose -f prod.yaml exec backup createdb DATABASENAME

# restore database
docker-compose -f prod.yaml exec backup sh -c 'psql -f $SRC/$PGDATABASE.sql'

# start odoo
docker-compose -f prod.yaml up -d
```

### Mapeamento e Modelagem
* [Cawemo - BPMN](https://cawemo.com/)
* [Miro - Lousa Digital](https://miro.com/)

## Comunidade
* [Telegram OCA/l10n-brazil](https://t.me/odoobrazil)

## Repositórios Escodoo - Procedimentos
* [Repositórios Escodoo](https://github.com/Escodoo/escodoo.github.io/wiki/Reposit%C3%B3rios-Escodoo)

## Uso diário
* [Uso diário](https://github.com/Escodoo/escodoo.github.io/wiki/Uso-Di%C3%A1rio)

### Desenvolvimento

#### Padrão nome de repositório e módulos de clientes
```
cliente-addons
- cliente_hr_custom
- cliente_crm_custom
- cliente_sale_invoice_plan_custom
```

#### Padrão de nome de campos

##### Modelo Herdado
```
class HrEmployee(models.Model):

    _inherit = "hr.employee"

    cliente_seniority_id = fields.Many2one(
        comodel_name="cliente.hr.employee.seniority",
        string='Seniority'
    )
    cliente_level = fields.Integer(string="Level")
```

##### Novo Modelo
```
class ClienteHrEmployeeSeniority(models.Model):

    _name = "cliente.hr.employee.seniority"
    _description = "Employee Seniority"
    _order = 'sequence'

    sequence = fields.Integer(name='Sequence', required=True)
    code = fields.Char(name='Code', required=True)
    name = fields.Char(name='Name', required=True, translate=True)
```


