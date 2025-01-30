Book : Bradley_Smith_DevOps_for_the_Desperate_A_Hands_On_Survival_Guide.pdf

Requirement 
1. Ubuntu Linux
```
iso 👍 
apt update && sudo apt install open-vm-tools open-vm-tools-desktop -y
change Display 
apt install git 
apt install nano 
```
```
git clone https://github.com/bradleyd/devops_for_the_desperate.git
```
2. Install vagrant

git :  https://github.com/hashicorp/vagrant

site : https://developer.hashicorp.com/vagrant/install
```
# 1. Add HashiCorp's GPG Key
wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
# 2. Add HashiCorp’s Repository
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
# 3. Update Package List
sudo apt update
# 4. Install Vagrant
sudo apt install vagrant -y
# 5. Verify Installation
vagrant --version
# It should output the installed version, e.g., Vagrant 2.x.x.
# 6. Optional: Install VirtualBox (Vagrant Provider)
sudo apt install virtualbox -y
# 6. For Libvirt/KVM (alternative):
apt install vagrant-libvirt -y

```
3. Create a New Vagrant Project

```
# Create a new directory for your Vagrant project:
mkdir my-vagrant-project && cd my-vagrant-project
# Initialize a new Vagrantfile (configuration file):
vagrant init ubuntu/bionic64
# This creates a Vagrantfile with the Ubuntu 18.04 (Bionic Beaver) base image.

```
4. Start the Virtual Machine
```
# Run the following command to download and start the VM:
vagrant up
# The first time you run this, it will download the Ubuntu image (this may take time).
# If using VirtualBox, it will start a new VM in VirtualBox.
```
5. Access the Virtual Machine
```
# Once the VM is running, you can SSH into it:
vagrant ssh
```
6. Manage the VM
```
# Pause the VM (save state):
vagrant suspend
# Restart the VM:
vagrant reload
# Destroy the VM (delete everything):
vagrant destroy
```
7. Customize the Vagrantfile
```
# Open Vagrantfile in a text editor (nano, vim, or VSCode) and modify settings.
# For example, to change the RAM and CPU:

Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/bionic64"
  config.vm.network "private_network", type: "dhcp"
  config.vm.provider "virtualbox" do |vb|
    vb.memory = "2048"
    vb.cpus = 2
  end
end

# After making changes, apply them with:

vagrant reload --provision
```
8. Install Software Automatically (Provisioning)

You can automate software installation in Vagrantfile using shell scripts:
```
Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/bionic64"
  config.vm.provision "shell", inline: <<-SHELL
    sudo apt update
    sudo apt install -y nginx
  SHELL
end

# Run:

vagrant reload --provision
# Now, NGINX will be installed automatically when the VM starts.
```


9. Share the VM (Port Forwarding)
```
# If you’re running a web server inside the VM, forward ports:
config.vm.network "forwarded_port", guest: 80, host: 8080
# Now, you can access http://localhost:8080 on your host machine.
```

10. List Installed Boxes
```
# To see all downloaded Vagrant boxes:
vagrant box list
```

