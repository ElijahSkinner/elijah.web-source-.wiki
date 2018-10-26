# How to Setup for generating website
## Prerequisites
* NotePad++
* Git
* GitHub DeskTop
* Install SSH key on computer and record pub on user account on GitHub
* Install Go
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




