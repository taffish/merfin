ARG MERFIN_VERSION=1.1
ARG MERFIN_SOURCE_SHA256=60adf0b25862a0db7151c7cfba9cab8d5193efafcd74c7e8553f4bfd96d83bfc
ARG MERYL_COMMIT=d8f336f791b92c2a265e70bba9f995621b67d195
ARG MERYL_SOURCE_SHA256=5aa5420d726c3c53b19f26620d2fd47d7a43a2e668b08af4809319041629608b
ARG MERYL_UTILITY_COMMIT=4f84efbb0c907b14f5381fca2356bb11a0a12f53
ARG MERYL_UTILITY_SOURCE_SHA256=93aee12d15763c4b9ee0e840719a863d1547bd1a14d85d6a8051f949a1164547
ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security

FROM debian:12-slim AS builder

ARG MERFIN_VERSION
ARG MERFIN_SOURCE_SHA256
ARG MERYL_COMMIT
ARG MERYL_SOURCE_SHA256
ARG MERYL_UTILITY_COMMIT
ARG MERYL_UTILITY_SOURCE_SHA256
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            build-essential \
            ca-certificates \
            curl \
            perl \
            tar; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build/merfin

RUN set -eux; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      "https://github.com/arangrhie/merfin/archive/refs/tags/v${MERFIN_VERSION}.tar.gz" \
      -o merfin.tar.gz; \
    echo "${MERFIN_SOURCE_SHA256}  merfin.tar.gz" | sha256sum -c -; \
    tar -xzf merfin.tar.gz --strip-components=1; \
    mkdir -p src/meryl src/utility; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      "https://github.com/marbl/meryl/archive/${MERYL_COMMIT}.tar.gz" \
      -o meryl.tar.gz; \
    echo "${MERYL_SOURCE_SHA256}  meryl.tar.gz" | sha256sum -c -; \
    tar -xzf meryl.tar.gz -C src/meryl --strip-components=1; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      "https://github.com/marbl/meryl-utility/archive/${MERYL_UTILITY_COMMIT}.tar.gz" \
      -o meryl-utility.tar.gz; \
    echo "${MERYL_UTILITY_SOURCE_SHA256}  meryl-utility.tar.gz" | sha256sum -c -; \
    tar -xzf meryl-utility.tar.gz -C src/utility --strip-components=1; \
    sed -i \
      -e 's/my $label    = "snapshot";/my $label    = "release";/' \
      -e 's/my $minor    = "0";/my $minor    = "1";/' \
      scripts/version_update.pl; \
    cd src; \
    make -j"$(nproc)" BUILDOPTIMIZED=1; \
    mkdir -p /opt/merfin/bin \
             /opt/merfin/share/doc/merfin \
             /opt/merfin/share/doc/merfin/meryl \
             /opt/merfin/share/doc/merfin/meryl-utility; \
    install -m 0755 ../build/bin/merfin /opt/merfin/bin/merfin; \
    install -m 0755 ../build/bin/meryl /opt/merfin/bin/meryl; \
    install -m 0644 ../README.md ../LICENSE /opt/merfin/share/doc/merfin/; \
    cp -a ../scripts /opt/merfin/share/doc/merfin/; \
    install -m 0644 meryl/README.md meryl/README.licenses /opt/merfin/share/doc/merfin/meryl/; \
    install -m 0644 utility/README.md utility/README.licenses /opt/merfin/share/doc/merfin/meryl-utility/; \
    printf "%s\n" "${MERFIN_VERSION}" > /opt/merfin/share/doc/merfin/VERSION; \
    printf "%s\n" "${MERYL_COMMIT}" > /opt/merfin/share/doc/merfin/MERYL_COMMIT; \
    printf "%s\n" "${MERYL_UTILITY_COMMIT}" > /opt/merfin/share/doc/merfin/MERYL_UTILITY_COMMIT; \
    /opt/merfin/bin/merfin --version 2>&1 | grep -F "merfin 1.1" >/dev/null; \
    /opt/merfin/bin/meryl --version 2>&1 | grep -F "merfin 1.1" >/dev/null; \
    /opt/merfin/bin/merfin 2>&1 | grep -F "usage:" >/dev/null; \
    /opt/merfin/bin/merfin 2>&1 | grep -F -- "-loose (least conservative)" >/dev/null; \
    /opt/merfin/bin/meryl -h 2>&1 | grep -F "COMMANDS:" >/dev/null

FROM debian:12-slim

ARG MERFIN_VERSION
ARG MERYL_COMMIT
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            bash \
            bzip2 \
            gzip \
            libgcc-s1 \
            libgomp1 \
            libstdc++6 \
            xz-utils; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/merfin/bin/merfin /usr/local/bin/merfin
COPY --from=builder /opt/merfin/bin/meryl /usr/local/bin/meryl
COPY --from=builder /opt/merfin/share/doc/merfin/ /usr/local/share/doc/merfin/

RUN set -eux; \
    test "$(cat /usr/local/share/doc/merfin/VERSION)" = "${MERFIN_VERSION}"; \
    test "$(cat /usr/local/share/doc/merfin/MERYL_COMMIT)" = "${MERYL_COMMIT}"; \
    merfin --version 2>&1 | grep -F "merfin 1.1" >/dev/null; \
    meryl --version 2>&1 | grep -F "merfin 1.1" >/dev/null; \
    merfin 2>&1 | grep -F "usage:" >/dev/null; \
    merfin 2>&1 | grep -F -- "-loose (least conservative)" >/dev/null; \
    meryl -h 2>&1 | grep -F "COMMANDS:" >/dev/null; \
    ldd "$(command -v merfin)" | grep -F "libgomp" >/dev/null; \
    command -v gzip >/dev/null; \
    command -v bzip2 >/dev/null; \
    command -v xz >/dev/null

RUN set -eux; \
    mkdir -p /tmp/merfin-check; \
    cd /tmp/merfin-check; \
    printf ">toy\nACGTACGTACGTACGTACGTACGTACGTACGT\n" > seq.fa; \
    meryl count memory=0.1 threads=1 k=21 seq.fa output read.meryl >/dev/null 2> meryl.log; \
    test -d read.meryl; \
    meryl histogram read.meryl > read.hist; \
    test -s read.hist; \
    merfin -hist -sequence seq.fa -readmers read.meryl -peak 1 -output merfin.hist -threads 1 > merfin.out 2> merfin.log; \
    test -s merfin.hist; \
    grep -F "Merfin QV*" merfin.log >/dev/null; \
    grep -F "Bye!" merfin.log >/dev/null; \
    cd /; \
    rm -rf /tmp/merfin-check

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=merfin
