### Deploy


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
cd ~
git clone git@github.com:ifrs-dev/moepex.git
git fetch
git checkout production
```


Virtualenv
```bash
sudo -H pip3 install --upgrade pip
sudo -H pip3 install virtualenv
cd ~
virtualenv envmoepex
source envmoepex/bin/activate
pip install -r moepex/project/requeriments_prod.txt
```
