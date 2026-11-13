# SPDX-License-Identifier: BSD-3-Clause
# esp-ci (registry:3000/emobotics/ci-images/esp-ci): the CI image of every emobotics ESP repo,
# both boards — CoreS3/Fire27 (Xtensa) and Korvo-1 (RISC-V). Built and pushed by
# .forgejo/workflows/build-esp-ci.yml; checked from the inside by check-esp-ci.yml.
#
# Successor of m5stack-core-ci v9 (its content is carried over here) and of the images that
# only added to it: korvo1-ci (RISC-V GCC), oxicharge-ocpp-ci (the OCPP oracle's packages),
# oxivgl-ci (SDL2). A repo whose CI needs a large runtime of its own (oxicharge: Josev) builds
# a thin layer FROM this image.
#
# v1: the `esp` toolchain 1.100.0.0 with the whole LLVM (`--extended-llvm`: clang and lld, not
# only libclang), so C can be compiled and both boards linked without GCC. Both GCCs are still
# in, installed by espup from the same release, while the move off them is measured; they go
# in a later version.

FROM debian:bookworm-slim

ENV DEBIAN_FRONTEND=noninteractive

# Build deps: cmake + libclang (host bindgen) + pypng/lz4 for LVGL's image conversion
# (LVGLImage.py, run by oxivgl-sys); python3-dev + libffi-dev so pip/poetry can build
# native extensions without a wheel; libsdl2-dev for oxivgl's host simulator. SDL2 has a
# shared-library graph, so it comes from the distro archive (conventions/containers.md §2).
RUN apt-get update -q && \
    apt-get install -y --no-install-recommends \
        git curl ca-certificates \
        build-essential pkg-config cmake \
        libclang-dev llvm \
        python3 python3-venv python3-pip python3-dev libffi-dev \
        libsdl2-dev && \
    pip3 install --break-system-packages --no-cache-dir pypng lz4 && \
    rm -rf /var/lib/apt/lists/*

# The OCPP 2.0.1 oracle (mobilityhouse `ocpp`) that oxicharge-ocpp's tests and oxicharge's
# rig scripts check the station against.
RUN pip3 install --break-system-packages --no-cache-dir \
        ocpp==2.1.0 \
        websockets==17.3

# Node 22 — bookworm's apt only carries 18.x, below actions/checkout@v4's node20+ floor.
RUN curl -fsSL https://deb.nodesource.com/setup_22.x | bash - && \
    apt-get install -y --no-install-recommends nodejs && \
    rm -rf /var/lib/apt/lists/*

# Rust + espup under /opt so the toolchain is shared whichever user the runner starts the job
# container as.
ENV RUSTUP_HOME=/opt/rustup \
    CARGO_HOME=/opt/cargo \
    PATH=/opt/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

# espup installs the `esp` toolchain 1.100.0.0 (LLVM 23.1.2: the llvm-project submodule of
# esp-rs/rust at tag esp-1.100.0.0) with rust-src, the whole LLVM (`--extended-llvm`), and
# from the same release the GCCs: Xtensa for esp32/esp32s3 (Fire27, CoreS3), RISC-V
# (riscv32-esp-elf) through the esp32p4 target, which is rv32imafc like the Korvo-1's S31.
# The RISC-V target also makes espup add the riscv32 targets to the `stable` toolchain;
# nothing builds firmware on `stable`.
#
# esp 1.99.0.0 is installed beside it as `esp199`, for rustfmt only: the repos pin 1.99's
# rustfmt 1.10.0 so that the toolchain move cannot reformat their sources.
#
# Then the stable paths consumers name, each checked so the build fails loudly when an espup
# release lays things out differently:
#   /opt/esp-bin           the Xtensa GCC bin dir (linker of the Xtensa targets today)
#   /opt/esp-clang         the esp-clang prefix: bin/clang, lib/libclang.so (linking uses the
#                          rust-lld that ships with rustc)
#   /opt/esp-sysroot       the Xtensa newlib sysroot (bindgen's headers today)
#   /opt/riscv32-esp-elf   the RISC-V GCC prefix, where korvo1-ci and oxicharge-ci put it
# and the marker files older consumers read: /opt/esp_libclang_path, /opt/esp_sysroot_path,
# /opt/esp_elf_bin_path.
RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | \
        sh -s -- -y --no-modify-path --default-toolchain stable && \
    cargo install espup && \
    espup install --targets esp32,esp32s3,esp32p4 --extended-llvm \
        --toolchain-version 1.100.0.0 \
        --export-file /dev/null && \
    espup install --name esp199 --targets esp32s3 \
        --toolchain-version 1.99.0.0 \
        --export-file /dev/null && \
    rustfmt +esp199 --version | grep -q "^rustfmt 1\.10\.0" || \
        (echo "esp199 lacks rustfmt 1.10.0, the version the repos pin" >&2 && exit 1) && \
    rustc +esp -vV | grep -q "^LLVM version: 23\." || \
        (echo "esp is not on LLVM 23" >&2 && exit 1) && \
    T="$RUSTUP_HOME/toolchains/esp" && \
    CLANG="$(find "$T" -maxdepth 8 -type f -path "*/esp-clang/bin/clang-[0-9]*" | head -1)" && \
    test -n "$CLANG" || (echo "no esp-clang compiler under $T (--extended-llvm)" >&2 && exit 1) && \
    ln -sfn "$(dirname "$(dirname "$CLANG")")" /opt/esp-clang && \
    test -x /opt/esp-clang/bin/clang && \
    ls /opt/esp-clang/lib/libclang.so* >/dev/null && \
    ls /opt/esp-clang/lib/clang/*/include/stddef.h >/dev/null && \
    echo /opt/esp-clang/lib > /opt/esp_libclang_path && \
    XGCC="$(find "$T/xtensa-esp-elf" -maxdepth 4 -name xtensa-esp32-elf-gcc | head -1)" && \
    test -n "$XGCC" || (echo "xtensa-esp32-elf-gcc not found under $T" >&2 && exit 1) && \
    dirname "$XGCC" > /opt/esp_elf_bin_path && \
    ln -sfn "$(dirname "$XGCC")" /opt/esp-bin && \
    ln -sfn "$(realpath "$(/opt/esp-bin/xtensa-esp32-elf-gcc -print-sysroot)")" /opt/esp-sysroot && \
    test -e /opt/esp-sysroot/include/inttypes.h || \
        (echo "Xtensa newlib sysroot at /opt/esp-sysroot lacks include/inttypes.h" >&2 && exit 1) && \
    echo /opt/esp-sysroot > /opt/esp_sysroot_path && \
    RGCC="$(find "$T" -maxdepth 6 -type f -name riscv32-esp-elf-gcc | head -1)" && \
    test -n "$RGCC" || (echo "riscv32-esp-elf-gcc not found under $T" >&2 && exit 1) && \
    ln -sfn "$(dirname "$(dirname "$RGCC")")" /opt/riscv32-esp-elf && \
    test -x /opt/riscv32-esp-elf/bin/riscv32-esp-elf-gcc

# The cross-build environment, so a consuming workflow needs no toolchain plumbing:
#   1. bindgen's sysroot: ESP clang's inttypes.h does an `#include_next` that only resolves
#      inside the newlib sysroot; the explicit -I makes it resolve regardless of search order.
#   2. LIBCLANG_PATH is `<clang-prefix>/lib`: clang derives its resource dir (stddef.h, …) as
#      dirname(LIBCLANG_PATH), so the link above is to the prefix, not to lib.
# esp-clang's bin is not on PATH: it would shadow the host's clang. Consumers name
# /opt/esp-clang/bin/… where they mean it.
ENV PATH="/opt/esp-bin:/opt/riscv32-esp-elf/bin:${PATH}" \
    LIBCLANG_PATH="/opt/esp-clang/lib" \
    BINDGEN_EXTRA_CLANG_ARGS="--sysroot=/opt/esp-sysroot -I/opt/esp-sysroot/include"

# Coverage: `cargo llvm-cov` needs llvm-cov/llvm-profdata matched to the LLVM the `esp`
# toolchain's rustc embeds (23), and rustup has no llvm-tools component for an espup
# toolchain. apt.llvm.org's llvm-23 tracks that major; check-esp-ci.yml's round trip
# (instrument, run, merge, report) is what proves them compatible. Installed into the esp
# toolchain's own sysroot bin dir, where `cargo llvm-cov` looks, and as the system-wide
# unversioned names, so a bare `llvm-cov --version` gives the same answer.
RUN apt-get update -q && \
    apt-get install -y --no-install-recommends lsb-release software-properties-common gnupg wget && \
    curl -fsSL https://apt.llvm.org/llvm.sh | bash -s -- 23 && \
    apt-get install -y --no-install-recommends llvm-23 && \
    rm -rf /var/lib/apt/lists/* && \
    ESP_SYSROOT_BIN="$RUSTUP_HOME/toolchains/esp/lib/rustlib/x86_64-unknown-linux-gnu/bin" && \
    install -m 0755 /usr/lib/llvm-23/bin/llvm-cov "$ESP_SYSROOT_BIN/llvm-cov" && \
    install -m 0755 /usr/lib/llvm-23/bin/llvm-profdata "$ESP_SYSROOT_BIN/llvm-profdata" && \
    ln -sf /usr/lib/llvm-23/bin/llvm-cov /usr/bin/llvm-cov && \
    ln -sf /usr/lib/llvm-23/bin/llvm-profdata /usr/bin/llvm-profdata && \
    cargo install cargo-llvm-cov --locked

# Miri, for host-crate legs: it ships only as a component of a rustup-distributed nightly.
# The sysroot is prebuilt here (it costs ~2 min per run and caches under a per-user $HOME
# otherwise); MIRI_SYSROOT is how every later invocation finds it.
RUN rustup toolchain install nightly --profile minimal \
        --component miri --component rust-src && \
    XDG_CACHE_HOME=/opt/miri-cache cargo +nightly miri setup && \
    chmod -R a+rX /opt/miri-cache

ENV MIRI_SYSROOT=/opt/miri-cache/miri

WORKDIR /workspace
