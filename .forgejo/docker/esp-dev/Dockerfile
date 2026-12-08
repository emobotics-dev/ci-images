# SPDX-License-Identifier: 0BSD
# esp-dev (registry:3000/<owner>/ci-images/esp-dev): esp-ci plus what developers need and CI
# does not. Every repo's devcontainer copies its toolchain from here, so a developer builds with
# exactly the toolchain CI builds with. Successor of oxicharge-dev v1.
#
# Added on top of esp-ci: the flashing tools, ESP-IDF (for the ESP32-S31 Wi-Fi archives
# Espressif ships no prebuilt of, the S3's QIO bootloader, and the Xtensa JTAG pair: openocd
# and gdb), the host llvm-tools, and /opt/esp-env.sh, the environment resolved to real paths.
# v10: FROM esp-ci v10, on Debian trixie; espflash 4.7.0.
# v9: FROM esp-ci v9, from the building repository's registry path (IMAGES), unchanged.
# v8: FROM esp-ci v8 (esp-base v3); /opt/esp-env.sh puts /opt/go/bin on PATH.
# v7: FROM esp-ci v7, whose lld extends CALL8 with thunks; like it, no CARGO_TARGET_*_RUSTFLAGS.
# v6: FROM esp-ci v6; /opt/esp-env.sh takes MIRI_SYSROOT from the image instead of a copy of it.
# v5: FROM esp-ci v5, the LLVM toolchain image; ESP-IDF's own GCC (under /opt/esp/tools, for the
# S31 Wi-Fi archives) stays off PATH, reached only through `idf`, so ESP_TOOLCHAIN=llvm holds.
# The registry repository the images live in: the building repository's, passed by build-images.yml.
ARG IMAGES=registry:3000/emobotics/ci-images
FROM ${IMAGES}/esp-ci:v10

ENV DEBIAN_FRONTEND=noninteractive

# Prebuilt releases: compiling probe-rs-tools from source took longer than all the rest of a
# devcontainer together.
ARG ESPFLASH_VERSION=4.7.0
ARG PROBE_RS_VERSION=0.32.0
RUN set -e; t=$(mktemp -d); cd "$t"; \
    curl -fsSL -o espflash.zip "https://github.com/esp-rs/espflash/releases/download/v${ESPFLASH_VERSION}/espflash-x86_64-unknown-linux-gnu.zip"; \
    python3 -m zipfile -e espflash.zip x; \
    install -m 0755 "$(find x -type f -name espflash | head -1)" /opt/cargo/bin/espflash; \
    curl -fsSL -o probe-rs.tar.xz "https://github.com/probe-rs/probe-rs/releases/download/v${PROBE_RS_VERSION}/probe-rs-tools-x86_64-unknown-linux-gnu.tar.xz"; \
    mkdir p; tar -xJf probe-rs.tar.xz -C p; \
    for b in probe-rs cargo-flash cargo-embed; do \
        install -m 0755 "$(find p -type f -name "$b" | head -1)" "/opt/cargo/bin/$b"; \
    done; \
    cd /; rm -rf "$t"

# Host coverage on stable.
RUN rustup component add llvm-tools-preview --toolchain stable

# ESP-IDF v6.1. install.sh also fetches openocd-esp32 and the Xtensa gdb (probe-rs' gdb stub
# cannot do Xtensa), used as
#   openocd -c "adapter serial <board-MAC>" -f board/esp32s3-builtin.cfg
#   xtensa-esp32s3-elf-gdb -ex 'target remote :3333' <elf>
# and runs openocd to check it, which needs libusb.
RUN apt-get update -q && apt-get install -y --no-install-recommends libusb-1.0-0 \
    && rm -rf /var/lib/apt/lists/*
RUN git clone --depth 1 --branch v6.1 --recurse-submodules --shallow-submodules \
        https://github.com/espressif/esp-idf.git /opt/esp/esp-idf \
    && IDF_TOOLS_PATH=/opt/esp/tools /opt/esp/esp-idf/install.sh esp32s31,esp32s3 \
    && rm -rf /opt/esp/tools/dist

# The environment of everything above, resolved to real paths once: a devcontainer sources
# this one file instead of re-deriving it, and never copies the /opt/esp-* symlinks, which a
# COPY may follow. The same variables as esp-ci's ENV, plus the JTAG tools and ESP-IDF. A
# devcontainer copies /opt/esp-llvm as well as the toolchain dirs.
RUN OPENOCD=$(readlink -f /opt/esp/tools/tools/openocd-esp32/*/openocd-esp32) \
    && GDB=$(readlink -f /opt/esp/tools/tools/xtensa-esp-elf-gdb/*/xtensa-esp-elf-gdb) \
    && test -x "$OPENOCD/bin/openocd" && test -x "$GDB/bin/xtensa-esp32s3-elf-gdb" \
    && test -x "$(readlink -f /opt/esp-clang)/bin/clang" \
    && { \
      echo "export PATH=\"/opt/cargo/bin:/opt/esp-llvm/bin:/opt/go/bin:$OPENOCD/bin:$GDB/bin:\$PATH\""; \
      echo "export LIBCLANG_PATH=\"$(readlink -f /opt/esp-clang)/lib\""; \
      echo "export MIRI_SYSROOT=$MIRI_SYSROOT"; \
      echo "export ESP_TOOLCHAIN=llvm"; \
      for t in XTENSA_ESP32S3_NONE_ELF XTENSA_ESP32_NONE_ELF; do \
        echo "export CARGO_TARGET_${t}_LINKER=ld.lld"; \
      done; \
      echo "export OPENOCD_SCRIPTS=$OPENOCD/share/openocd/scripts"; \
      echo 'export IDF_TOOLS_PATH=/opt/esp/tools'; \
      echo 'idf() { . /opt/esp/esp-idf/export.sh >/dev/null 2>&1; }'; \
    } > /opt/esp-env.sh \
    && test -x /opt/esp-llvm/bin/ld.lld && test -x /opt/esp-llvm/bin/llvm-objdump

WORKDIR /workspace
