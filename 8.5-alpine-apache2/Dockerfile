# @description 基于 Alpine Linux 的 PHP 8.5 + Apache 2 运行环境
# @link https://hub.docker.com/_/alpine/      alpine 镜像
# @link https://hub.docker.com/_/php/         php 镜像
# @link https://github.com/docker-library/php php 官方 dockerfile
# ------------------------------------------------------------------------------------
# 特性：
#   - PHP 8.5 内置常用扩展（bcmath、curl、gd、mbstring、mysqli、
#     pdo_mysql、opcache、redis、mongodb、zip 等）
#   - Apache 2 + mod_php，开启 rewrite 模块，AllowOverride All
#   - 以非 root 用户（apache）运行，监听 8080 端口
#   - 支持构建时和运行时自定义 UID/GID，解决挂载卷权限问题
#   - 可选启动时 chown /var/www（默认关闭）
#   - /docker-entrypoint-init.d/*.sh 初始化脚本（以 apache 用户执行，可关闭）
#   - APP_ENV 环境变量透传到 PHP
#   - 已开启 OPCache，时区可配置
# ------------------------------------------------------------------------------------
# 使用场景：
#
# 1. 快速体验（最简方式）
#    docker run -d -p 8080:8080 --name myphp passkey/php:8.5-alpine-apache2
#    # 访问 http://localhost:8080 查看 phpinfo
#
# 2. 本地开发（挂载代码 + UID 对齐宿主机用户）
#    # 避免容器内写入的文件在宿主机变成 root 所有
#    docker run -d -p 8080:8080 \
#        -v /path/to/project:/var/www \
#        -e APACHE_UID=$(id -u) \
#        -e APACHE_GID=$(id -g) \
#        passkey/php:8.5-alpine-apache2
#
# 3. 多环境部署（通过 APP_ENV 区分环境）
#    # app_env 可选值：prod / grey / test / dev
#    docker run -d -p 8080:8080 -e APP_ENV=test passkey/php:8.5-alpine-apache2
#
# 4. 自定义初始化脚本
#    # 将脚本放到 /docker-entrypoint-init.d/ 下，容器启动时自动执行
#    # 脚本以 apache 用户身份运行，无法获取 root 权限
#    docker run -d -p 8080:8080 \
#        -v ./init.sh:/docker-entrypoint-init.d/init-app.sh \
#        passkey/php:8.5-alpine-apache2
#
# 5. 首次初始化时修正目录归属（慎用，会修改挂载卷文件所有者）
#    docker run -d -p 8080:8080 \
#        -v /path/to/project:/var/www \
#        -e CHOWN_ON_START=true \
#        passkey/php:8.5-alpine-apache2
#
# 6. 构建时固定 UID/GID（适合生产环境，避免运行时调整）
#    docker build --build-arg apache_uid=1000 --build-arg apache_gid=1000 . \
#        -t passkey/php:8.5-alpine-apache2
#
# 7. docker-compose 中构建并运行
#    services:
#      php-apache:
#        build:
#          context: .
#          args:
#            apache_uid: 1000
#            apache_gid: 1000
#            app_env: prod
#            timezone: Asia/Shanghai
#        image: passkey/php:8.5-alpine-apache2
#        ports:
#          - "8080:8080"
#        volumes:
#          - ./src:/var/www
#        environment:
#          APP_ENV: prod
# ------------------------------------------------------------------------------------

FROM alpine:3.24
LABEL maintainer="gengwh <8505569@qq.com>" version="1.0"

##
# ---------- env settings ----------
##

# --build-arg timezone=Asia/Shanghai
ARG timezone
# prod grey test dev
ARG app_env=prod
# apache user UID/GID (alpine default is 82)
ARG apache_uid=82
ARG apache_gid=82

ENV APP_ENV=${app_env:-"prod"} \
    TIMEZONE=${timezone:-"Asia/Shanghai"} \
    APACHE_UID=${apache_uid} \
    APACHE_GID=${apache_gid}

