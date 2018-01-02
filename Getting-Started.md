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

### Get Google API Key
1. Go to [https://developers.google.com/maps/documentation/embed/get-api-key](https://developers.google.com/maps/documentation/embed/get-api-key)
2. Create new project
3. Copy th API key
4. Go to API Console
5. Go to Library
6. Show all Maps category
7. Go to Google Maps Geocoding API and Enable it
8. You can paste the api key in the config.json file

You can try if the API key is ok in using https://maps.googleapis.com/maps/api/geocode/json?address=Paris&key=YOU_API_KEY
