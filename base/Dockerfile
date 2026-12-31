ARG BUILD_FROM=debian:13.8-slim@sha256:faa19aad47c2bab02ff384beff2e98af8a452d6a089015a639b502e123d48979
# hadolint ignore=DL3006
FROM ${BUILD_FROM}

# Environment variables
ENV \
    CARGO_NET_GIT_FETCH_WITH_CLI=true \
    DEBIAN_FRONTEND="noninteractive" \
    HOME="/root" \
    LANG="C.UTF-8" \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_PREFER_BINARY=1 \
    PS1="$(whoami)@$(hostname):$(pwd)$ " \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    S6_BEHAVIOUR_IF_STAGE2_FAILS=2 \
    S6_CMD_WAIT_FOR_SERVICES_MAXTIME=0 \
    S6_CMD_WAIT_FOR_SERVICES=1 \
    S6_KILL_GRACETIME=1000 \
    S6_VERBOSITY=1 \
    YARN_HTTP_TIMEOUT=1000000 \
    TERM="xterm-256color"

# Set shell
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# Install base system. This also installs all updates Debian has. The packages of
# Debian that matter most for security are listed as well, so each update to one
# of them gets us a new image.
ARG BUILD_ARCH=amd64
ARG BASHIO_VERSION="v0.20.0"
ARG S6_OVERLAY_VERSION="3.2.3.2"
ARG TEMPIO_VERSION="2026.07.0"
# hadolint ignore=DL3003
RUN \
    apt-get update \
    && apt-get upgrade -y \
    \
    && apt-get install -y --no-install-recommends \
        bash=5.2.37-2+b10 \
        ca-certificates=20250419+deb13u1 \
        curl=8.14.1-2+deb13u7 \
        jq=1.7.1-6+deb13u4 \
        libc6=2.41-12+deb13u6 \
        libgnutls30t64=3.8.9-3+deb13u4 \
        libssl3t64=3.5.10-1~deb13u1 \
        perl-base=5.40.1-6+deb13u1 \
        tzdata=2026f-0+deb13u1 \
        xz-utils=5.8.1-1+deb13u2 \
        zlib1g=1:1.3.dfsg+really1.3.1-1+deb13u1 \
    \
    && c_rehash \
    \
    && S6_ARCH="${BUILD_ARCH}" \
    && if [ "${BUILD_ARCH}" = "amd64" ]; then S6_ARCH="x86_64"; fi \
    \
    && mkdir /tmp/s6-overlay \
    && cd /tmp/s6-overlay \
    && for file in noarch "${S6_ARCH}" symlinks-noarch symlinks-arch; do \
        curl -f -L -s -S --retry 3 --remote-name-all \
            "https://github.com/just-containers/s6-overlay/releases/download/v${S6_OVERLAY_VERSION}/s6-overlay-${file}.tar.xz" \
            "https://github.com/just-containers/s6-overlay/releases/download/v${S6_OVERLAY_VERSION}/s6-overlay-${file}.tar.xz.sha256" \
        && sha256sum -c "s6-overlay-${file}.tar.xz.sha256" \
        && tar -C / -Jxpf "s6-overlay-${file}.tar.xz" \
        || exit 1; \
    done \
    && cd / \
    \
    && mkdir -p /etc/fix-attrs.d \
    && mkdir -p /etc/services.d \
    \
    && curl -f -L -s -S --retry 3 -o /tmp/bashio.tar.gz \
        "https://github.com/hassio-addons/bashio/archive/${BASHIO_VERSION}.tar.gz" \
    && mkdir /tmp/bashio \
    && tar zxf \
        /tmp/bashio.tar.gz \
        --strip 1 -C /tmp/bashio \
    \
    && mv /tmp/bashio/lib /usr/lib/bashio \
    && ln -s /usr/lib/bashio/bashio /usr/bin/bashio \
    \
    && curl -f -L -s -S --retry 3 -o /usr/bin/tempio \
        "https://github.com/home-assistant/tempio/releases/download/${TEMPIO_VERSION}/tempio_${BUILD_ARCH}" \
    && chmod a+x /usr/bin/tempio \
    \
    && apt-get purge -y --auto-remove \
        xz-utils \
    && apt-get clean \
    && rm -fr \
        /tmp/* \
        /var/{cache,log}/* \
        /var/lib/apt/lists/*

# Copy root filesystem
COPY rootfs /

# Copy s6-overlay adjustments
COPY s6-overlay /package/admin/s6-overlay-${S6_OVERLAY_VERSION}/

# Entrypoint & CMD
ENTRYPOINT [ "/init" ]

# Build arguments
ARG BUILD_DATE
ARG BUILD_REF
ARG BUILD_VERSION
ARG BUILD_REPOSITORY

# Labels
LABEL \
    io.hass.name="App Debian base for ${BUILD_ARCH}" \
    io.hass.description="Home Assistant Community App: ${BUILD_ARCH} Debian base image" \
    io.hass.arch="${BUILD_ARCH}" \
    io.hass.type="base" \
    io.hass.version=${BUILD_VERSION} \
    io.hass.base.version=${BUILD_VERSION} \
    io.hass.base.name="debian" \
    io.hass.base.image="hassioaddons/debian-base" \
    maintainer="Franck Nijhof <opensource@frenck.dev>" \
    org.opencontainers.image.title="App Debian base for ${BUILD_ARCH}" \
    org.opencontainers.image.description="Home Assistant Community App: ${BUILD_ARCH} Debian base image" \
    org.opencontainers.image.vendor="Home Assistant Community Apps" \
    org.opencontainers.image.authors="Franck Nijhof <opensource@frenck.dev>" \
    org.opencontainers.image.licenses="MIT" \
    org.opencontainers.image.url="https://frenck.dev/home-assistant-apps" \
    org.opencontainers.image.source="https://github.com/${BUILD_REPOSITORY}" \
    org.opencontainers.image.documentation="https://github.com/${BUILD_REPOSITORY}/blob/main/README.md" \
    org.opencontainers.image.created=${BUILD_DATE} \
    org.opencontainers.image.revision=${BUILD_REF} \
    org.opencontainers.image.version=${BUILD_VERSION}
