FROM nginx:1.15.12-alpine

COPY nginx-conf/nginx.secure.conf /etc/nginx/conf.d/nginx.conf

COPY html/ /var/www/html/

COPY certs/ /certs/
