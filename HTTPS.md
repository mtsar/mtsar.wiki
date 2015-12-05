This page contains an of [nginx](http://nginx.org/) configuration for [Let's Encrypt](https://letsencrypt.org/) with [Mozilla SSL Configuration Generator](https://mozilla.github.io/server-side-tls/ssl-config-generator/?server=nginx-1.9.5&openssl=1.0.1e&hsts=yes&profile=intermediate) used. It allows both HTTP and HTTPS traffic to the [Mechanical Tsar](http://mtsar.nlpub.org/) server running on `127.0.0.1:8080`.

```
upstream mtsar {
    server 127.0.0.1:8080 fail_timeout=0;
}

server {
    server_name mtsar.domain.tld;

    listen 80;
    listen [::]:80;

    add_header Alternate-Protocol  443:npn-spdy/3;
    add_header Strict-Transport-Security "max-age=31536000;";

    location ^~ /.well-known/acme-challenge/ {
        default_type 'text/plain';
        root /var/www/letsencrypt;
    }

    location = /.well-known/acme-challenge/ {
        return 404;
    }

    client_max_body_size 10m;

    location / {
        access_log off;
        proxy_pass http://mtsar;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}

server {
    server_name mtsar.domain.tld;

    listen 443 ssl;
    listen [::]:443 ssl;

    # certs sent to the client in SERVER HELLO are concatenated in ssl_certificate
    ssl_certificate /etc/letsencrypt/live/mtsar.domain.tld/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/mtsar.domain.tld/privkey.pem;
    ssl_session_timeout 1d;
    ssl_session_cache shared:SSL:50m;
    ssl_session_tickets off;

    # Diffie-Hellman parameter for DHE ciphersuites, recommended 2048 bits
    ssl_dhparam /etc/nginx/dhparam.pem;

    # intermediate configuration. tweak to your needs.
    ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
    ssl_ciphers 'ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-DSS-AES128-GCM-SHA256:kEDH+AESGCM:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA:ECDHE-ECDSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-DSS-AES128-SHA256:DHE-RSA-AES256-SHA256:DHE-DSS-AES256-SHA:DHE-RSA-AES256-SHA:ECDHE-RSA-DES-CBC3-SHA:ECDHE-ECDSA-DES-CBC3-SHA:AES128-GCM-SHA256:AES256-GCM-SHA384:AES128-SHA256:AES256-SHA256:AES128-SHA:AES256-SHA:AES:CAMELLIA:DES-CBC3-SHA:!aNULL:!eNULL:!EXPORT:!DES:!RC4:!MD5:!PSK:!aECDH:!EDH-DSS-DES-CBC3-SHA:!EDH-RSA-DES-CBC3-SHA:!KRB5-DES-CBC3-SHA';
    ssl_prefer_server_ciphers on;

    # HSTS (ngx_http_headers_module is required) (15768000 seconds = 6 months)
    add_header Strict-Transport-Security max-age=15768000;

    # OCSP Stapling ---
    # fetch OCSP records from URL in ssl_certificate and cache them
    ssl_stapling on;
    ssl_stapling_verify on;

    ## verify chain of trust of OCSP response using Root CA and Intermediate certs
    ssl_trusted_certificate /etc/letsencrypt/live/mtsar.domain.tld/fullchain.pem;

    resolver 8.8.8.8;

    client_max_body_size 10m;

    location / {
        access_log off;
        proxy_pass http://mtsar;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

In case it is necessary to use HTTPS only, use the following `location /` directive instead of the one present in the HTTP server block.

```
    location / {
            return 301 https://mtsar.domain.tld$request_uri;
    }
```
Do not insert the HTTPS server block during the first time setup—obtain the SSL certificate first.

```shell
mkdir -p /var/www/letsencrypt
./letsencrypt-auto certonly --agree-tos --renew-by-default -m YOUR_EMAIL --webroot -w /var/www/letsencrypt -d mtsar.domain.tld
```