FROM php:8.2.29-apache

ARG WWWUSER=wwwuser
ARG WWWGROUP=www-data
ARG WWWUID=1000
ARG WWWGID=1000

RUN apt-get update && apt-get install -y \
    curl \
    zip \
    git \
    libpq-dev \
    && docker-php-ext-configure pgsql -with-pgsql=/usr/local/pgsql \
    && docker-php-ext-install pdo pdo_pgsql pgsql

RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer

COPY .docker/php/apache-config.conf /etc/apache2/sites-available/000-default.conf

WORKDIR /var/www/html

RUN a2enmod rewrite

RUN service apache2 restart

RUN groupadd -g ${WWWGID} ${WWWGROUP} || true && \
    useradd -m -u ${WWWUID} -g ${WWWGROUP} ${WWWUSER}


RUN chown -R ${WWWUSER}:${WWWGROUP} /var/www/html