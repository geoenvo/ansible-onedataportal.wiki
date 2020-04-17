## Objective
* Make Oskari accessible at https://oskaridomain.tld and https://www.oskaridomain.tld
* Make GeoServer accessible at https://oskaridomain.tld/geoserver/web and https://www.oskaridomain.tld/geoserver/web

## Requirements
* Oskari and NGINX installed and configured on Ubuntu Server 18.04

## Steps
* Create 2 DNS A records for domain oskaridomain.tld and www.oskaridomain.tld pointing to the server's IP address
* Install Let's Encrypt Certbot
  ```
  sudo add-apt-repository -y ppa:certbot/certbot
  sudo apt update
  sudo apt install -y python-certbot-nginx
  ```
* Create NGINX virtualhost / server block for Oskari (adjust any reference to oskaridomain.tld and www.oskaridomain.tld to the real domain!)
  ```
  sudo nano /etc/nginx/sites-available/oskari
        upstream oskariserver {
            server 127.0.0.1:8080;
        }
        
        upstream geoserver {
            server 127.0.0.1:8082;
        }

        server {
            listen 80;
            listen [::]:80;
            server_name oskaridomain.tld www.oskaridomain.tld;

            client_max_body_size 0;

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
                proxy_cookie_path / "/; secure; HttpOnly; SameSite=lax";
            }
            
            location ^~ /geoserver {
                # Restrict connections to single ip - EDIT IP FOR YOU ENVIRONMENT
                ##allow 1.2.3.4/32; deny all;

                proxy_pass http://geoserver;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header Host $http_host;
            }

            # SSL maplayer tile proxying (optional, required for https tiles from services without https-support)
            # requires DNS resolver configured in ../nginx.conf -> resolver a.b.c.d;
            location ^~ /tiles/ {
                # Restrict accesss to requests with current domain as referer - EDIT THE DOMAIN
                if ($http_referer !~ "(https://oskaridomain.tld/)|(https://www.oskaridomain.tld/)"){
                  return 403;
                }

                rewrite ^/tiles/(.*)$ $1 break;
                proxy_pass http://$1$is_args$args;
            }
        }
  ```
* Enable the NGINX server block for Oskari
  ```
  sudo ln -s /etc/nginx/sites-available/oskari /etc/nginx/sites-enabled/
  ```
* Check for errors in NGINX configuration files and reload the service
  ```
  sudo nginx -t
  sudo systemctl reload nginx
  ```
* Oskari should now be accessible at http://oskaridomain.tld and http://www.oskaridomain.tld
* Generate the SSL certificates and update Oskari server block with https settings
  ```
  sudo certbot --nginx -d oskaridomain.tld -d www.oskaridomain.tld
      choose to redirect http traffic to https
  ```
* Test certificate renewal
  ```
  sudo certbot renew --dry-run
  ```
* Check for the created SSL certificates
  ```
  sudo certbot certificates
  ```
* Modify SSL settings in Oskari's NGINX server block
  ```
  sudo nano /etc/nginx/sites-available/oskari
        # add comment to extra SSL settings on line: include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
        # replace the extra SSL settings above with below
        ssl_session_cache shared:SSL:10m;
        ssl_session_timeout 10m;
        ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
        ssl_ciphers HIGH:!aNULL:!MD5;
        add_header Strict-Transport-Security "max-age=31536000; includeSubdomains";
        server_tokens off;
  ```
* Check for errors in NGINX configuration files and reload the service
  ```
  sudo nginx -t
  sudo systemctl reload nginx
  ```
* Test by accessing http://www.oskaridomain.tld => should be redirected to => https://www.oskaridomain.tld
* test SSL configuration security at https://www.ssllabs.com/ssltest/analyze.html?d=www.oskaridomain.tld&latest

## References
* Oskari NGINX settings
  * https://github.com/oskariorg/sample-configs/tree/master/nginx
  * https://github.com/oskariorg/sample-configs/blob/master/nginx/conf.d/default.conf
  * https://github.com/oskariorg/sample-configs/blob/master/nginx/nginx.conf
  * https://www.oskari.org/guides/nginx-config
* https://community.letsencrypt.org/t/cert-renewal-with-nginx-as-reverse-proxy/76934/4
* https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-16-04
* https://haydenjames.io/how-to-set-up-an-nginx-certbot/
* https://gist.github.com/cecilemuller/a26737699a7e70a7093d4dc115915de8
* https://linuxhint.com/nginx_reverse_proxy-2/