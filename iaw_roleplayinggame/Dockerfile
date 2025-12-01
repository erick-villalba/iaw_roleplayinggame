FROM php:8.0-apache

# Instalar extensión mysqli (necesaria para conectar PHP con MySQL)
RUN docker-php-ext-install mysqli && docker-php-ext-enable mysqli

# Activar mod_rewrite de Apache
RUN a2enmod rewrite