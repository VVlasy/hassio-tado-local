ARG BUILD_FROM=ghcr.io/home-assistant/amd64-base-python:3.14-alpine3.23
FROM ${BUILD_FROM}

# Set shell
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# Install tzdata and wget for downloading (Python is already included in base-python image)
RUN \
    apk add --no-cache \
        tzdata \
        wget \
        tar \
        patch

# Upstream TadoLocal (AmpScm), pinned to a commit so builds are reproducible
# and the patches below always apply to the source they were written for.
ARG TADOLOCAL_REF=8411043854546be8fb6c301a425d09973b5fdbe7
RUN \
    wget -q -O /tmp/tado_local.tar.gz \
        "https://github.com/AmpScm/TadoLocal/archive/${TADOLOCAL_REF}.tar.gz" && \
    tar -xzf /tmp/tado_local.tar.gz -C /tmp && \
    mv "/tmp/TadoLocal-${TADOLOCAL_REF}" /tmp/TadoLocal && \
    rm /tmp/tado_local.tar.gz

# Apply local fixes on top of upstream. The build fails if a patch no longer
# applies, so an upstream change can't silently drop a fix.
COPY patches /tmp/patches
RUN \
    for p in /tmp/patches/*.patch; do \
        patch -d /tmp/TadoLocal -p1 --forward < "$p"; \
    done && \
    rm -rf /tmp/patches

# Install dependencies first (if requirements.txt exists, install it separately for better caching)
RUN \
    if [ -f /tmp/TadoLocal/requirements.txt ]; then \
        pip3 install --no-cache-dir --break-system-packages \
            -r /tmp/TadoLocal/requirements.txt; \
    fi

# Install tado_local package from extracted source
RUN \
    pip3 install --no-cache-dir --break-system-packages \
        /tmp/TadoLocal && \
    rm -rf /tmp/TadoLocal

# Copy run script
COPY run.sh /
RUN chmod a+x /run.sh

EXPOSE 4407

# Run the startup script
CMD ["/run.sh"]
