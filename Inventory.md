**Inventory**

[Entendendo o Inventário Ansible: Gerenciando e Organizando Sua Infraestrutura](https://nerdexpert.com.br/entendendo-o-inventario-ansible-gerenciando-e-organizando-sua-infraestrutura/) <br>

**Outros**

Listar todos os servidores e ativos
- ansible all --list

Listar todos os servidores e ativos no formato Json
- ansible-inventory -l

Exibir detalhes e configurações de um servidor ou grupo de servidor 
- ansible [server1] -m setup 

Filtrar a configurações de um servidor ou grupo de servidor usando -filter <br>
[[Obs:]] você pode usar expressões regulares tipo começar com **a ou conter *path* <br>
[[Obs:]] no exemplo abaixo usamos o * para retornar tudo que conter a palavra **ansible_distribuition** <br>
[[Obs:]] O resultado será a distribuição do sistema** <br>

- ansible [server1] -m setup -a "filter=ansible_distribuition*"