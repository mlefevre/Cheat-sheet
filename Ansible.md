### Différents outils liés à Ansible

#### ansible
Permet d'exécuter une `task`unique ou bien tout un playbook sur un ensemble de cibles.

* `ansible -i inventories/vars.yml  -i awx_inventories/BOS_vCloud_dev_controller.yml -m debug -a var=basevar all`
  →→ permet de **visualiser** la valeur de la variable `basevar` pour **toutes** les machines reprises dans l'inventaire `BOS_vCloud_dev_controller`

#### ansible-inventory
Montre les informations relatives à un inventaire

* `ansible-inventory -i awx_inventories/BOS_vCloud_dev_controller.yml -i inventories/vars.yml --list`
  → permet de lister les valeurs prise par **toutes** les variables pour les machines contenues dans l'inventaire BOS_vCloud_dev_controller

#### ansible-lint
outil lint pour ansible

* `ansible-lint`
  →→ analyse la syntaxe des yaml du projet.

### Implémentation Paradigm
Création d'un nouveau playbook. (doc : https://pe-docs.prd.cirb.lan/awx/configuration.html#_4_job_templates)
Pour être accessible à partir de AWX, un nouveau playbook créé dans un projet ansible ^[ par exemple https://bitbucket.irisnet.be/projects/TXCHAN/repos/ansible/browse/playbooks/install_txchback.yml ] doit être renseigné dans le fichier environments/production/terraform.tfvars du repo terraform-awx
Exemple : 


Réflexions : 
* Problématique de l'installation / utilisation de Ansible àpd Windows/WSL/devbox