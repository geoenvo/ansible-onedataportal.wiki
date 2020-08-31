```
# install the certbot from the official repository
sudo add-apt-repository -y ppa:certbot/certbot
sudo apt install -y python-certbot-nginx

# run the certbot to sign the ssl certificate
sudo certbot certonly --nginx -d geo.myckan.site
  enter your email address
  agree
  No

# test automatic ssl certificate renewal
sudo certbot renew --dry-run

# check for the created ssl certificate
sudo certbot certificates

# oskari nginx settings is based from
    https://github.com/oskariorg/sample-configs/tree/master/nginx
    https://github.com/oskariorg/sample-configs/blob/master/nginx/conf.d/default.conf
    https://github.com/oskariorg/sample-configs/blob/master/nginx/nginx.conf
    https://www.oskari.org/guides/nginx-config

# create a new virtual host config file for oskari to
# enable ssl
# IMPORTANT! make sure to adjust all the domain names in the
# virtual host config file
sudo nano /etc/nginx/sites-available/oskari

###############################################################################
upstream oskariserver {
    server 127.0.0.1:8080;
}

upstream geoserver {
    server 127.0.0.1:8082;
}

# redirect http to https
# uncomment 6 lines below for https
#server {
#    listen 80;
#    listen [::]:80;
#    server_name geo.myckan.site;
#    return 301 https://$server_name$request_uri;
#}

server {
    # uncomment 2 lines below for https
    #listen 443 ssl;
    #listen [::]:443 ssl;
    
    server_name geo.myckan.site;
    
    # uncomment 3 lines below for https
    #ssl_certificate     /etc/letsencrypt/live/geo.myckan.site/fullchain.pem;
    #ssl_certificate_key /etc/letsencrypt/live/geo.myckan.site/privkey.pem;
    #ssl on;
    
    # uncomment 6 lines below for https
    #ssl_session_cache shared:SSL:10m;
    #ssl_session_timeout 10m;
    #ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
    #ssl_ciphers HIGH:!aNULL:!MD5;
    #add_header Strict-Transport-Security "max-age=31536000; includeSubdomains";
    #server_tokens off;

    gzip  on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml text/javascript;
    gzip_proxied any;
    #gzip_http_version 1.1;
    #gzip_vary on;
    #gzip_comp_level 6;
    #gzip_types text/plain text/html text/css application/json application/javascript application/x-javascript text/javascript text/xml application/xml application/rss+xml application/atom+xml application/rdf+xml;
    #gzip_buffers 16 8k;
    #gzip_disable “MSIE [1-6].(?!.*SV1)”;

    access_log /var/log/nginx/oskari.access.log;
    error_log /var/log/nginx/oskari.error.log;
    
    client_max_body_size 0;

    # Oskari-server Jetty location
    location / {
        proxy_pass http://oskariserver;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Server $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Port $server_port;
        proxy_set_header Host $http_host;
        # set all cookies to secure, httponly and samesite by modifying "path"
        # uncomment 1 line below for https
        #proxy_cookie_path / "/; secure; HttpOnly; SameSite=lax";
    }
    
    location ^~ /geoserver {
        # Restrict connections to single ip - EDIT IP BELOW TO WHITELIST
        #allow 1.2.3.4/32; deny all;

        proxy_pass http://geoserver;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $http_host;
    }

    # SSL maplayer tile proxying (optional, required for https tiles from services without https-support)
    # requires DNS resolver configured in ../nginx.conf -> resolver a.b.c.d;
    # uncomment 9 lines below for https
    #resolver 8.8.8.8;
    #location ^~ /tiles/ {
    #    # Restrict accesss to requests with current domain as referer - EDIT THE DOMAIN NAME BELOW TO WHITELIST
    #    if ($http_referer !~ "https://geo.myckan.site/"){
    #      return 403;
    #    }
    #    rewrite ^/tiles/(.*)$ $1 break;
    #    proxy_pass http://$1$is_args$args;
    #}
}
###############################################################################

# enable the oskari virtual host config
sudo ln -s /etc/nginx/sites-available/oskari /etc/nginx/sites-enabled/

# check for any nginx settings error and reload the service
sudo nginx -t
sudo systemctl reload nginx

# IMPORTANT! update the oskari domain settings with the
# new domain
sudo nano /opt/oskari/oskari-server/resources/oskari-ext.properties
    #oskari.domain=http://183.91.85.107:8080
    #oskari.domain=https://geo.myckan.site
    oskari.domain=http://geo.myckan.site

# IMPORTANT! Update the ckan geoportal url settings with the
# new domain
sudo nano /etc/ckan/ckan/production.ini
    #ckan.onedataportal.geoportal_url = http://183.91.85.107:8080
    #ckan.onedataportal.geoportal_url = https://geo.myckan.site
    ckan.onedataportal.geoportal_url = http://geo.myckan.site

# reload ckan settings
sudo systemctl reload apache2

# restart oskari server
sudo systemctl stop jetty && sudo systemctl start jetty

# test accessing oskari at http://geo.myckan.site
# test accessing geoserver admin at http://geo.myckan.site/geoserver
# edit geoserver proxy base url in geoserver admin global setting to http://geo.myckan.site/geoserver/

```