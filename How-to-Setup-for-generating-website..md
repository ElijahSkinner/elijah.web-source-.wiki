# How to Setup for generating website
## Prerequisites
* **NotePad++**

[https://notepad-plus-plus.org/download/](https://notepad-plus-plus.org/download/)

* **Git**

     [https://git-scm.com/](https://git-scm.com/)

     Use the following website to set up Git correctly.
[https://www.google.com/url?q=https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup&sa=D&source=hangouts&ust=1541712805480000&usg=AFQjCNFkuHCyt3abwpaCMmioOVWiFX4mLw](https://www.google.com/url?q=https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup&sa=D&source=hangouts&ust=1541712805480000&usg=AFQjCNFkuHCyt3abwpaCMmioOVWiFX4mLw)

* **GitHub DeskTop**

[https://desktop.github.com/](https://desktop.github.com/)

* Install SSH key on computer and record pub on user account on GitHub

    [https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/)

    [https://github.com/PowerShell/Win32-OpenSSH/releases](https://github.com/PowerShell/Win32-OpenSSH/releases)

     I went with the [https://github.com/PowerShell/Win32-OpenSSH/releases/download/v7.7.2.0p1-Beta/OpenSSH-Win64.zip](https://github.com/PowerShell/Win32-OpenSSH/releases/download/v7.7.2.0p1-Beta/OpenSSH-Win64.zip), but it is beta. You may be able to find one better suited to your needs.

    You will have to open the SSH file whenever it is downloaded and click on 'ssh-keygen' and follow the steps the command prompt gives you.
    
     For instructions on adding the SSH Key to your SSH Agent:
[https://www.google.com/url?q=https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/%23adding-your-ssh-key-to-the-ssh-agent&sa=D&source=hangouts&ust=1541713805037000&usg=AFQjCNHsQ9O7wEh_e1ZVZ88gNk9Cy_W-Eg](https://www.google.com/url?q=https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/%23adding-your-ssh-key-to-the-ssh-agent&sa=D&source=hangouts&ust=1541713805037000&usg=AFQjCNHsQ9O7wEh_e1ZVZ88gNk9Cy_W-Eg)



* **Install Go**

    [https://golang.org/dl/](https://golang.org/dl/)

* Install Hugo

    [https://github.com/gohugoio/hugo/releases](https://github.com/gohugoio/hugo/releases)
    Choose the appropriate download for your system.        For Windows: [https://github.com/gohugoio/hugo/releases/download/v0.49.2/hugo_extended_0.49.2_Windows-64bit.zip](https://github.com/gohugoio/hugo/releases/download/v0.49.2/hugo_extended_0.49.2_Windows-64bit.zip)

Extract the zip file. Move `hugo.exe` to '~/Go/bin`

* Install NLM

    [https://knowledge.autodesk.com/customer-service/network-license-administration/get-ready-network-license/download-    the-network-license-manager](https://knowledge.autodesk.com/customer-service/network-license-administration/get-ready-network-license/download-the-network-license-manager)

## Clone repositories
``` bash
cd Documents/GitHub/ElijahSkinner
git clone git@github.com:ElijahSkinner/elijah.web-source-.git
cd elijah.web-source-.git/
git submodule add -b master git@github.com:ElijahSkinner/elijah.davsk.net.git public
cd themes
git clone https://github.com/kakawait/hugo-tranquilpeak-theme.git
cd ..
git submodule init
git pull --recurse-submodules
```
## Deploy web site
**Win10** Using your File-Manager 
* navigate to Documents/GitHub/ElijahSkinner/elijah.web-source-/
* context menu (right click) Git Bash here

Run `./deploy.sh "Your optional commit message"` to send changes to `elijah.web-source-` and deploy to your active site on `elijah.davsk.net.git`



