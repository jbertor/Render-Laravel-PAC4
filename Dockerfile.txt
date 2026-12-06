FROM php:8.4-apache

# 1. Instalar herramientas básicas y el driver PDO para PostgreSQL
RUN apt-get update && apt-get install -y git unzip libpq-dev \
    && docker-php-ext-install pdo pdo_pgsql

# 2. Habilitar mod_rewrite en Apache (imprescindible para las rutas de Laravel)
RUN a2enmod rewrite

# 3. Cambiar el DocumentRoot de Apache a la carpeta /public de Laravel
ENV APACHE_DOCUMENT_ROOT=/var/www/html/public
RUN sed -ri -e 's!/var/www/html!${APACHE_DOCUMENT_ROOT}!g' /etc/apache2/sites-available/*.conf
RUN sed -ri -e 's!/var/www/!${APACHE_DOCUMENT_ROOT}!g' /etc/apache2/apache2.conf /etc/apache2/conf-available/*.conf

# 4. Instalar Composer copiándolo desde su imagen oficial
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

# 5. Definir directorio de trabajo y copiar el proyecto
WORKDIR /var/www/html
COPY . .

# 6. Instalar dependencias de PHP optimizadas para producción
RUN composer install --no-dev --optimize-autoloader --no-interaction

# 7. Dar permisos a Apache (www-data) para escribir logs, vistas y caché
RUN chown -R www-data:www-data /var/www/html/storage /var/www/html/bootstrap/cache

EXPOSE 80

# 8. Al arrancar el contenedor: ejecutar migraciones y levantar Apache
CMD php artisan migrate --force && apache2-foreground