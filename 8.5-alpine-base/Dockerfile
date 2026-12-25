# @description reference from https://github.com/swoft-cloud/alphp.git
# ------------------------------------------------------------------------------------
# @link https://hub.docker.com/_/alpine/      alpine image
# @link https://hub.docker.com/_/php/         php image
# @link https://github.com/docker-library/php php dockerfiles
# ------------------------------------------------------------------------------------
# @build-example docker build . -f Dockerfile -t passkey/php:8.5-alpine-base
#                docker build --build-arg app_env=test . -f Dockerfile -t passkey/php:8.5-alpine-base
# ------------------------------------------------------------------------------------
# @run-container docker run -d -it --name tbase passkey/php:8.5-alpine-base
#                docker exec -it tbase /bin/sh
# ------------------------------------------------------------------------------------

FROM alpine:3.25
LABEL maintainer="gengwh <8505569@qq.com>" version="1.0"

##
# ---------- env settings ----------
##

# --build-arg timezone=Asia/Shanghai
ARG timezone
# prod grey test dev
ARG app_env=prod

ENV APP_ENV=${app_env:-"prod"} \
    TIMEZONE=${timezone:-"Asia/Shanghai"}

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
        # install php85 and some extensions
        php85 \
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
        } | tee conf.d/99-overrides.ini \
        # - config timezone
        && ln -sf /usr/share/zoneinfo/${TIMEZONE} /etc/localtime \
        && echo "${TIMEZONE}" > /etc/timezone \
        && echo -e "\033[42;37m Build Completed :).\033[0m\n"

WORKDIR /var/www
