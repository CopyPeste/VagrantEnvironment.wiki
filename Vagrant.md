## What is vagrant ?

Vagrant is a very useful tool enabling developers to create and duplicate environments thanks to a configuration file based on a ruby syntax. Vagrant environments are basically virtual machines running with a headless provider.

=> https://www.vagrantup.com/docs/


The Vagrantfile, a file with a ruby syntax, contains instructions to create and/or provision one or more machines.A Vagrant Environment is a location where there is a .vagrant directory.


***

## Memo

Vagrant up => to instanciate a virtual machine described in a vagrantfile

Vagrant halt => to halt a machine

Vagrant destroy => to destroy a virtual machine (in the provider only. The .vagrant directory is not being removed)

Vagrant ssh => to open a ssh session to the VM of the current Vagrant Env. If there are multiple VM in the environment, the user must specify the machine : "vagrant ssh my_pretty_little_vm"

Vagrant global-status => a very useful command, whenever you're lost outside your vagrant environment and you cannot find it OR you're too lazy to cd until the env but you have to use this env machine(s) (power on/off, ssh, provision...). The command output is a list of machines ordered by their vagrant-id and describing their location and status. Thus you can operate on a machine typing « vagrant [command] [machine-id] » (for instance : "vagrant ssh 0e1df3")

If you need any help with vagrant commands... vagrant help!
