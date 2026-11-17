# SPDX-License-Identifier: BSD-3-Clause
# esp-llvm (registry:3000/emobotics/ci-images/esp-llvm): ld.lld and the ELF tools for the esp
# targets, from the LLVM rustc's esp toolchain is built from, plus what that LLVM still lacks
# for Xtensa. Holds nothing but /opt/esp-llvm; esp-ci copies it from here and puts its bin on
# PATH, ahead of esp-clang's tools. Successor of esp-lld v1, which held the linker alone.
#
# Why a linker of our own: the CoreS3 links Espressif's precompiled Wi-Fi libraries, built
# with GCC, and neither lld at hand links them correctly.
# - rustc 1.100's rust-lld (MabezDev/llvm-project, LLD 23) dies on the relaxation markers GNU
#   as emits (R_XTENSA_ASM_EXPAND, R_XTENSA_*DIFF*): its relocation scan no longer skips them.
# - esp-clang's ld.lld (espressif/llvm-project, LLD 22) drops the in-place addend of
#   R_XTENSA_32, so the libraries' jump tables point at their section's start.
# Why ELF tools of our own: every Xtensa disassembler at hand decodes an L32R reaching more
# than 128 KiB back as 256 KiB forward, so a call through such a literal names garbage, and
# tools that read the firmware's call graph (oxicharge's stack_usage.py) lose its edges. Its
# SLLI shift and ESP32-S3 offset operands decode out of range too, which an assertion-enabled
# build (this one) aborts on; SALT, SALTU and SSA8B, which GCC emits, decode as unknown and
# take decoding out of step; and GCC-built code's padding after a jump, which GNU objdump
# skips by .xt.prop, is decoded as an instruction.
# Why calls of our own: LLVM's Xtensa backend called every function through a literal (L32R +
# CALLX8, 10 bytes), and no lld relaxes that, so the CoreS3 SECC grew ~200 KiB when it left GNU
# ld. The fork makes long calls an option (-xtensa-long-calls) and gives this lld CALL8
# range-extension thunks; with linker-plugin LTO the Xtensa backend in this lld generates the
# firmware's code, so rustc needs no change.
#
# LLVM_COMMIT is MabezDev's esp_23.x-4ba00cd-xtensa-r32 (1b81c632, the rustc 1.100 tree, which
# has the in-place fix) plus five commits: Xtensa skips its marker relocations in its own
# scan, as every in-tree target does; decodes L32R's offset as the one-extended value it is;
# decodes SLLI and the ESP32-S3 offsets as they are encoded; knows SALT, SALTU and SSA8B and
# stays in step past what it does not know; and llvm-objdump reads .xt.prop. Once a rustc esp
# release carries them, rust-lld and esp-clang's tools serve and this image goes.

FROM debian:bookworm-slim AS build

ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update -q && \
    apt-get install -y --no-install-recommends \
        ca-certificates git cmake ninja-build g++ python3 && \
    rm -rf /var/lib/apt/lists/*

ARG LLVM_REPO=https://github.com/hsteinhaus/llvm-project.git
ARG LLVM_COMMIT=7a0f7d4f5847adf0c8a9e6a65339ac34219a83f6
# What the firmware tools read an image with (oxicharge's tools/esp_llvm.py).
ARG TOOLS="llvm-objdump llvm-nm llvm-cxxfilt llvm-size llvm-dwarfdump llvm-readobj"

# One RUN from fetch to install: the vfs storage driver the runners build with copies every
# layer in full, so the source and build trees (several GB) must never become one.
# Only what lld and the tools need is checked out. Assertions stay on: a malformed input stops
# the link with a message instead of becoming undefined behaviour. The Xtensa lit tests run against
# the binary that is installed, so a pin that breaks them does not publish.
RUN set -eux; \
    git init -q /src; cd /src; \
    git remote add origin "$LLVM_REPO"; \
    git sparse-checkout set lld llvm cmake third-party libunwind/include libc; \
    git fetch -q --depth 1 --filter=blob:none origin "$LLVM_COMMIT"; \
    git checkout -q FETCH_HEAD; \
    cmake -S /src/llvm -B /build -G Ninja \
        -DCMAKE_BUILD_TYPE=Release -DLLVM_ENABLE_ASSERTIONS=ON \
        -DLLVM_ENABLE_PROJECTS=lld \
        -DLLVM_TARGETS_TO_BUILD=RISCV -DLLVM_EXPERIMENTAL_TARGETS_TO_BUILD=Xtensa \
        -DLLVM_INCLUDE_TESTS=ON -DLLVM_INCLUDE_BENCHMARKS=OFF -DLLVM_INCLUDE_EXAMPLES=OFF \
        -DLLVM_ENABLE_ZLIB=OFF -DLLVM_ENABLE_ZSTD=OFF -DLLVM_ENABLE_LIBXML2=OFF; \
    ninja -C /build lld $TOOLS FileCheck yaml2obj llvm-mc not count llvm-config llc split-file; \
    ln -s llvm-readobj /build/bin/llvm-readelf; \
    /build/bin/llvm-lit -v /src/lld/test/ELF/xtensa-reloc.s /src/lld/test/ELF/xtensa-gnu-relocs.test \
        /src/lld/test/ELF/xtensa-call8-thunk.s /src/llvm/test/CodeGen/Xtensa/callw-direct.ll \
        /src/llvm/test/MC/Disassembler/Xtensa /src/llvm/test/MC/Xtensa \
        /src/llvm/test/tools/llvm-objdump/ELF/Xtensa; \
    install -D -m 0755 /build/bin/lld /opt/esp-llvm/bin/lld; \
    ln -s lld /opt/esp-llvm/bin/ld.lld; \
    for t in $TOOLS; do install -m 0755 "/build/bin/$t" /opt/esp-llvm/bin/; done; \
    ln -s llvm-readobj /opt/esp-llvm/bin/llvm-readelf; \
    /opt/esp-llvm/bin/ld.lld --version | grep -q "LLD 23\."; \
    rm -rf /src /build

FROM scratch
COPY --from=build /opt/esp-llvm /opt/esp-llvm
