This tutorial is for setting up a new complete Mapic server on `localhost`.


```bash
# 1. Download this repository to your local machine
cd /
git clone git@github.com:systemapic/docker-systemapic.git /docks/
cd /docks/

# 2. Initialize submodules
git submodule init
git submodule update --recursive --remote
git submodule foreach git pull origin master
git submodule foreach checkout master
# make sure all submodules are updated and on master branch

# 3. Download default config, and put in /docks/configs/localhost folder
git@github.com:systemapic/default-config.git configs/
cd configs
# make sure /localhost/ folder is there, full path should be /docks/configs/localhost/

# 4. set local ENV 
export SYSTEMAPIC_DOMAIN=localhost

# 5. Try building Docker images
cd /docks/compose/
./restart.sh 
```