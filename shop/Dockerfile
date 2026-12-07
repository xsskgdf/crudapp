FROM php:apache
RUN docker-php-ext-install mysqli pdo pdo_mysql
COPY . /var/www/html/
RUN chown -R www-data:www-data /var/www/html/ && chmod -R 755 /var/www/html/
RUN echo "session.auto_start = 1" > /usr/local/etc/php/conf.d/session.ini
