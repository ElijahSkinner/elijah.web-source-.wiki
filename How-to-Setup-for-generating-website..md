# How to Setup for generating website
## Prerequisites
* **NotePad++**

    [https://notepad-plus-plus.org/download/](https://notepad-plus-plus.org/download/)

* **Git**

    [https://git-scm.com/](https://git-scm.com/)

* **GitHub DeskTop**

    [https://desktop.github.com/](https://desktop.github.com/)

* Install SSH key on computer and record pub on user account on GitHub

* **Install Go**

    [https://golang.org/dl/](https://golang.org/dl/)

* Install Hugo
* Install NLM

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

Run `./deploy.sh "Your optional commit message"` to send changes to elijah.web-source-o and deploy to your active site on elijah.davsk.net.git



