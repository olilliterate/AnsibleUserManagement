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

## Configuring your infrastructure
To configure your infrastructure to how you desire you need to edit the `infrastructure_vars.yaml` file.


### Overview of variables

- k8s_namespace: The name of the tenancy you wish to deploy the ansible head
- gateway: The local ip of the network gateway

- ssh_path: Where you want to save the generated SSH keys on the ansible head

- ssh_key: The path to the private key to access the ansible head


- image
    - OS_version: This is the name of the flavour of linux you want your ansible head to use
    - code: This corresponds to the image code on the cluster. You can see all images by running:
      ```bash
      kubectl -n harvester-public get virtualmachinesimages
      ```
      The code is the string trailing the dash from the name field
    - OS_codename: This is the codename corresponding to your OS version. Use a search engine to find out what to put here

- machine_values: (Currently both these values apply to both the ansible head and the workstations provisioned from it)
  - cpu: This is a number representing how many core you want the virtual machine to have
  - memory: This number is the amount of RAM allocated to your virtual machine in Gibibytes
  - volume_size: This string is the amount of storage you want on your main volume

- workstations/ansiblehead
  - name: This is going to be the name of the vm deployed

  - ip: The desired local ip of your vm

  - user: Here you can create multiple users for your vm and configure their SSH keys
    - name: The name of the user
    - ssh_keys: A list of the SSH keys to be added to that user
    - sudoer: Does the user have sudo permissions (workstations only)



### Add a new workstation

Add a new entry to the 'workstations' list in 'infrastructure_vars.yaml':

```yaml
workstations:
  - name: <YOUR_VM_NAME>
    ip: <VM_IP_ADDRESS>
    users:
      - name: <USER'S_NAME>
        sudoer: <BOOL>
        ssh_keys:
          - <YOUR_SSH_KEY_1>
          - <YOUR_SSH_KEY_2>
```

## Executing the playbook

After you have made changes to the `infrastructure_vars.yaml` to match your desired outcome run the following inside the cloned repository

```bash
ansible-playbook plays/ansible_head.yaml
```

## Removing a VM

To remove a machine you will need to either remove the resources via your Rancher GUI, or with by using kubectl.

