```
# set up ssl certificate from let's encrypt for www.myckan.site domain
# install the certbot from the official repository
sudo add-apt-repository -y ppa:certbot/certbot
sudo apt install -y python-certbot-nginx

# run the certbot to sign the ssl certificate
sudo certbot certonly --nginx -d www.myckan.site
  enter your email address
  agree
  no

# test automatic ssl certificate renewal
sudo certbot renew --dry-run

# check for the created ssl certificate
sudo certbot certificates

# create hardened ssl config file for nginx
sudo nano /etc/letsencrypt/options-ssl-nginx.conf

###############################################################################
# comment default ssl settings
#ssl_session_cache shared:le_nginx_SSL:1m;
#ssl_session_timeout 1440m;
#ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
#ssl_prefer_server_ciphers on;
#ssl_ciphers "ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA:ECDHE-RSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-RSA-AES256-SHA256:DHE-RSA-AES256-SHA:ECDHE-ECDSA-DES-CBC3-SHA:ECDHE-RSA-DES-CBC3-SHA:EDH-RSA-DES-CBC3-SHA:AES128-GCM-SHA256:AES256-GCM-SHA384:AES128-SHA256:AES256-SHA256:AES128-SHA:AES256-SHA:DES-CBC3-SHA:!DSS";

# add hardened ssl settings https://gist.github.com/cecilemuller/a26737699a7e70a7093d4dc115915de8
ssl_session_cache shared:le_nginx_SSL:1m;
ssl_session_timeout 1d;
ssl_session_tickets off;

ssl_protocols TLSv1.2;
ssl_prefer_server_ciphers on;
ssl_ciphers "EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH";
ssl_ecdh_curve secp384r1;

ssl_stapling on;
ssl_stapling_verify on;

add_header Strict-Transport-Security "max-age=15768000; includeSubdomains; preload;";
# enabling Content-Security-Policy header breaks third party scripts
#add_header Content-Security-Policy "default-src 'none'; frame-ancestors 'none'; script-src 'self'; img-src 'self'; style-src 'self'; base-uri 'self'; form-action 'self';";
add_header Referrer-Policy "no-referrer, strict-origin-when-cross-origin";
add_header X-Frame-Options SAMEORIGIN;
add_header X-Content-Type-Options nosniff;
add_header X-XSS-Protection "1; mode=block";
###############################################################################

# edit the ckan virtual host config file to enable ssl
# IMPORTANT! make sure to adjust all the domain names and
# the ssl certificate path in the virtual host config file
# nginx will reverse proxy ckan running at http://the.server.ip.address:8090 to
# http://www.myckan.site
# also pycsw running at http://the.server.ip.address:8000 to
# http://www.myckan.site/csw
sudo nano /etc/nginx/sites-available/ckan

###############################################################################
proxy_cache_path /var/cache/nginx_cache levels=1:2 keys_zone=cache:30m max_size=250m;
proxy_temp_path /var/cache/nginx_proxy 1 2;

upstream ckan {
    server 127.0.0.1:8090;
}

upstream pycsw {
    server 127.0.0.1:8000;
}

# redirect http to https
# uncomment 6 lines below for https
#server {
#    listen 80;
#    listen [::]:80;
#    server_name www.myckan.site;
#    return 301 https://$host$request_uri;
#}

server {
    # uncomment 2 lines below for https
    #listen 443 ssl;
    #listen [::]:443 ssl;
    
    server_name www.myckan.site;
    
    # uncomment 3 lines below for https
    #ssl_certificate     /etc/letsencrypt/live/www.myckan.site/fullchain.pem;
    #ssl_certificate_key /etc/letsencrypt/live/www.myckan.site/privkey.pem;
    #ssl on;
    
    # hardened nginx ssl settings
    # uncomment 1 line below for https
    #include /etc/letsencrypt/options-ssl-nginx.conf;
    
    access_log /var/log/nginx/ckan.access.log;
    error_log /var/log/nginx/ckan.error.log;
    
    client_max_body_size 100M;
    
    location / {
        proxy_pass http://ckan;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header Host $host;
        proxy_cache cache;
        proxy_cache_bypass $cookie_auth_tkt;
        proxy_no_cache $cookie_auth_tkt;
        proxy_cache_valid 30m;
        proxy_cache_key $host$scheme$proxy_host$request_uri;
        # In emergency comment out line to force caching
        # proxy_ignore_headers X-Accel-Expires Expires Cache-Control;
    }

    location ^~ /csw {
        proxy_pass http://pycsw;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $http_host;
    }
}
###############################################################################

# check for any nginx setting errors and reload the service
sudo nginx -t
sudo systemctl reload nginx

# IMPORTANT! update the ckan site_url setting with the new domain name (http or https)
sudo nano /etc/ckan/ckan/production.ini
    #ckan.site_url = http://the.server.ip.address
    #ckan.site_url = https://www.myckan.site
    ckan.site_url = http://www.myckan.site

# update the pycsw url (http or https)
sudo nano /etc/ckan/ckan/pycsw.cfg
    #url=http://the.server.ip.address:8000
    #url=https://www.myckan.site/csw
    url=http://www.myckan.site/csw

# reload ckan settings
sudo systemctl reload apache2

# test accessing ckan at http://www.myckan.site
# test pycsw capabilities at http://www.myckan.site/csw?service=CSW&version=2.0.2&request=GetCapabilities

```