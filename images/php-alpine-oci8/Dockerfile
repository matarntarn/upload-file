FROM php:8.4-fpm-alpine
ENV LD_LIBRARY_PATH /usr/lib/oracle/21/client64/lib
ENV ORACLE_HOME /usr/lib/oracle/21/client64/lib
ENV TNS_ADMIN /usr/lib/oracle/21/client64/lib/network/admin
ENV NLS_LANG AMERICAN_AMERICA.UTF8
# Install PHP Extensions (igbinary & memcached + memcache)
RUN apk add --no-cache --update libmemcached-libs zlib libnsl libaio libldap nodejs npm libzip-dev zip poppler-utils freetype libpng libjpeg-turbo freetype-dev libpng-dev libjpeg-turbo-dev libxml2-dev \
    #    php-soap \
    libtool openjdk8 \
    poppler-utils freetype libpng libjpeg-turbo freetype-dev libpng-dev libjpeg-turbo-dev

RUN set -xe \
    && apk add --no-cache --update sqlite git libzip curl libmemcached-libs zlib libnsl libaio libldap freetype libpng libjpeg-turbo gcompat libgomp libpq  \
    && export MAJOR=21 \
    && export MINOR=8 \
    && export URL_BASE=https://download.oracle.com/otn_software/linux/instantclient/${MAJOR}${MINOR}000/instantclient-basic-linux.x64-${MAJOR}.${MINOR}.0.0.0dbru.zip \
    && export URL_SDK=https://download.oracle.com/otn_software/linux/instantclient/${MAJOR}${MINOR}000/instantclient-sdk-linux.x64-${MAJOR}.${MINOR}.0.0.0dbru.zip \
    && export URL_SQLPLUS=https://download.oracle.com/otn_software/linux/instantclient/${MAJOR}${MINOR}000/instantclient-sqlplus-linux.x64-${MAJOR}.${MINOR}.0.0.0dbru.zip \
    && export BASE_NAME=instantclient_${MAJOR}_${MINOR} \
    && export OCI8_VERSION=2.2.0 \
    && export MEMCACHE_VERSION=8.2 \
    #&& export IMAGICK_VERSION=3.7.0 \
    && cd /tmp/ \
    && apk add --no-cache --update --virtual .phpize-deps $PHPIZE_DEPS \
    && apk add --no-cache --update --virtual .memcached-deps zlib-dev libmemcached-dev cyrus-sasl-dev \
    && apk add --no-cache --update --virtual .oci8-deps unzip \
    && apk add --no-cache --update --virtual .openldap-deps openldap-dev \
    && apk add --no-cache --update --virtual .gd-deps freetype-dev libpng-dev libjpeg-turbo-dev \
    && apk add --no-cache --update --virtual .zip-deps libzip-dev \
    && apk add --no-cache --update --virtual .curl-deps curl-dev \
    #&& apk add --no-cache --update --virtual .imagemagick imagemagick-dev \
    && apk add --no-cache --update --virtual .postgresql postgresql-dev \
    && apk add --no-cache --update --virtual .sqlite sqlite-dev \
    && curl $URL_BASE > base.zip \
    && curl $URL_SDK > sdk.zip \
    && mkdir -p /usr/lib/oracle/${MAJOR}/client64/bin \
    && unzip -d /usr/lib/oracle/${MAJOR}/client64 /tmp/base.zip \
    && mv /usr/lib/oracle/${MAJOR}/client64/${BASE_NAME} ${ORACLE_HOME} \
    && mv /usr/lib/oracle/${MAJOR}/client64/lib/*i /usr/lib/oracle/${MAJOR}/client64/bin \
    && unzip -d /tmp /tmp/sdk.zip \
    && mv /tmp/${BASE_NAME}/sdk ${ORACLE_HOME} \
    && ln -sf /lib/libc.musl-x86_64.so.1 /lib/libresolv.so.2 \
    && ln -sf /lib/ld-musl-x86_64.so.1 /lib/ld-linux-x86-64.so.2 \ 
    #    && echo "instantclient,${ORACLE_HOME}" | pecl install oci8 \
    && pecl install memcache \
    #&& pecl install imagick-${IMAGICK_VERSION} \
    && curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer \
    # Install igbinary (memcached's deps) \
    && pecl install igbinary \
    # Install memcached \
    && ( \
    pecl install --nobuild memcached \
    && cd "$(pecl config-get temp_dir)/memcached" \
    && phpize \
    && ./configure --enable-memcached-igbinary \
    && make -j$(nproc) \
    && make install \
    && cd /tmp/ \
    ) \
    # Enable PHP extensions \
    #&& docker-php-ext-configure pdo_oci --with-pdo-oci=instantclient,$ORACLE_HOME \
    && docker-php-ext-configure gd \
    --with-freetype \
    --with-jpeg \
    && pecl install apcu \
    && docker-php-ext-install pgsql pdo_sqlite pdo_pgsql pdo_mysql ldap gd zip curl \
    && docker-php-ext-enable igbinary memcached memcache  apcu  \
    && rm -rf ${ORACLE_HOME}/sdk /tmp/* \
    && apk del .memcached-deps .phpize-deps .oci8-deps .openldap-deps .gd-deps .zip-deps .curl-deps  .postgresql 

ENV MAJOR=21 MINOR=8
ENV BASE_NAME=instantclient_${MAJOR}_${MINOR}
ENV ORA_BASE=/usr/lib/oracle/${MAJOR}/client64
ENV ORACLE_HOME=${ORA_BASE}/${BASE_NAME}
ENV LD_LIBRARY_PATH=${ORACLE_HOME}
ENV TNS_ADMIN=${ORACLE_HOME}/network/admin
ENV NLS_LANG=AMERICAN_AMERICA.AL32UTF8

# --- ติดตั้ง deps ที่จำเป็น
RUN apk add --no-cache --update \
    unzip curl gcompat libaio libnsl zlib-dev \
    libxml2-dev libzip-dev freetype-dev libpng-dev libjpeg-turbo-dev \
    postgresql-dev openldap-dev sqlite-dev \
    # สำหรับ pecl/phpize
    && apk add --no-cache --virtual .phpize-deps $PHPIZE_DEPS

# --- ดาวน์โหลดและแตกไฟล์ instant client: basic + sdk
RUN set -eux; \
    mkdir -p ${ORA_BASE}; cd /tmp; \
    curl -L -o base.zip https://download.oracle.com/otn_software/linux/instantclient/${MAJOR}${MINOR}000/instantclient-basic-linux.x64-${MAJOR}.${MINOR}.0.0.0dbru.zip; \
    curl -L -o sdk.zip  https://download.oracle.com/otn_software/linux/instantclient/${MAJOR}${MINOR}000/instantclient-sdk-linux.x64-${MAJOR}.${MINOR}.0.0.0dbru.zip; \
    unzip -q base.zip  -d ${ORA_BASE}; \
    unzip -q sdk.zip   -d ${ORA_BASE}; \
    rm -f base.zip sdk.zip

# (สำคัญ) ตอนนี้ไฟล์จะอยู่ที่:
# ${ORACLE_HOME}/libclntsh.so* และ ${ORACLE_HOME}/sdk/include/oci.h

# --- คอมไพล์ PHP ext มาตรฐานตามปกติ (ตัวอย่าง)
# เครื่องมือคอมไพล์ + kernel headers
RUN apk add --no-cache $PHPIZE_DEPS linux-headers

# ติดตั้งส่วนเสริมที่ต้องใช้ทดสอบ
RUN docker-php-ext-install sockets pcntl pdo_sqlite

RUN docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install -j$(nproc) gd zip pdo_mysql pdo_pgsql pgsql pdo_sqlite ldap soap

# --- แก้ warning ของ pecl channel แล้วติดตั้ง oci8 / pdo_oci จาก PECL
RUN pecl channel-update pecl.php.net \
    && printf "instantclient,%s\n" "${ORACLE_HOME}" | pecl install oci8 \
    && printf "instantclient,%s\n" "${ORACLE_HOME}" | pecl install pdo_oci \
    && docker-php-ext-enable oci8 pdo_oci

# --- เก็บกวาด
RUN apk del .phpize-deps

# Install SonarScanner
RUN curl -L -o /tmp/sonar-scanner.zip \
    https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-7.3.0.5189-linux-x64.zip \
    && unzip /tmp/sonar-scanner.zip -d /opt \
    && mv /opt/sonar-scanner-7.3.0.5189-linux-x64 /opt/sonar-scanner \
    && rm /tmp/sonar-scanner.zip

ENV PATH="/opt/sonar-scanner/bin:${PATH}"

RUN apk add --no-cache $PHPIZE_DEPS \
    && pecl install xdebug \
    && docker-php-ext-enable xdebug \
    && apk del --no-cache $PHPIZE_DEPS
# Put xdebug.ini into /usr/local/etc/php/conf.d/xdebug.ini with xdebug.mode=coverage
