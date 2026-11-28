# Readme

Based on [https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-with-docker-compose](https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-with-docker-compose)

## SSL
- for using ssl, replace `nginx-conf/default.conf` with `nginx-ssl.conf`

## Command
- `docker compose up -d`
- `docker compose run --rm certbot certonly --webroot --webroot-path=/var/www/html --email your_email@example.com --agree-tos --no-eff-email -d your_domain -d www.your_domain`
- `docker compose exec nginx ls -la /etc/letsencrypt/live`
- `cp nginx-ssl.conf nginx-conf/default.conf`
- `docker compose up -d nginx`
- `docker compose exec nginx nginx -t && docker compose exec nginx nginx -s reload`

## DB import
- `set -a && source .env && set +a`
- `docker exec -i db mysql -u root -p"${MYSQL_ROOT_PASSWORD}" "${MYSQL_DATABASE}" < path/to/dump.sql`

## Static images
- `docker cp path/to/static-images/. wordpress:/var/www/html/wp-content/uploads/`
- `docker exec wordpress chown -R www-data:www-data /var/www/html/wp-content/uploads`