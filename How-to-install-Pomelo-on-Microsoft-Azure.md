How to Install Pomelo on Microsoft Azure 
========================================

Pomelo can be installed on a virtual machine in Microsoft Azure. 

1. [Create] (https://azure.microsoft.com/en-us/pricing/free-trial/) a Microsoft Azure account.
2. [Login] (https://portal.azure.com/) to the Azure portal.
3. [Create] (https://azure.microsoft.com/en-us/documentation/articles/virtual-machines-linux-tutorial-portal-rm/) a new Linux virtual machine (vm). This tutorial uses an Ubuntu 14.04 vm.
4. After Azure has finished provisioning your new vm, ssh into the machine from the Command Prompt.

        ssh username@ip address of vm

5. You will need to install the following items:

    #####Node.js v5.x

        curl -sL https://deb.nodesource.com/setup_5.x | sudo -E bash -
        sudo apt-get install -y nodejs

    #####C++ Build Tools
        
        sudo apt-get install -y build-essential

    #####Git

        sudo apt-get install git

    #####Pomelo

        sudo npm install -g pomelo