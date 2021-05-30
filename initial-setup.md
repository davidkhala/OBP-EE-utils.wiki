## Configure VM Network to Allow Direct SSH

1. Create a instance Console Connection, copy the CONNECTION STRING and run it in your terminal to attach to the serial console.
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

**Note**: you need to use the Internal FQDN (shown in instance details page of OCI console) as the hostname when creating OBPEE instance. But you should use the public IP address when trying to access the VMs from outside of the OCI VCN, e.g. from your laptop or a lab machine



