FROM php:8.3-fpm

ARG UID=1000
ARG GID=1000

RUN apt-get update && apt-get install -y --no-install-recommends \
        git unzip libpq-dev libzip-dev libicu-dev \
    && docker-php-ext-install pdo_pgsql zip intl pcntl bcmath opcache \
    && pecl install redis \
    && docker-php-ext-enable redis \
    && rm -rf /var/lib/apt/lists/*

COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

# Чтобы файлы, созданные в контейнере, принадлежали вашему пользователю
RUN groupmod -o -g ${GID} www-data && usermod -o -u ${UID} www-data

WORKDIR /var/www/html
USER www-data