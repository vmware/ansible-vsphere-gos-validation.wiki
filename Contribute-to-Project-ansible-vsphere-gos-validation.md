# Setup Environment 

This project is used as the automation test suite for guest OS validation on vSphere, implemented with playbooks based on [Ansible](https://github.com/ansible/ansible) infrastructure and [Ansible collections](https://github.com/ansible-collections).
So that setting up the development environment of this project need to install an Ansible control node firstly.
For more information on how to install Ansible, please refer to this [Ansible doc](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html#control-node-requirements).

## Setup from scratch

Below sample steps on how to setup the environment are executed in a Ubuntu 22.04.1 live server virtual machine, which is used as the Ansible control node or development host. Please adjust the commands according to the OS type or version you are using.

1. Make sure 'Python 3.9 or newer' is installed, e.g.,
```
$ python3 -V
Python 3.10.6
```
2. Install 'pip' if it’s not installed.
```
$ sudo apt-get install python3-pip
```
3. Install 'ansible-core', we recommend always install the latest ['ansible-core' release](https://pypi.org/project/ansible-core/), then install required Ansible collections with their latest releases in next part.
```
$ python3 -m pip install --user ansible-core
```
4. Check 'ansible-core' is installed, if 'ansible' command is not found, add it’s installation directory to the PATH, e.g. ''/home/test/.local/bin'.
```
$ ansible --version
ansible [core 2.14.1]
  config file = None
  configured module search path = ['/home/test/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /home/test/.local/lib/python3.10/site-packages/ansible
  ansible collection location = /home/test/.ansible/collections:/usr/share/ansible/collections
  executable location = /home/test/.local/bin/ansible
  python version = 3.10.6 (main, Nov  2 2022, 18:53:38) [GCC 11.3.0] (/usr/bin/python3)
  jinja version = 3.0.3
  libyaml = True
```

## Use docker image

Along with each [release](https://github.com/vmware/ansible-vsphere-gos-validation/releases) of this project, we also publish a docker image, which contains dependencies and the released source code of this project based on Photon OS. You can launch this docker image in a container to do testing or developing. Below sample steps on how to setup development environment in a container are executed in Ubuntu 22.04.1 live server virtual machine. Please adjust the commands according to the OS type and version you are using.

1. Make sure 'docker' is installed.
```
$ sudo snap install docker
$ sudo docker version
```
2. Pull the latest docker image of this project to local machine.
```
$ sudo docker pull projects.registry.vmware.com/gos_cert/ansible-vsphere-gos-validation:latest
```
3. Start a container with this docker image.
```
$ sudo docker run -it --privileged projects.registry.vmware.com/gos_cert/ansible-vsphere-gos-validation:latest
```
This started container can be used as the Ansible control node or development host, you can continue to execute the steps in following part “Contribute Changes” in this started container.
Note: step 6 in below part is not needed.