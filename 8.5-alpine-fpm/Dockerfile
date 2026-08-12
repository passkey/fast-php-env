# @description reference from https://github.com/swoft-cloud/alphp.git
# ------------------------------------------------------------------------------------
# @link https://hub.docker.com/_/alpine/      alpine image
# @link https://hub.docker.com/_/php/         php image
# @link https://github.com/docker-library/php php dockerfiles
# ------------------------------------------------------------------------------------
# @build-example docker build . -f Dockerfile -t passkey/php:8.5-alpine-fpm
# ------------------------------------------------------------------------------------
# @run-container docker run -d -p 10080:8080 --name tfpm passkey/php:8.5-alpine-fpm
#                docker exec -it tfpm /bin/sh
# ------------------------------------------------------------------------------------
# 特性：
#   - PHP 8.5 + PHP-FPM + Nginx，内置常用扩展及 Swoole
#   - 以非 root 用户（www-data）运行，Nginx 监听 8080 端口
#   - 支持构建时和运行时自定义 UID/GID，解决挂载卷权限问题
#   - 可选启动时 chown /var/www（默认关闭）
#   - /docker-entrypoint-init.d/*.sh 初始化脚本（以 www-data 用户执行，可关闭）
#   - APP_ENV 环境变量透传到 PHP
#   - 已开启 OPCache，时区可配置
# ------------------------------------------------------------------------------------
# 使用场景：
#
# 1. 快速体验（最简方式）
#    docker run -d -p 8080:8080 --name myphp passkey/php:8.5-alpine-fpm
#    # 访问 http://localhost:8080 查看 phpinfo
#
# 2. 本地开发（挂载代码 + UID 对齐宿主机用户）
#    # 避免容器内写入的文件在宿主机变成 root 所有
#    docker run -d -p 8080:8080 \
#        -v /path/to/project:/var/www \
#        -e WWW_DATA_UID=$(id -u) \
#        -e WWW_DATA_GID=$(id -g) \
#        passkey/php:8.5-alpine-fpm
#
# 3. 多环境部署（通过 APP_ENV 区分环境）
#    # app_env 可选值：prod / grey / test / dev
#    docker run -d -p 8080:8080 -e APP_ENV=test passkey/php:8.5-alpine-fpm
#
# 4. 自定义初始化脚本
#    # 将脚本放到 /docker-entrypoint-init.d/ 下，容器启动时自动执行
#    # 脚本以 www-data 用户身份运行，无法获取 root 权限
#    docker run -d -p 8080:8080 \
#        -v ./init.sh:/docker-entrypoint-init.d/init-app.sh \
#        passkey/php:8.5-alpine-fpm
#
# 5. 首次初始化时修正目录归属（慎用，会修改挂载卷文件所有者）
#    docker run -d -p 8080:8080 \
#        -v /path/to/project:/var/www \
#        -e CHOWN_ON_START=true \
#        passkey/php:8.5-alpine-fpm
#
# 6. 开启 open_basedir 限制（防止 PHP 跨目录访问）
#    docker run -d -p 8080:8080 \
#        -e SET_SAFE_DIR=true \
#        passkey/php:8.5-alpine-fpm
#
# 7. 构建时固定 UID/GID（适合生产环境，避免运行时调整）
#    docker build --build-arg www_data_uid=1000 --build-arg www_data_gid=1000 . \
#        -t passkey/php:8.5-alpine-fpm
#
# 8. docker-compose 中构建并运行
#    services:
#      php-fpm:
#        build:
#          context: .
#          args:
#            www_data_uid: 1000
#            www_data_gid: 1000
#            app_env: prod
#            timezone: Asia/Shanghai
#        image: passkey/php:8.5-alpine-fpm
#        ports:
#          - "8080:8080"
#        volumes:
#          - ./src:/var/www
#        environment:
#          APP_ENV: prod
# ------------------------------------------------------------------------------------

FROM passkey/php:8.5-alpine-cli
LABEL maintainer="gengwh <8505569@qq.com>" version="1.0"

##
# ---------- env settings ----------
##

# --build-arg timezone=Asia/Shanghai
ARG timezone
# prod grey test dev
ARG app_env=prod
# www-data user UID/GID
ARG www_data_uid=82
ARG www_data_gid=82

