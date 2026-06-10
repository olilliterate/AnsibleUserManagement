# FITP Ansible Management

## Who is this repository for?

This repository is for creating an ansible head along with configured workstations on UCL's Condenser platform for your faculty's IT needs

### Contents:



## Prerequisites

- Access to a tenancy on UCL's Condenser platform ([Apply for one on MyServices](https://myservices.ucl.ac.uk/))
- GIT (to clone the repository on your local machine)
- [Python 3](https://www.python.org/downloads/)
- [Kubernetes](https://kubernetes.io/releases/) (Ideally version 1.33 and above to ensure compatibility with Condenser)
- [Ansible](https://docs.ansible.com/projects/ansible/latest/installation_guide/intro_installation.html#installing-and-upgrading-ansible-with-pip)
- A cube config file placed in your ~/.kube directory. (You can download this from the Cluster management dashboard from UCL's Rancher Page)


## Installation:

- Git Clone this repository:
  ```bash
  git clone https://github.com/UCL-ARC/fitp-ansible-managment.git
  ```
- Navigate inside the cloned repository

- Install Python dependencies:
    ```bash
    pip install -r requirements.txt
    ```

## Configuring head_vars and workstation_vars
To configure your infrastructure to how you desire you need to edit the head_vars and workstation_vars files.


### head_vars.yaml
This file contains the parameters to configure your ansible head. Here is an overview of each one:
- k8s_namespace: the name of the tenancy you wish to deploy the ansible head
- vms
  - hostname: This is going to be the name of the ansible head you deploy
  - image
    - OS_version: This is the name of the flavour of linux you want your ansible head to use
    - code: This corresponds to the image code on the cluster. You can see all images by running:
      ```bash
      kubectl -n harvester-public get virtualmachinesimages
      ```
      The code is the string trailing the dash from the name field
    - OS_codename: This is the codename corresponding to your OS version. Use a search engine to find out what to put here
  - vm_ip: The desired local ip of your ansible head
  - gateway: This is the local ip of the network gateway
  - machine_values:
    - cpu: This is a number representing how many core you want the virtual machine to have
    - memory: This number is the amount of RAM allocated to your virtual machine in Gibibytes
    - volume_size: This string is the amount of storage you want on your main volume
  - user: Here you can create multiple users for your ansible head and configure their SSH keys
    - name: The name of the user
    - ssh_keys: A list of the SSH keys to be added to that user

### workstation_vars.yaml
This file contains the parameters need to configure the virtual workstations for your faculty. Here is an overview:
## Add a new YM

Add a new entry to the 'vms' list in 'vars.yaml':

```yaml
vms:
  - vm_name: <YOUR_VM_NAME>
    vm_ip: <VM_IP_ADDRESS>
    volume_size: <VOLUME_SIZE>
    ssh_keys:
      - <YOUR_SSH_KEY_1>
      - <YOUR_SSH_KEY_2>
```

Then run the playbook without the '--check':

```bash
ansible-playbok plays/myplay.yaml
```

## Remove a VM

Remove the entry from 'vars.yaml'. Note that this will not automatically delete the VM from the cluster - you will need to either remove the resources via your Rancher GUI, or with 'kubectl delete'.

## How It Works

1. The playbook loops over each VM defined in 'vars.yaml'.
2. for each VM, it renders the cloud-config (vm_cc.j2) Jinja2 template and applies the resulting Kubernetes secret.
3. It then renders the VM template (vm.j2) and applies it to the cluster.
4. Re-running the playbook against existing, unchanged VMs produces no changes.

##