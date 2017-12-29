# Installation
## Prepare the environment
###  Debian or Raspberry-Pi with Raspbian
```
sudo apt-get install python git
sudo wget https://bootstrap.pypa.io/get-pip.py
sudo python get-pip.py
sudo python -m pip install web.py beautifulsoup4 icalendar requests redis
sudo apt-get install redis-server
```

## Install Domogeek API
```
cd ~/domogeekapi
git clone https://github.com/guiguiabloc/api-domogeek.git .
```

## Configure Domogeek API
```
nano config.json
```