ENV APP_ENV=${app_env:-"prod"} \
    TIMEZONE=${timezone:-"Asia/Shanghai"} \
    WWW_DATA_UID=${www_data_uid} \
    WWW_DATA_GID=${www_data_gid}

RUN adduser -S www-data -G www-data

##
# ---------- building ----------
##

RUN set -ex \
        # change apk source repo
        && sed -i 's/dl-cdn.alpinelinux.org/mirrors.tuna.tsinghua.edu.cn/g' /etc/apk/repositories \
        && apk update \
        && apk add --no-cache \
        su-exec \
        shadow \
        php85-fpm \
        nginx \
        && apk del --purge *-dev \
        && rm -rf /var/cache/apk/* /tmp/* /usr/share/man /usr/share/php85 \
        # - config nginx (remove user directive - not needed when running as non-root)
        && cd /etc/nginx \
        && sed -i -e "/^user /d" nginx.conf \
        && sed -i -e "s#worker_connections 1024;#use epoll;\n\tworker_connections 65535;#" nginx.conf \
        && mkdir -p /etc/nginx/http.d \
        && { \
            echo "location ~ .php {"; \
            echo "  fastcgi_pass   unix:/dev/shm/php-fpm.sock;"; \
            echo "  fastcgi_index  index.php;"; \
            echo "  fastcgi_split_path_info ^((?U).+.php)(/?.+)$;"; \
            echo "  fastcgi_param  SCRIPT_FILENAME  \$document_root\$fastcgi_script_name;"; \
            echo "  fastcgi_param  PATH_INFO        \$fastcgi_path_info;"; \
            echo "  fastcgi_param  PATH_TRANSLATED  \$document_root\$fastcgi_path_info;"; \
            echo "  include        fastcgi_params;"; \
            echo "}"; \
        } | tee fastcgi_php.conf \
        && { \
            echo "server {"; \
            echo "  listen       8080;"; \
            echo "  server_name  localhost;"; \
            echo "  charset      utf-8;"; \
            echo "  index index.html index.htm index.php;"; \
            echo "  root  /var/www;"; \
            echo "  include fastcgi_php.conf;"; \
            echo "}"; \
        } | tee http.d/default.conf \
        # - config PHP-FPM
        && cd /etc/php85 \
        && { \
            echo "[global]"; \
            echo "pid = /run/php-fpm/php-fpm.pid"; \
            echo "error_log = /var/log/php85/php-fpm.log"; \
            echo "emergency_restart_threshold = 30"; \
            echo "emergency_restart_interval = 60s"; \
            echo "process_control_timeout = 5s"; \
            echo "daemonize = no"; \
            echo "[www]"; \
            echo "listen.owner = www-data"; \
            echo "listen.group = www-data"; \
            echo "listen.mode = 0660"; \
            echo "listen = /dev/shm/php-fpm.sock"; \
            echo "pm = dynamic"; \
            echo "pm.max_children = 200"; \
            echo "pm.start_servers = 30"; \
            echo "pm.min_spare_servers = 20"; \
            echo "pm.max_spare_servers = 50"; \
            echo ";pm.max_requests = 20480"; \
            echo ";pm.process_idle_timeout = 10s"; \
            echo ";request_terminate_timeout = 120"; \
            echo "request_slowlog_timeout = 3"; \
            echo "slowlog = /var/log/php85/slow.log"; \
            echo "rlimit_files = 51200"; \
            echo "rlimit_core = 0"; \
            echo "catch_workers_output = yes"; \
            echo "env[APP_ENV] = _APP_ENV_"; \
        } | tee php-fpm.d/www.conf \
        && { \
            echo "expose_php = off"; \
            echo "error_reporting = E_ALL & ~E_DEPRECATED & ~E_STRICT & ~E_NOTICE"; \
            echo "[opcache]"; \
            echo "opcache.enable = 1"; \
            echo "opcache.enable_cli = 1"; \
            echo "opcache.revalidate_freq = 30"; \
            echo "opcache.save_comments = 0"; \
            echo "opcache.optimization_level = 1"; \
            echo "APP_ENV = _APP_ENV_"; \
        } | tee -a conf.d/99-overrides.ini \
        # - config timezone
        && ln -sf /usr/share/zoneinfo/${TIMEZONE} /etc/localtime \
        && echo "${TIMEZONE}" > /etc/timezone \
        # - adjust www-data UID/GID at build time
        && if [ "$(id -g www-data)" != "${WWW_DATA_GID}" ]; then groupmod -g ${WWW_DATA_GID} www-data 2>/dev/null || true; fi \
        && if [ "$(id -u www-data)" != "${WWW_DATA_UID}" ]; then usermod -u ${WWW_DATA_UID} www-data 2>/dev/null || true; fi \
        # - pre-create directories and set ownership
        && mkdir -p /var/www /run/nginx /docker-entrypoint-init.d /var/log/php85 /run/php-fpm \
        && chown -R www-data:www-data /var/www /run/nginx /run/php-fpm /var/log/nginx /var/lib/nginx /docker-entrypoint-init.d \
        && chown -R www-data:www-data /var/log/php85 \
        # - config site
        && echo "<?php phpinfo();?>" > /var/www/index.php \
        && chown www-data:www-data /var/www/index.php \
        # - entrypoint script
        && { \
            echo "#!/bin/sh"; \
            echo "set -e"; \
            echo ""; \
            echo "# Optional: adjust www-data UID/GID at runtime"; \
            echo "if [ -n \"\$WWW_DATA_UID\" ] && [ \"\$WWW_DATA_UID\" != \"\$(id -u www-data)\" ]; then"; \
            echo "    usermod -u \"\$WWW_DATA_UID\" www-data 2>/dev/null || true"; \
            echo "fi"; \
            echo "if [ -n \"\$WWW_DATA_GID\" ] && [ \"\$WWW_DATA_GID\" != \"\$(id -g www-data)\" ]; then"; \
            echo "    groupmod -g \"\$WWW_DATA_GID\" www-data 2>/dev/null || true"; \
            echo "fi"; \
            echo ""; \
            echo "# Ensure writable directories are owned by www-data"; \
            echo "chown -R www-data:www-data /run/nginx /run/php-fpm /var/log/nginx /var/lib/nginx /var/log/php85 /docker-entrypoint-init.d"; \
            echo ""; \
            echo "# Optional: chown /var/www (opt-in, disabled by default)"; \
            echo "if [ \"\$CHOWN_ON_START\" = \"true\" ]; then"; \
            echo "    chown -R www-data:www-data /var/www"; \
            echo "fi"; \
            echo ""; \
            echo "# Replace APP_ENV placeholder in PHP config"; \
            echo "sed -i -e \"s#_APP_ENV_#\${APP_ENV}#\" /etc/php85/php-fpm.d/www.conf"; \
            echo "sed -i -e \"s#_APP_ENV_#\${APP_ENV}#\" /etc/php85/conf.d/99-overrides.ini"; \
            echo ""; \
            echo "# Optional: set open_basedir"; \
            echo "if [ \"\$SET_SAFE_DIR\" = \"true\" ]; then"; \
            echo "  echo \"[PATH=/var/www/]\" > /etc/php85/conf.d/set-safe-dir.ini"; \
            echo "  echo \"open_basedir=/var/www/:/tmp/\" >> /etc/php85/conf.d/set-safe-dir.ini"; \
            echo "fi"; \
            echo ""; \
            echo "# Run init scripts as www-data user (not root)"; \
            echo "if [ \"\$DISABLE_INIT_SCRIPTS\" != \"true\" ]; then"; \
            echo "    for script in /docker-entrypoint-init.d/*.sh ; do"; \
            echo "        if [ -f \"\$script\" ] && [ -x \"\$script\" ]; then"; \
            echo "            echo \"[i] Running init script: \$script\""; \
            echo "            su-exec www-data \"\$script\""; \
            echo "        fi"; \
            echo "    done"; \
            echo "fi"; \
            echo ""; \
            echo "echo \"[i] Starting nginx...\""; \
            echo "su-exec www-data nginx -g 'daemon on;'"; \
            echo ""; \
            echo "echo \"[i] Starting php-fpm...\""; \
            echo "exec su-exec www-data php-fpm85 -F"; \
        } | tee /usr/local/bin/run.sh \
        && chmod 755 /usr/local/bin/run.sh \
        && echo -e "\033[42;37m Build Completed :).\033[0m\n"

EXPOSE 9501 8080
WORKDIR /var/www

ENTRYPOINT ["/usr/local/bin/run.sh"]
