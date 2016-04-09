## What is vagrant ?

Vagrant is a very useful tool enabling developers to create and duplicate environments thanks to a configuration file based on a ruby syntax. Vagrant environments are basically virtual machines running 
Le vagrantfile : syntaxe ruby, a la manière d’un dockerfile ou d’un makefile, contient des instructions pour créer une ou plusieurs machines

Environnement vagrant : tout emplacement du filesystem est considéré comme environnement vagrant dès l’instant où il s’y trouve un vf

Cloud hashicorp : cloud où l’ont peut trouver des boxes (equivalent à des iso). Un moteur de recherche est disponible à l’adresse https://atlas.hashicorp.com/boxes/search

Provisionning : fournir à la VM une configuration prédéfinie dans des fichiers. Dans l’idéal, cette opération se fait automatiquement.

Commandes usuelles :

Vagrant up => instanciation de la machine

Vagrant halt => extinction d’une vm

Vagrant destroy => destruction d’une vm

Vagrant ssh => ssh sur la vm de l’environnement où on se trouve (dans le cas d’un vf multimachines, il faut spécifier le nom de la machine sur lequel porte l’opération)

Vagrant global-status => utile lorsqu’on est hors de l’environnement vagrant et que l’on souhaite effectuer des opérations (alluamges, extinction, ssh…) sur des machines. Le résultat de cette commande est une liste dans laquelle on trouve l’id associé à chaque machine ainsi que l’emplacement de son environnement. On peut donc se servir de l’id en faisant par ex « vagrant ssh [machine-id] » (fonctionnement identique à docker)

Un helper s’affiche lorsque l’on ne donne aucun argument à la commande vagrant

Networking :

Par défaut, vagrant créé une interface NAT sur les VMs. Celle-ci sert au provisionning (sans NAT, impossible de ssh sur la vm et de la configurer de façon automatisée)

http://daemonforums.org/showthread.php?t=8785