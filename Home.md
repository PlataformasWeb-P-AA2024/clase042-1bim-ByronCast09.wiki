sudo service couchdb start  (levantar el couchdb del sistema mismo)
docker-compose start  (para levantar solo el docker)
**Acceder a la interfaz de couchdb**
http://127.0.0.1:5984/_utils/
**Ver status de mi couchdb, mysql, etc**
sudo service couchdb status
**Instalación de docker**
- sudo apt install apt-transport-https ca-certificates curl software-properties-common
- curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
- echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
- sudo apt update
- apt-cache policy docker-ce
**INstalar couchdb**
- sudo apt install -y curl apt-transport-https gnupg
- curl https://couchdb.apache.org/repo/keys.asc | gpg --dearmor | sudo tee /usr/share/keyrings/couchdb-archive-keyring.gpg >/dev/null 2>&1
- echo "deb [signed-by=/usr/share/keyrings/couchdb-archive-keyring.gpg] https://apache.jfrog.io/artifactory/couchdb-deb/ jammy main" | sudo tee /etc/apt/sources.list.d/couchdb.list >/dev/null
- sudo apt update
- sudo apt install -y couchdb
- _elegir standalone_
**MY docker compose**
admin  - 1234
**del sistema**
admin  - UTPLUTPL
**curl -d @datos.json -H "Content-type: application/json" -X POST http://127.0.0.1:5984/demo001/_bulk_docs**