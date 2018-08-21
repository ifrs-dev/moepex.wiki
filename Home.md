### Deploy
[Source](https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-ubuntu-18-04#checking-for-the-gunicorn-socket-file)



Requisitos do sistema
```bash
sudo apt update
sudo apt install python3-pip python3-dev libpq-dev postgresql postgresql-contrib nginx curl htop git vim
```


Banco de dados
```bash
sudo -u postgres psql
CREATE DATABASE moepex;
CREATE USER moepex WITH PASSWORD 'moepex';
ALTER ROLE moepex SET client_encoding TO 'utf8';
ALTER ROLE moepex SET default_transaction_isolation TO 'read committed';
ALTER ROLE moepex SET timezone TO 'UTC';
GRANT ALL PRIVILEGES ON DATABASE moepex TO moepex;
\q
```


Acesso SSH
```bash
ssh-keygen
cat ~/.ssh/id_rsa.pub
```
Adicionar chave em: https://github.com/ifrs-dev/moepex/settings/keys


Repositório
```bash
sudo mkdir /webapps/
sudo chown ifrs /webapps/
cd /webapps/
git clone git@github.com:ifrs-dev/moepex.git
cd /webapps/moepex/
git fetch
git checkout prod
```


Virtualenv
```bash
sudo -H pip3 install --upgrade pip
sudo -H pip3 install virtualenv
cd /webapps/
virtualenv envmoepex
source /webapps/envmoepex/bin/activate
pip install -r /webapps/moepex/project/requeriments_prod.txt
```


Database
```bash
cd /webapps/moepex/
manage.py makemigrations
manage.py migrate
./manage.py loaddata project/fixtures/users.json
```


Test app
```bash
cd /webapps/moepex/
sudo ufw allow 8000
python manage.py runserver 0.0.0.0:8000
gunicorn --bind 0.0.0.0:8000 project.wsgi
sudo ufw delete allow 8000
deactivate
```



Gunicorn Service File
_sudo vim /etc/systemd/system/gunicorn.socket_
```bash
[Unit]
Description=gunicorn socket

[Socket]
ListenStream=/run/gunicorn.sock

[Install]
WantedBy=sockets.target
```



Gunicorn Service File
_sudo vim /etc/systemd/system/gunicorn.service_
```bash
[Unit]
Description=gunicorn daemon
Requires=gunicorn.socket
After=network.target

[Service]
User=ifrs
Group=www-data
WorkingDirectory=/webapps/moepex/
ExecStart=/webapps/envmoepex/bin/gunicorn \
          --access-logfile - \
          --workers 3 \
          --bind unix:/run/gunicorn.sock \
          project.wsgi:application

[Install]
WantedBy=multi-user.target
```


Gunicorn Service
```
sudo systemctl start gunicorn.socket
sudo systemctl enable gunicorn.socket
sudo systemctl status gunicorn.socket
file /run/gunicorn.sock
sudo journalctl -u gunicorn.socket
sudo systemctl status gunicorn
curl --unix-socket /run/gunicorn.sock localhost
sudo systemctl status gunicorn
sudo journalctl -u gunicorn
sudo systemctl daemon-reload
sudo systemctl restart gunicorn
```


NGINX File
_sudo vim /etc/nginx/sites-available/moepex_
```bash
server {
    listen 80;
    server_name moepex.ibiruba.ifrs.edu.br;

    location = /favicon.ico { access_log off; log_not_found off; }
    location /static/ {
        root /webapps/moepex/project/;
    }

    location / {
        include proxy_params;
        proxy_pass http://unix:/run/gunicorn.sock;
    }
}
```


NGINX Service
```
sudo ln -s /etc/nginx/sites-available/moepex /etc/nginx/sites-enabled
sudo nginx -t
sudo systemctl restart nginx
sudo ufw allow 'Nginx Full'
```


Deploys
```
cd /webapps/
source envmoepex/bin/activate
cd moepex
git pull
pip install -r moepex/project/requeriments_prod.txt
./manage migrate
sudo systemctl restart gunicorn
sudo systemctl restart nginx
```
