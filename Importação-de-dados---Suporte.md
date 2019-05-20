## Leitura Obrigatória antes de Importar dados pela primeira vez.

* [How to import data into Odoo](https://www.odoo.com/documentation/user/11.0/general/base_import/import_faq.html)
* [Tips and Tricks - Import data](https://www.odoo.com/pt_BR/slides/slide/import-export-and-mass-update-tips-and-tricks-472)

Dicas da Escodoo:
* Importar colunas que não possuem referência externa primeiro (colunas text, date, integer)
* A primeira importação realizar apenas com campos obrigatórios.
* Sempre manter o Id Externo.
* Utilizar a ferramenta abaixo quando você entender bem os conceitos de importação de dados.

## Ferramentas a se usar depois de familiarizado com a importação de dados.

A ferramenta abaixo serve para importar grandes arquivos csv de dados, mudar parametros "worker" e "size" ajudam a melhorar performance e resolver problemas de concorrência.
* Importação de dados otimizada - [odoo_csv_import](https://github.com/Trust-Code/odoo_csv_import)

Para importação mais complicadas, onde por exemplo não possuímos IdExterno podemos usar o módulo a seguir:
* [Módulo de importação dinâmica](https://github.com/Trust-Code/trustcode-addons/tree/11.0/dynamic_csv_importer)

