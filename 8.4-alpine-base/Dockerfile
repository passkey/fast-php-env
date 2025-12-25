# @description reference from https://github.com/swoft-cloud/alphp.git
# ------------------------------------------------------------------------------------
# @link https://hub.docker.com/_/alpine/      alpine image
# @link https://hub.docker.com/_/php/         php image
# @link https://github.com/docker-library/php php dockerfiles
# ------------------------------------------------------------------------------------
# @build-example docker build . -f Dockerfile -t passkey/php:8.4-alpine-base
#                docker build --build-arg app_env=test . -f Dockerfile -t passkey/php:8.4-alpine-base
# ------------------------------------------------------------------------------------
# @run-container docker run -d -it --name tbase passkey/php:8.4-alpine-base
#                docker exec -it tbase /bin/sh
# ------------------------------------------------------------------------------------

FROM alpine:3.22.1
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
        libressl \
        # openssh  \
        # openssl  \
        tzdata \
        pcre \
        # install php84 and some extensions
        php84 \
        # php84-common \
        php84-bcmath \
        php84-bz2 \
        php84-curl \
        php84-ctype \
        php84-dom \
        php84-fileinfo \
        # php84-gettext \
        php84-gd \
        php84-iconv \
        # php84-imagick \
        php84-json \
        php84-mbstring \
        php84-mongodb \
        php84-mysqlnd \
        php84-mysqli \
        php84-openssl \
        # php84-opcache \
        php84-pdo \
        php84-pdo_mysql \
        php84-pdo_sqlite \
        php84-phar \
        php84-posix \
        php84-redis \
        php84-simplexml \
        php84-sockets \
        php84-sodium \
        # php84-sqlite \
        # php84-session \
        php84-sysvshm \
        php84-sysvmsg \
        php84-sysvsem \
        php84-tokenizer \
        php84-xml \
        php84-zip \
        php84-zlib \
        && apk del --purge *-dev \
        && rm -rf /var/cache/apk/* /tmp/* /usr/share/man /usr/share/php84 \
        #  ---------- some config,clear work ----------
        && cd /etc/php84 \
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
