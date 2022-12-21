# Setup Environment 

This project is used as the automation test suite for guest OS validation on vSphere, implemented with playbooks based on [Ansible](https://github.com/ansible/ansible) infrastructure and [Ansible collections](https://github.com/ansible-collections).
So that setting up the development environment of this project need to install an Ansible control node firstly.
For more information on how to install Ansible, please refer to this [Ansible doc](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html#control-node-requirements).

## Setup from scratch

Below sample steps on how to setup the environment from scratch are executed in Ubuntu 22.04.1 live server virtual machine, which is used as the Ansible control node or development host. Please adjust the commands according to the OS type or version you are using.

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
This started container can be used as the Ansible control node or development host, you can continue to execute the steps in following part “Contribute Changes” in this started container. Note: step 6 in below part is not needed.

# Contribute Changes

## Fork the Repository
There are 3 ways to fork a repository, please refer to this [github doc](https://docs.github.com/en/get-started/quickstart/fork-a-repo).
Below example is creating a new fork from web browser.

1. Login to github with your user account from web browser.
2. Go to project [ansible-vsphere-gos-validation](https://github.com/vmware/ansible-vsphere-gos-validation) page, click 'Fork' to get a copy of this repository as below.
<img width="447" alt="image" src="https://user-images.githubusercontent.com/41371902/208844173-7a69204e-63b2-4b4f-a3ae-09b70483cf57.png">

3. Login to the development host, open terminal and set your account's default identity.
```
$ git config --global user.email "you@example.com"
$ git config --global user.name "Your Name"
```
4. Clone the forked repository to your development host locally. Please refer to [this doc](https://docs.github.com/en/get-started/getting-started-with-git/about-remote-repositories#cloning-with-https-urls) and prepare your personal access token to be used for git, or use other authentication method for git.
```
$ git clone https://github.com/YOUR_NAME/ansible-vsphere-gos-validation.git
```
5. A new directory 'ansible-vsphere-gos-validation' is created and contains the source files, go to this directory, add upstream repository to your forked repository.
```
$ git remote add upstream https://github.com/vmware/ansible-vsphere-gos-validation.git
```
6. Check the remote repository settings.
```
$ git remote -v
origin	https://github.com/YOUR_NAME/ansible-vsphere-gos-validation.git (fetch)
origin	https://github.com/YOUR_NAME/ansible-vsphere-gos-validation.git (push)
upstream	https://github.com/vmware/ansible-vsphere-gos-validation.git (fetch)
upstream	https://github.com/vmware/ansible-vsphere-gos-validation.git (push)
```

## Make Changes

1. Go to project directory, e.g., '/home/test/ansible-vsphere-gos-validation/', install dependent Python packages and Ansible collections using requirements files.
```
$ pip install -r requirements.txt
$ ansible-galaxy install -r requirements.yml
```
2. Get the current branch status.
```
$ git branch
* main
```
3. Create a new development branch and checkout it, you can do the changes based on this branch, not on 'main' branch.
```
$ git checkout -b <branch name>
Switched to a new branch <branch name>
```
4. Make changes to the latest source code to fix issues or add new features. Then do testing on your changes. 
5. After testing passed, execute below commands to submit your changes. When Git prompts you for your password, enter your personal access token if you are using this authentication method.
```
# show changed files
$ git status

# add changed file to commit
$ git add <file> 

# create a new commit
$ git commit -s -m ‘commit description’

# submit the commits
$ git push origin <branch name> 
```

## Create Pull Request

1. After you push the commits, in an opened web browser, go to https://github.com/vmware/ansible-vsphere-gos-validation/pulls to create a new merge request with your commits. If your commit is not displayed in the ‘Pull requests‘ tab to indicate that you can create new pull request based on this commit, you can just click “New pull request” button as below:
<img width="400" alt="image" src="https://user-images.githubusercontent.com/41371902/208846475-ef470e1a-fc54-4518-a5d7-6bc7476c1fee.png">

2. Input and select the development branch in your repository as the compared one as below:
<img width="410" alt="image" src="https://user-images.githubusercontent.com/41371902/208846554-431d6fc3-054c-4ac9-bca6-3bec9a540217.png">

Improve the name of pull request, if there is corresponding issue to fix in the ‘Issues’ page, input ‘Fixes #issue number’ and describe how you fix this issue and the testing result.

3. After your pull request created, we’ll review the code change and run regression testing with this change. When testing passed and comments on the code change are resolved, we’ll approve and merge this pull request to the main branch.

## Docs for Reference

1. [Change logs](https://github.com/vmware/ansible-vsphere-gos-validation/blob/main/changelogs/changelog.yml) in each release.
2. [Common tasks list](https://github.com/vmware/ansible-vsphere-gos-validation/blob/main/common/README.md) for Linux/Windows VM Configuration or ESXi configuration.
3. [Configuration files](https://github.com/vmware/ansible-vsphere-gos-validation/blob/main/autoinstall/README.md) for guest OS automatic installation.
4. Test case development [guide](https://github.com/vmware/ansible-vsphere-gos-validation/blob/main/docs/TESTCASE_DEV_GUIDE.md).