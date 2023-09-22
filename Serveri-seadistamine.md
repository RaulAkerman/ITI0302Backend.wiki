## Dockeri seadistus

#### Installi docker ja docker-compose

`sudo apt-get update`

`sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin`

## **Nginx ja reverse proxy**

#### Installi nginx

`sudo apt update`

`sudo apt install nginx`

#### Pane nginx tööle

`sudo service nginx start`

#### Reverse proxy jaoks muuda default faili

`cd /etc/nginx/sites-available`

`sudo nano default`

```
location /api {
	   proxy_pass http://localhost:8080/api;
}
location / {
	   proxy_pass http://localhost:8081;
}
```

#### Tee nginxile restart

`sudo systemctl restart nginx`

#### Lisa domeeninimi

näiteks tasuta saab noip.com

## Backendi ülesseadmine

#### Java installimine

`sudo apt install openjdk-17-jdk openjdk-17-jre`

#### Lisa postgresi docker-compose.yml fail ja jooksuta

`sudo docker-compose up -d`

#### Lisa docker-compose.yml fail backendi jaoks ja jooksuta

`sudo docker-compose up -d`

## Frontendi ülesseadmine

### Dependencyd

#### NodeJS

`sudo apt install nodejs`

#### npm

`sudo apt install npm`

#### Lisa docker-compose.yml fail ja jooksuta

`sudo docker-compose up -d`

## Gitlab CI seadistus

#### [Seadista CI ja runner](CI-setup)

#### Anna gitlab runnerile õigused dockeri jooksutamiseks

`sudo usermod -aG docker gitlab-runner`

#### Tee dockerile restart, et muudatused jõustuksid

`sudo service docker restart`