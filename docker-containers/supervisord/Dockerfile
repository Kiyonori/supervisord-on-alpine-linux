FROM php:8.5.1-cli-alpine3.23

COPY --from=composer:2.9.3 /usr/bin/composer /usr/bin/composer

RUN apk update \
 && apk add --no-cache \
    mysql-client \
 && docker-php-ext-install \
    mysqli
