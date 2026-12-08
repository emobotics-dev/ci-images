# SPDX-License-Identifier: 0BSD
# esp-base (registry:3000/emobotics/ci-images/esp-base): everything the toolchain images share,
# with no C toolchain of its own. esp-ci (LLVM: esp-clang, esp-llvm's ld.lld) and esp-ci-gcc
# (Espressif's GCC and GNU binutils) are each this plus exactly one, and say which through
# ESP_TOOLCHAIN. Never used as a CI image itself: it builds no firmware.
#
# Holds: the `esp` Rust toolchain 1.100.0.0 with esp-clang's libclang (bindgen parses headers
# with it in both images; its clang is not on PATH), the host build deps, the OCPP oracle,
# Node 24, coverage matched to the esp rustc's LLVM, and Miri. Split from esp-ci v4, which held
# all of this together with the LLVM toolchain.
#
# v3: what CI jobs installed at run time is baked in (conventions/containers.md §1): openssl
# (oxicharge's PKI, oxitls' interop tests), python3-zeroconf and qemu-system-misc (oxicharge-eebus'
# discovery oracle and its ESP32-S31 probe under QEMU), and Go (the eebus-go oracle), under /opt
# so a devcontainer copies it. Coverage works where only /opt/rustup is copied: libLLVM sits in
# the esp toolchain's lib, and llvm-cov and llvm-profdata find it there.
#
# v4: Debian trixie, the current stable release (bookworm was one behind); Go 1.27, Node 24,
# ocpp 2.2.0 and websockets 17.4, the versions oxicharge's rig runs.

FROM debian:trixie-slim

ENV DEBIAN_FRONTEND=noninteractive

