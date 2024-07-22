### Vagrant Script to Provision 2 Nodes on Local VirtualBox with Nginx

## Prerequisites
- Vagrant: Ensure you have Vagrant installed. You can download it from Vagrant's [official site](https://www.vagrantup.com/).
- VirtualBox: Ensure you have VirtualBox installed. You can download it from VirtualBox's [official site](https://www.virtualbox.org/wiki/Downloads).

## Setup Instructions

### 1. Provisioning GKE Cluster and Cloud SQL Instance

1. Clone the repository:
    ```bash
    git clone <repo-url>
    cd <repo-directory>
    ```

2. Start and Provision the VMs:
    ```bash
    vagrant up
    ```
3. SSH into the Nodes (Optional)
To verify the setup or make any changes, you can SSH into the nodes.
   ```bash
    vagrant ssh <node-name>
    ```
4. Determine the IP Addresses of the Nodes
   ```bash
    ipconfig
   ```


# NOTE: You can modify the configuration to suite your desire

