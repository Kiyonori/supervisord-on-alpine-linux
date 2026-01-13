FROM php:8.5.1-cli-alpine3.23

COPY --from=composer:2.9.3 /usr/bin/composer /usr/bin/composer

RUN apk update \
 && apk add --no-cache \
    mysql-client \
    supervisor \
 && docker-php-ext-install \
    mysqli \
 && rm -rf /var/cache/apk/*

ARG APP_USER_ID
ARG APP_USER_GROUP_ID

# コンテナ内で作成されるファイルを、ホスト側のユーザーIDと一致させる
RUN if ! getent group ${APP_USER_GROUP_ID} > /dev/null 2>&1; then \
      addgroup -S -g ${APP_USER_GROUP_ID} app-user; \
    fi \
 && adduser -D -S \
    -u ${APP_USER_ID} \
    -G $(getent group ${APP_USER_GROUP_ID} | cut -d: -f1) \
    -s /sbin/nologin \
    app-user

# 定期処理の設定ファイル
COPY ./conf/app-user         /etc/crontabs/app-user
COPY ./conf/supervisord.conf /etc/supervisord.conf

RUN chmod 0600      /etc/crontabs/app-user \
 && chown root:root /etc/crontabs/app-user \
 && chmod 0600      /etc/supervisord.conf

CMD ["/usr/bin/supervisord", "-c", "/etc/supervisord.conf"]