# Build deps: cmake + libclang (host bindgen) + pypng/lz4 for LVGL's image conversion
# (LVGLImage.py, run by oxivgl-sys); python3-dev + libffi-dev so pip/poetry can build
# native extensions without a wheel; libsdl2-dev for oxivgl's host simulator. SDL2 has a
# shared-library graph, so it comes from the distro archive (conventions/containers.md §2).
# openssl, python3-zeroconf and qemu-system-misc: the CI jobs' tools (v3); patchelf points the
# coverage tools at their libLLVM (below).
RUN apt-get update -q && \
    apt-get install -y --no-install-recommends \
        git curl ca-certificates \
        build-essential pkg-config cmake \
        libclang-dev llvm \
        python3 python3-venv python3-pip python3-dev libffi-dev \
        libsdl2-dev \
        openssl python3-zeroconf qemu-system-misc patchelf && \
    pip3 install --break-system-packages --no-cache-dir pypng lz4 && \
    rm -rf /var/lib/apt/lists/*

# The OCPP 2.0.1 oracle (mobilityhouse `ocpp`) that oxicharge-ocpp's tests and oxicharge's
# rig scripts check the station against.
RUN pip3 install --break-system-packages --no-cache-dir \
        ocpp==2.2.0 \
        websockets==17.4

# Node 24, the current LTS; Debian's apt carries an older line.
RUN curl -fsSL https://deb.nodesource.com/setup_24.x | bash - && \
    apt-get install -y --no-install-recommends nodejs && \
    rm -rf /var/lib/apt/lists/*

# Rust + espup under /opt so the toolchain is shared whichever user the runner starts the job
# container as.
ENV RUSTUP_HOME=/opt/rustup \
    CARGO_HOME=/opt/cargo \
    PATH=/opt/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

# espup installs the `esp` toolchain 1.100.0.0 (LLVM 23.1.2: the llvm-project submodule of
# esp-rs/rust at tag esp-1.100.0.0) with rust-src and the whole esp-clang (`--extended-llvm`).
# `--std` is espup's switch to skip its GCC: it assumes a std application, whose linking
# esp-idf-sys does. Here it means no C toolchain at all: esp-ci and esp-ci-gcc each add
# exactly one on top, and the GCC one is pinned there, not chosen by espup.
#
# /opt/esp-clang is the esp-clang prefix consumers name (bin/clang, lib/libclang.so); the
# build fails loudly when an espup release lays it out differently. Its bin is not on PATH: it
# would shadow the host's clang. LIBCLANG_PATH is `<prefix>/lib`: clang derives its resource
# dir (stddef.h, ...) from it, which is why the link is to the prefix.
RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | \
        sh -s -- -y --no-modify-path --default-toolchain stable && \
    cargo install espup && \
    espup install --std --targets esp32,esp32s3 --extended-llvm \
        --toolchain-version 1.100.0.0 \
        --export-file /dev/null && \
    rustc +esp -vV | grep -q "^LLVM version: 23\." || \
        (echo "esp is not on LLVM 23" >&2 && exit 1) && \
    T="$RUSTUP_HOME/toolchains/esp" && \
    ! find "$T" -name "*-elf-gcc" -type f | grep -q . || \
        (echo "espup installed a GCC despite --std" >&2 && exit 1) && \
    CLANG="$(find "$T" -maxdepth 8 -type f -path "*/esp-clang/bin/clang-[0-9]*" | head -1)" && \
    test -n "$CLANG" || (echo "no esp-clang compiler under $T (--extended-llvm)" >&2 && exit 1) && \
    ln -sfn "$(dirname "$(dirname "$CLANG")")" /opt/esp-clang && \
    test -x /opt/esp-clang/bin/clang && \
    ls /opt/esp-clang/lib/libclang.so* >/dev/null && \
    ls /opt/esp-clang/lib/clang/*/include/stddef.h >/dev/null

# libclang for bindgen, in both toolchain images: it parses C headers, it compiles nothing.
# No BINDGEN_EXTRA_CLANG_ARGS: there is no C library to point at; oxivgl-sys hands bindgen
# esp-clang's own headers.
ENV LIBCLANG_PATH="/opt/esp-clang/lib"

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
    cp /usr/lib/llvm-23/lib/libLLVM.so.23.1 "$RUSTUP_HOME/toolchains/esp/lib/" && \
    patchelf --set-rpath '$ORIGIN/../../..' "$ESP_SYSROOT_BIN/llvm-cov" "$ESP_SYSROOT_BIN/llvm-profdata" && \
    for t in llvm-cov llvm-profdata; do \
        ldd "$ESP_SYSROOT_BIN/$t" | grep -q "libLLVM.so.23.1 => $RUSTUP_HOME/toolchains/esp/lib/" || \
            (echo "$t does not take libLLVM from the esp toolchain" >&2 && exit 1); \
    done && \
    ln -sf /usr/lib/llvm-23/bin/llvm-cov /usr/bin/llvm-cov && \
    ln -sf /usr/lib/llvm-23/bin/llvm-profdata /usr/bin/llvm-profdata && \
    cargo install cargo-llvm-cov --locked

# Go for oxicharge-eebus' eebus-go oracle, pinned by version and checksum; under /opt, so a
# devcontainer copies it with the rest of the toolchain.
ARG GO_VERSION=1.27.4
ARG GO_SHA256=7226736c2339719cda28fbf3a54d71aa63bcefe376e98cef00034268dab24840
RUN curl -fsSL "https://go.dev/dl/go${GO_VERSION}.linux-amd64.tar.gz" -o /tmp/go.tgz && \
    echo "$GO_SHA256  /tmp/go.tgz" | sha256sum -c - && \
    tar -C /opt -xzf /tmp/go.tgz && rm /tmp/go.tgz && \
    /opt/go/bin/go version | grep -q "go${GO_VERSION} "
ENV PATH="/opt/go/bin:${PATH}"
# Miri, for host-crate legs: it ships only as a component of a rustup-distributed nightly.
# The sysroot is prebuilt here (it costs ~2 min per run and caches under a per-user $HOME
# otherwise); MIRI_SYSROOT is how every later invocation finds it. `cargo miri setup` writes it
# one level down, into a directory per toolchain; v1 named the level above, where Miri finds
# no `core` (E0463), and checked only `cargo miri --version`, which that does not fail.
RUN rustup toolchain install nightly --profile minimal \
        --component miri --component rust-src && \
    XDG_CACHE_HOME=/opt/miri-cache cargo +nightly miri setup && \
    chmod -R a+rX /opt/miri-cache

ENV MIRI_SYSROOT=/opt/miri-cache/miri/nightly-x86_64-unknown-linux-gnu
RUN test -e "$MIRI_SYSROOT/lib/rustlib/x86_64-unknown-linux-gnu/lib" || \
        (echo "no Miri sysroot at MIRI_SYSROOT=$MIRI_SYSROOT" >&2 && exit 1)

WORKDIR /workspace
