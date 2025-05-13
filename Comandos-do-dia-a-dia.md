**Comandos do dia a dia**

[Dominando o Ansible: um guia passo a passo simplificado](https://medium.com/@thiago.mourao.dev/dominando-o-ansible-um-guia-passo-a-passo-simplificado-83bf5c3341c0) <br>


**Outros**

Verificar se um pacote programa estar instalado em um grupo de servidores chamado "servidores" <br>
você pode substituir servidores por o nome de um único servidor e yum pelo nome de outro pacote
- ansible [servidores] -m package -a "name=[yum] state=present"

Executar um Playbook <br
- ansible-playbook [Nome_do_play_book.yml]

Instalar nginx <br
- ansible [servidores] -m package -a "name=nginx state=present" -b

Iniciar serviço  nginx <br>
- ansible [servidores] -m systemd -a "name=nginx state=started" -b

Parar serviço  nginx <br>
- ansible [servidores] -m systemd -a "name=nginx state=stopped" -b

Desinstalar nginx <br>
- ansible [servidores] -m package -a "name=nginx state=absent" -b

