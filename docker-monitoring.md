###Установка Docker

```bash
sudo apt-get update
sudo apt-get install ca-certificates curl gnupg lsb-release -y

sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian bullseye stable" > /etc/apt/sources.list.d/docker.list

sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-compose-plugin -y

sudo systemctl enable docker
sudo systemctl start docker
sudo systemctl status docker

docker run hello-world
```

###Включение мониторинга в Docker

Создать файл /etc/docker/daemon.json

```json
{
"metrics-addr" : "ip_сервера:9323",
"experimental" : true
}
```

Перезапуск Docker

```bash
sudo systemctl restart docker
sudo systemctl status docker
```

###Доступ к метрикам

http://ip_сервера:9323/metrics