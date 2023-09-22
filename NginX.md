Run: sudo apt update
Run: sudo apt install nginx
We don’t have ipv6 so disable it in nginx config at /etc/nginx/sites-enabled/default, by commenting line “listen [::]:80 default_server;”
Start nginx: sudo service nginx start
Lets run our backen on e.g. port 8080
Now change /etc/nginx/sites-available/default
location /api {
  proxy_pass http://localhost:8080/api;
}
Restart nginx so changes would take effect: sudo systemctl restart nginx
Lets check that we can reach our backend, by going to our server url (without port)
After that lets do the same thing for our frontend image