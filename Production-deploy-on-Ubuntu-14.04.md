## Install requrements
#### Common
    sudo apt-add-repository ppa:ubuntugis/ppa
    sudo apt-get update
    sudo apt-get upgrade

#### Python & Pyramid & System
    sudo apt-get install python-pip virtualenv python-mapscript git libgdal-dev python-dev g++ libxml2-dev libxslt1-dev gdal-bin


#### Postgresql & Postgis
    sudo apt-get install postgresql postgis

#### nginx
`
sudo apt-get install nginx
`

#### uWSGI
`
sudo apt-get install uwsgi uwsgi-plugin-python
`  

## Get code & Setup DB 
`
sudo mkdir /opt/ngw
sudo chown ngw_admin.ngw_admin /opt/ngw
mkdir /opt/ngw/data
mkdir /opt/ngw/data/upload
mkdir /opt/ngw/backup   
mkdir /opt/ngw/data_storage
cd /opt/ngw
`

Клонируем репозиторий:
`
git clone https://github.com/nextgis/nextgisweb.git
`
Создаем виртуальное окружение virtualenv в папке ~/ngw/env (папка создастся сама после выполнения команды):
`
virtualenv --no-site-packages env
`

### Установка NextGIS Web
Устанавливаем пакет NextGIS Web в режиме разработки, при этом будут установлены все необходимые пакеты:
`
env/bin/pip install -e ./nextgisweb
`
### Установка NextGIS Web MapServer
Установка nextgisweb_mapserver подробно описана тут.
  
## Setup NGINX
Создаем файл с настройками:  
```
sudo touch /etc/nginx/sites-available/ngw.conf
```
  
содержание:  
```
     server {
          listen                 6555;
          location / {
            uwsgi_read_timeout 600;
            uwsgi_send_timeout 600;

            include            uwsgi_params;
            uwsgi_pass         unix:/tmp/ngw.socket;

            proxy_redirect     off;
            proxy_set_header   Host $host;
            proxy_set_header   X-Real-IP $remote_addr;
            proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header   X-Forwarded-Host $server_name;
        }
    }
```

## Setup uWSGI
```
[app:main]
use = egg:nextgisweb

# путь к основному конфигурационному файлу
config = /opt/ngw/config.ini

# путь к конфигурационному файлу библиотеки logging
# logging = %(here)s/logging.ini

# полезные для отладки параметры
# pyramid.reload_templates = true
# pyramid.includes = pyramid_debugtoolbar

[server:main]
use = egg:waitress#main
host = 0.0.0.0
port = 6543

[uwsgi]
plugins = python
home = /opt/ngw/env
module = nextgisweb.uwsgiapp
env = PASTE_CONFIG=%p
socket = /tmp/ngw.socket
protocol = uwsgi
chmod-socket=777
paste-logger = %p
workers = 8
```

## Setup SSL
Convert PFX to CER
```
openssl pkcs12 -in domain.pfx -clcerts -nokeys -out domain.cer
openssl pkcs12 -in domain.pfx -nocerts -nodes  -out domain.key 

openssl pkcs12 -in name.pfx -nokeys -cacerts -out CAchain.pem
```

## Set startup


## Check
  
  

## Links
### Common
http://habrahabr.ru/post/226419/

### NGINX
http://nginx.org/ru/docs/http/ngx_http_uwsgi_module.html#uwsgi_pass

### uWSGI
  
### SSL
https://www.digitalocean.com/community/tutorials/how-to-create-an-ssl-certificate-on-nginx-for-ubuntu-14-04  
http://habrahabr.ru/post/195808/  
http://stackoverflow.com/questions/8774574/how-can-i-convert-a-pfx-certificate-file-for-use-with-apache-on-a-linux-server  