##
# ---------- building ----------
##

RUN set -ex \
        # change apk source repo
        && sed -i 's/dl-cdn.alpinelinux.org/mirrors.tuna.tsinghua.edu.cn/g' /etc/apk/repositories \
        && apk update \
        && apk add --no-cache \
        # Install base packages ('ca-certificates' will install 'nghttp2-libs')
        ca-certificates \
        curl \
        tar \
        xz \
        # openssh  \
        # openssl  \
        tzdata \
        pcre \
        su-exec \
        shadow \
        # install php85 and some extensions
        php85-apache2 \
        php85-bcmath \
        php85-bz2 \
        php85-curl \
        php85-ctype \
        php85-dom \
        php85-exif \
        php85-fileinfo \
        # php85-gettext \
        php85-gd \
        php85-iconv \
        # php85-pecl-imagick \
        php85-mbstring \
        php85-pecl-mongodb \
        php85-mysqlnd \
        php85-mysqli \
        php85-openssl \
        php85-pdo \
        php85-pdo_mysql \
        php85-pdo_sqlite \
        php85-phar \
        php85-posix \
        php85-pecl-redis \
        php85-simplexml \
        php85-sockets \
        php85-sodium \
        php85-sqlite3 \
        php85-session \
        php85-sysvshm \
        php85-sysvmsg \
        php85-sysvsem \
        php85-tokenizer \
        php85-xml \
        php85-zip \
        php85-pcntl \
        && apk del --purge *-dev \
        && rm -rf /var/cache/apk/* /tmp/* /usr/share/man /usr/share/php85 \
        #  ---------- some config,clear work ----------
        && cd /etc/php85 \
        # - config PHP
        && { \
            echo "upload_max_filesize=100M"; \
            echo "post_max_size=108M"; \
            echo "memory_limit=1024M"; \
            echo "date.timezone=${TIMEZONE}"; \
            echo "expose_php = off"; \
            echo "error_reporting = E_ALL & ~E_DEPRECATED & ~E_STRICT & ~E_NOTICE"; \
            echo "[opcache]"; \
            echo "opcache.enable = 1"; \
            echo "opcache.enable_cli = 1"; \
            echo "opcache.revalidate_freq = 30"; \
            echo "opcache.save_comments = 0"; \
            echo "opcache.optimization_level = 1"; \
            echo "APP_ENV = _APP_ENV_"; \
        } | tee conf.d/99-overrides.ini \
        # - config apache
        && sed -i 's#\#ServerName www.example.com#ServerName localhost#' /etc/apache2/httpd.conf \
        && sed -i 's#ServerRoot /var/www#ServerRoot /var/apache2#' /etc/apache2/httpd.conf \
        && sed -i 's#^DocumentRoot ".*#DocumentRoot "/var/www"#g' /etc/apache2/httpd.conf \
        && sed -i 's#^<Directory "/var/www/localhost/htdocs">*#<Directory "/var/www">#g' /etc/apache2/httpd.conf \
        && sed -i 's#AllowOverride .*one#AllowOverride All#' /etc/apache2/httpd.conf \
        && sed -i 's/^#\(LoadModule rewrite_module\)/\1/' /etc/apache2/httpd.conf \
        && mv /var/www /var/apache2 \
        && mkdir -p /run/apache2 /var/www \
        # - optimize apache
        && sed -i 's#StartServers             5#StartServers              10#' /etc/apache2/conf.d/mpm.conf \
        && sed -i 's#MinSpareServers          5#MinSpareServers           10#' /etc/apache2/conf.d/mpm.conf \
        && sed -i 's#MaxSpareServers         10#MaxSpareServers           40#' /etc/apache2/conf.d/mpm.conf \
        && sed -i 's#MaxRequestWorkers      250#MaxRequestWorkers       1000#' /etc/apache2/conf.d/mpm.conf \
        && sed -i 's#MaxConnectionsPerChild   0#MaxConnectionsPerChild 20000#' /etc/apache2/conf.d/mpm.conf \
        && sed -i '/<IfModule mpm_prefork_module>/,/<\/IfModule>/ s/MaxRequestWorkers/    ServerLimit             1000\n&/' /etc/apache2/conf.d/mpm.conf \
        # - config timezone
        && ln -sf /usr/share/zoneinfo/${TIMEZONE} /etc/localtime \
        && echo "${TIMEZONE}" > /etc/timezone \
        # - adjust apache UID/GID at build time (only if different from default)
        && if [ "$(id -g apache)" != "${APACHE_GID}" ]; then groupmod -g ${APACHE_GID} apache 2>/dev/null || true; fi \
        && if [ "$(id -u apache)" != "${APACHE_UID}" ]; then usermod -u ${APACHE_UID} apache 2>/dev/null || true; fi \
        # - pre-create and chown directories apache needs write access to
        && mkdir -p /run/apache2 /var/www /docker-entrypoint-init.d \
        && chown -R apache:apache /run/apache2 /var/www /docker-entrypoint-init.d \
        && chown -R apache:apache /var/log/apache2 /var/apache2/logs \
        # - listen on port 8080 so Apache can run as non-root
        && sed -i 's/^Listen 80$/Listen 8080/' /etc/apache2/httpd.conf \
        # - config site
        && echo "<?php phpinfo();?>" > /var/www/index.php \
        && chown apache:apache /var/www/index.php \
        # - entrypoint script
        && { \
            echo "#!/bin/sh"; \
            echo "set -e"; \
            echo ""; \
            echo "# Optional: adjust apache UID/GID at runtime"; \
            echo "if [ -n \"\$APACHE_UID\" ] && [ \"\$APACHE_UID\" != \"\$(id -u apache)\" ]; then"; \
            echo "    usermod -u \"\$APACHE_UID\" apache 2>/dev/null || true"; \
            echo "fi"; \
            echo "if [ -n \"\$APACHE_GID\" ] && [ \"\$APACHE_GID\" != \"\$(id -g apache)\" ]; then"; \
            echo "    groupmod -g \"\$APACHE_GID\" apache 2>/dev/null || true"; \
            echo "fi"; \
            echo ""; \
            echo "# Optional: chown /var/www (opt-in, disabled by default)"; \
            echo "if [ \"\$CHOWN_ON_START\" = \"true\" ]; then"; \
            echo "    chown -R apache:apache /var/www"; \
            echo "fi"; \
            echo ""; \
            echo "# Ensure apache owns writable directories (needed after UID/GID change)"; \
            echo "chown -R apache:apache /run/apache2 /var/log/apache2 /docker-entrypoint-init.d"; \
            echo ""; \
            echo "# Replace APP_ENV placeholder in PHP config"; \
            echo "sed -i -e \"s#_APP_ENV_#\${APP_ENV}#\" /etc/php85/conf.d/99-overrides.ini"; \
            echo ""; \
            echo "# Run init scripts as apache user (not root)"; \
            echo "if [ \"\$DISABLE_INIT_SCRIPTS\" != \"true\" ]; then"; \
            echo "    for script in /docker-entrypoint-init.d/*.sh ; do"; \
            echo "        if [ -f \"\$script\" ] && [ -x \"\$script\" ]; then"; \
            echo "            echo \"[i] Running init script: \$script\""; \
            echo "            su-exec apache \"\$script\""; \
            echo "        fi"; \
            echo "    done"; \
            echo "fi"; \
            echo ""; \
            echo "echo \"[i] Starting daemon...\""; \
            echo "exec su-exec apache httpd -D FOREGROUND"; \
        } | tee /usr/local/bin/run.sh \
        && chmod 755 /usr/local/bin/run.sh \
        && echo -e "\033[42;37m Build Completed :).\033[0m\n"

EXPOSE 8080
WORKDIR /var/www

ENTRYPOINT ["/usr/local/bin/run.sh"]