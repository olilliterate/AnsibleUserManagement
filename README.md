# FITP Ansible Management

Provisions and configures KubeVirt virtual machines on Condenser. VMs are defined as variables and deployed via Jinja2-templated Kubernetes manifests.

## Prerequisites

- Python 3
- Ansible
- ~/.kube/config (with access to the target cluster)
- Python dependencies:
    ```bash
    pip install -r requirements.txt
    ```

## Project Structure

```
fitp-ansible-management/
├── README.md
├── plays
│   └── myplay.yaml
├── requirements.txt
├── tasks
│   ├── deploy_cc.yaml
│   └── deploy_vm.yaml
├── templates
│   ├── vm.j2
│   └── vm_cc.j2
├── vars.yaml
├── vm.yaml
└── vm_cc.yaml
```

## Usage

### Dry Run

Preview changes without applying them:

```bash
ansible-playbook plays/myplay.yaml --check
```

### Add a new YM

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

### Remove a VM

Remove the entry from 'vars.yaml'. Note that this will not automatically delete the VM from the cluster - you will need to either remove the resources via your Rancher GUI, or with 'kubectl delete'.

## How It Works

1. The playbook loops over each VM defined in 'vars.yaml'.
2. for each VM, it renders the cloud-config (vm_cc.j2) Jinja2 template and applies the resulting Kubernetes secret.
3. It then renders the VM template (vm.j2) and applies it to the cluster.
4. Re-running the playbook against existing, unchanged VMs produces no changes.

##