#odoo server

server {
    if ($host = escodoo.com.br) {
        return 301 https://$host$request_uri;
    } # managed by Certbot

}

server {
  listen 443 ssl http2;
  #server_name ~^.*$;
  server_name escodoo.com.br www.escodoo.com.br;

  proxy_read_timeout 1720s;
  proxy_connect_timeout 1720s;
  proxy_send_timeout 1720s;
  proxy_set_header X-Forwarded-Host $host;
  proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  proxy_set_header X-Forwarded-Proto $scheme;
  proxy_set_header X-Real-IP $remote_addr;


  location / {
    proxy_redirect off;
    proxy_pass http://10.20.30.63:8069;

    client_max_body_size 1024M; # IMPORTANTE para processamentos mais longos e ao anexar arquivos grandes

  }

  location /web/static/ {
      proxy_cache_valid 200 90m;
      proxy_buffering    on;
      expires 864000;
      proxy_pass http://10.20.30.63:8069;
  }

  # gzip
  gzip_types text/css text/less text/plain text/xml application/xml application/json application/javascript;
  gzip on;

    ssl_certificate /etc/letsencrypt/live/escodoo.com.br/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/escodoo.com.br/privkey.pem; # managed by Certbot

}

server {
    if ($host = www.empresa.com.br) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


    if ($host = empresa.com.br) {
        return 301 https://$host$request_uri;
    } # managed by Certbot

  server_name ~^.*$;
  listen 80 ;
  return 404; # managed by Certbot

}