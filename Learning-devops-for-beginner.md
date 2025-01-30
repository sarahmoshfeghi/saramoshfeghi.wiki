Book : Bradley_Smith_DevOps_for_the_Desperate_A_Hands_On_Survival_Guide.pdf

Requirement 
1. Ubuntu Linux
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
```
The commands you provided are correct for installing Vagrant on Ubuntu. Here’s a step-by-step breakdown:
1. Add HashiCorp's GPG Key

wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

This ensures that your system trusts packages from HashiCorp.
2. Add HashiCorp’s Repository

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list

This adds the official HashiCorp repository to your system.
3. Update Package List

sudo apt update

This refreshes the package list to include the new repository.
4. Install Vagrant

sudo apt install vagrant -y

This installs Vagrant on your Ubuntu system.
5. Verify Installation

To confirm Vagrant is installed, run:
vagrant --version
# It should output the installed version, e.g., Vagrant 2.x.x.

5. Optional: Install VirtualBox (Vagrant Provider)
sudo apt install virtualbox -y
# For Libvirt/KVM (alternative):
apt install vagrant-libvirt -y
```