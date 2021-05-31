## Prepare instance
1. Upload OBPEE VM image (.ova file) to OCI Object Storage
1. Create Custom Images from Object Storage
1. Create and Configure VCN and Subnet
    - **Note**: *By default Docker Swarm uses a default address pool 10.0.0.0/8 for global scope (overlay) networks.* So please use non overlapping CIDR for subnet, such as 11.0.0.0/8
    - For dev/test environment, configure the Security List of the Subnet to:
      - Allow all protocols from all sources (0.0.0.0/0) in Ingress Rules &
      - Allow all protocols to all destinations (0.0.0.0/0) in Egress Rules
1. Create VM from the prepared of Custom Images 
  - Suggested compute shape: **4 OCPUs**, 32GB memory

## Configure VM Network to Allow Direct SSH

1. Create a instance Console Connection, copy the CONNECTION STRING. **Note**: if you have standalone private key file, modify your copied connection string in this way:
   > ssh **-i path-to-your-private.key** -o ProxyCommand='ssh **-i path-to-your-private.key** -W %h:%p -p 443 ocid1.instanceconsoleconnection...@instance-console...oraclecloud.com' ocid1.instance...
1. In the console login to the VM with `oracle:Welcome1`, you must change the password for the first time
    - my new password: `OBPEE4U`
1. then run the following commands together with a reboot instruction in the end
    ```
    cd /etc/sysconfig/network-scripts/
    sudo mv ifcfg-enp0s3 ifcfg-eth0
    sudo sed -i 's/enp0s3/eth0/g' ifcfg-eth0
    sudo reboot
    ```

1. access it by `ssh oracle@<ip>` along with your new password

**Note**: you need to use the Internal FQDN (shown in instance details page of OCI console) as the hostname when creating OBPEE instance. 

## Options
- Install Oracle Cloud Agent for Oracle Linux 7  
    ```
    curl -O https://objectstorage.us-phoenix-1.oraclecloud.com/p/bODnDvYc9zCwrZyN-xv7QVcaQW84O_3kf_VGXKJzkYH4DUNmc_UM9xD8Eq1EkCpA/n/imagegen/b/agents/o/oracle-cloud-agent-1.10.0-4792.el7.x86_64.rpm -v
    sudo yum install -y ./oracle-cloud-agent-1.10.0-4792.el7.x86_64.rpm
    rm ./oracle-cloud-agent-1.10.0-4792.el7.x86_64.rpm
    ```



