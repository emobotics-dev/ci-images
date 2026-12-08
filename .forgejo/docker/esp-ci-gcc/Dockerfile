# SPDX-License-Identifier: 0BSD
# esp-ci-gcc (registry:3000/<owner>/ci-images/esp-ci-gcc): esp-base plus Espressif's GCC and
# GNU binutils, the other C toolchain. For measuring one toolchain against the other, never for
# routine builds: a build runs in one image and so with one toolchain, and ESP_TOOLCHAIN=gcc
# tells oxivgl-sys and the firmware which. No esp-llvm here: no ld.lld, no LLVM C compiler on
# PATH (esp-base's libclang serves bindgen alone).
#
# GCC esp-16.1.0_20260609, the release espup installed for the esp 1.100.0.0 toolchain (and so
# the GCC of esp-ci v1 and of the esp 1.99 images), pinned by version and checksum instead of
# chosen by espup. xtensa-esp-elf carries the per-chip drivers (xtensa-esp32s3-elf-gcc, ...).

# v5: esp-base v4, on Debian trixie.
# v4: esp-base from the building repository's registry path (IMAGES), unchanged.
# v3: esp-base v3: the CI jobs' tools baked in, Go, coverage that survives a copy of /opt/rustup.
# v2: esp-base v2, whose MIRI_SYSROOT names the sysroot Miri actually reads.
# The registry repository the images live in: the building repository's, passed by build-images.yml.
ARG IMAGES=registry:3000/emobotics/ci-images
FROM ${IMAGES}/esp-base:v4

ARG GCC_RELEASE=esp-16.1.0_20260609
ARG GCC_VERSION=16.1.0_20260609
ARG XTENSA_SHA256=f708752ebb35cab21f184b2574114ed1187619db0edb8a4ba913c06ca2fa675e
ARG RISCV_SHA256=0b029ab31ebc7f74e2c4779077251b21a22cd620669dc4c82e7adc478d403a8d

RUN set -eux; \
    url=https://github.com/espressif/crosstool-NG/releases/download/$GCC_RELEASE; \
    mkdir -p /opt/esp-gcc; \
    for t in xtensa-esp-elf:$XTENSA_SHA256 riscv32-esp-elf:$RISCV_SHA256; do \
        name=${t%%:*}; sum=${t#*:}; f=$name-$GCC_VERSION-x86_64-linux-gnu.tar.xz; \
        curl -fsSL -o /tmp/$f $url/$f; \
        echo "$sum  /tmp/$f" | sha256sum -c -; \
        tar -C /opt/esp-gcc -xJf /tmp/$f; rm /tmp/$f; \
    done; \
    /opt/esp-gcc/xtensa-esp-elf/bin/xtensa-esp32s3-elf-gcc --version | grep -q "16\.1\.0"; \
    /opt/esp-gcc/riscv32-esp-elf/bin/riscv32-esp-elf-gcc --version | grep -q "16\.1\.0"

# The image also links: the Xtensa targets through the chip's GCC driver into GNU ld, which
# relaxes GCC's long calls. RISC-V keeps rustc's own rust-lld: a GNU-ld link of the S31 is
# unverified, so this image does not claim one.
ENV PATH="/opt/esp-gcc/xtensa-esp-elf/bin:/opt/esp-gcc/riscv32-esp-elf/bin:${PATH}" \
    ESP_TOOLCHAIN=gcc \
    CARGO_TARGET_XTENSA_ESP32S3_NONE_ELF_LINKER=xtensa-esp32s3-elf-gcc \
    CARGO_TARGET_XTENSA_ESP32S3_NONE_ELF_RUSTFLAGS="-C linker-flavor=gcc -C link-arg=-nostartfiles" \
    CARGO_TARGET_XTENSA_ESP32_NONE_ELF_LINKER=xtensa-esp32-elf-gcc \
    CARGO_TARGET_XTENSA_ESP32_NONE_ELF_RUSTFLAGS="-C linker-flavor=gcc -C link-arg=-nostartfiles"

WORKDIR /workspace
