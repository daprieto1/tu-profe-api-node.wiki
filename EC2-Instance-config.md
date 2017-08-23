# EC2 Instance config

## Setup Environment Variables
```
cd ~
nano .profile
export LOG_ENTRIES=2
source .profile
```

## NVM
[Install NVM documentation](https://www.digitalocean.com/community/tutorials/como-instalar-node-js-en-ubuntu-16-04-es)
```
sudo apt-get update
sudo apt-get install build-essential libssl-dev
curl -sL https://raw.githubusercontent.com/creationix/nvm/v0.31.0/install.sh -o install_nvm.sh
bash install_nvm.sh
source ~/.profile
nvm install 7.7.4
nvm use 7.7.4
```

## PM2
[Install PM2 documentation](https://github.com/Unitech/pm2)
```
npm install pm2 -g
pm2 startup
pm2 save
```

## Node packages
```
npm install gulp -g
npm install bower -g
```

## Install Tu Profe Node API
```
git clone https://github.com/daprieto1/tu-profe-api-node.git
npm install
pm2 start tu-profe-api-node/app.js --name="TuProfe API"
pm2 start tu-profe-api-node/workers/assignService.js --name="TuProfe AssignWorker"
pm2 start tu-profe-api-node/workers/mailSender.js --name="TuProfe MailSenderWorker"
```

## Install Tu Profe Node Front
```
git clone https://github.com/daprieto1/tu-profe-front.git
npm install
bower install
npm i node-sass
gulp
cp -R bower_components/ dist/
cp -R app/images/ dist/
pm2 start tu-profe-front/server.js --name="TuProfe Front"
```

## Install Tu Profe Node Admin
```
git clone https://github.com/daprieto1/tu-profe-admin.git
npm install
bower install
npm i node-sass
gulp
cp -R bower_components/ dist/
cp -R app/images/ dist/
pm2 start tu-profe-admin/server.js --name="TuProfe Admin"
```