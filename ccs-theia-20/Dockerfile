# STAGE 1: The Downloader
FROM alpine:latest AS downloader

RUN apk add --no-cache wget unzip

WORKDIR /downloads
# Note: You are building v20 (Theia). If you want Classic (v12), you need a different link.
ARG CCS_URL="https://dr-download.ti.com/software-development/ide-configuration-compiler-or-debugger/MD-J1VdearkvK/20.3.1/CCS_20.3.1.00005_linux.zip"

RUN wget -O ccs_installer.zip "${CCS_URL}" \
    && unzip ccs_installer.zip \
    && rm ccs_installer.zip

# STAGE 2: The Main Image
FROM ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive

# Install dependencies
# 'libusb-0.1-4' and 'libncurses5' are critical for Blackhawk/TI drivers
RUN apt-get update && apt-get install -y \
    libc6-i386 libusb-0.1-4 libgconf-2-4 libncurses5 libpython2.7 libtinfo5 \
    libxtst6 libasound2 build-essential git python3 \
    && rm -rf /var/lib/apt/lists/*

# --- THE FIX IS HERE ---
# 1. Create a fake 'start_udev' script so Blackhawk doesn't crash
# 2. Create a fake 'udevadm' just in case
RUN echo '#!/bin/bash\nexit 0' > /sbin/start_udev \
    && echo '#!/bin/bash\nexit 0' > /sbin/udevadm \
    && chmod +x /sbin/start_udev /sbin/udevadm

WORKDIR /tmp/ccs_install

# Copy files from downloader
COPY --from=downloader /downloads/CCS* .

# Run install as ROOT (Required for /opt/ti writes)
RUN ./ccs_setup_20.3.1.00005.run --mode unattended --prefix /opt/ti --enable-components PF_MSP430,PF_TM4C \
    && cd / \
    && rm -rf /tmp/ccs_install

# Setup the user AT THE END
RUN useradd -ms /bin/bash developer

# Give developer ownership of the TI folder so you can update/install plugins later
RUN chown -R developer:developer /opt/ti

USER developer
WORKDIR /home/developer