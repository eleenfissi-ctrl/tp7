# Symfony PHP-FPM Base Image
FROM php:8.4-fpm-alpine

# Install system dependencies
RUN apk update
RUN apk add --no-cache \
    bash \
    git \
    curl \
    libpng-dev \
    libjpeg-turbo-dev \
    freetype-dev \
    oniguruma \
    libxml2-dev \
    icu-dev \
    libzip-dev \
    libpq-dev \
    zip \
    unzip \
    nginx \
    supervisor \
    netcat-openbsd \
    && docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install -j$(nproc) gd pdo_mysql pdo_pgsql bcmath opcache intl zip xml

# Install Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

# Install Symfony CLI
RUN curl --retry 3 --connect-timeout 10 -sS https://get.symfony.com/cli/installer | bash && \
    mv /root/.symfony/bin/symfony /usr/local/bin/symfony || \
    (curl --retry 3 --connect-timeout 10 -sSL https://github.com/symfony/cli/releases/latest/download/symfony_linux_amd64 -o /usr/local/bin/symfony && chmod +x /usr/local/bin/symfony)

# Install Node.js and npm
RUN apk add --no-cache --repository=https://dl-cdn.alpinelinux.org/alpine/v3.20/community nodejs npm

# Create application user
ARG USER_ID=1000
ARG GROUP_ID=1000
RUN addgroup -g ${GROUP_ID} symfony && \
    adduser -D -s /bin/sh -u ${USER_ID} -G symfony symfony

# Set working directory
WORKDIR /var/www/symfony-app

# Set permissions
RUN chown -R symfony:symfony /var/www/symfony-app && \
    chmod -R 755 /var/www/symfony-app

# Switch to application user
USER symfony

# Expose port
EXPOSE 9000

# Copy healthcheck script
COPY --chown=symfony:symfony php-fpm-healthcheck /usr/local/bin/php-fpm-healthcheck
RUN chmod +x /usr/local/bin/php-fpm-healthcheck

# Health check - simplified for development without Symfony app
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD php-fpm-healthcheck || exit 1

# Default command
CMD ["php-fpm"]
