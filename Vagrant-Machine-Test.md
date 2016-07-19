I use [Vagrant](https://www.vagrantup.com/) for deploying clean VM's quickly and use them to make tests.

This Vagrant script creates two virtual machines (Debian 8 and Ubuntu 14.04) with access to my local network. After the deploying each vm executes bootstrap-ansible.sh.

VagrantFile
```python
Vagrant.configure("2") do |config|
    config.vm.network "public_network"
    # create node, it has public network interface
    config.vm.define :testUbuntu do |testUbuntu_config|
        testUbuntu_config.vm.box = "ubuntu/trusty64"
        testUbuntu_config.vm.hostname = "testUbuntu"
        testUbuntu_config.vm.provider "virtualbox" do |vb|
            vb.memory = "512"
        end
        testUbuntu_config.vm.provision :shell, path: "bootstrap-ansible.sh"
    end

    config.vm.define :testDebian do |testDebian_config|
        testDebian_config.vm.box = "debian/jessie64"
        testDebian_config.vm.hostname = "testDebian"
        testDebian_config.vm.provider "virtualbox" do |vb|
            vb.memory = "512"
        end
        testDebian_config.vm.provision :shell, path: "bootstrap-ansible.sh"
    end
end
```

bootstrap-ansible.sh
```bash
#!/usr/bin/env bash

#Make a copy of this file called bootstrap-ansible.sh 
#Set your ssh key, it would be your master_key.pub 
mkdir -p /root/.ssh
echo "YOUR KEY" >> /root/.ssh/authorized_keys
apt-get update -y
apt-get upgrade -y
```

After deploy ends you can access to the VM's using you own key or using vagrant. 

Currently I have made some changes in VagrantFile script and after ubuntu 16.04 I had troubles with this distro. The files from above are still working