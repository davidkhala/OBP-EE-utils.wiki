Configure VM Network to Allow Direct SSH
Instance Details->Console Connections (at the left-bottom)
Create a Console Connection, then click the hamburger menu of the console connection to Connect with SSH.
Copy the CONNECTION STRING and run it in your terminal to attach to the serial console.
In the console login to the VM with oracle:Welcome1, you must change the password for the first time, then run the following commands:
cd /etc/sysconfig/network-scripts/
sudo mv ifcfg-enp0s3 ifcfg-eth0
sudo sed -i 's/enp0s3/eth0/g' ifcfg-eth0
Then Reboot the VM from Instance Details in OCI console.
Tips: you can create a custom image from this VM and use the new image for future VM creation so that you don't need to repeat this step for each VM.