# SPDX-License-Identifier: 0BSD
# esp-ci (registry:3000/<owner>/ci-images/esp-ci): the CI image of every ESP repo,
# both boards — CoreS3/Fire27 (Xtensa) and Korvo-1 (RISC-V). Built and pushed by
# .forgejo/workflows/build-images.yml; checked from the inside by check-esp-ci.yml.
#
# Successor of m5stack-core-ci v9 (its content is carried over here) and of the images that
# only added to it: korvo1-ci (RISC-V GCC), oxicharge-ocpp-ci (the OCPP oracle's packages),
# oxivgl-ci (SDL2). A repo whose CI needs a large runtime of its own (oxicharge: Josev) builds
# a thin layer FROM this image.
#
# v2: one toolchain and no GCC. The `esp` toolchain 1.100.0.0 with the whole LLVM
# (`--extended-llvm`): esp-clang compiles C for both boards, rust-lld links the Korvo-1, and
# the CoreS3 links with esp-llvm's ld.lld, which handles Espressif's GCC-built Wi-Fi libraries
# (see .forgejo/docker/esp-llvm/Dockerfile). No ESP GCC, no newlib, no second Rust toolchain.
#
# v3: esp-llvm replaces esp-lld, adding the ELF tools that decode Xtensa's far L32R literals.
# v4: esp-llvm v2, whose llvm-objdump stays in step through GCC-built Xtensa code.
# v10: esp-llvm v4 and esp-base v4, on Debian trixie.
# v9: the base images come from the building repository's registry path (IMAGES), unchanged.
# v8: esp-base v3: the CI jobs' tools baked in, Go, coverage that survives a copy of /opt/rustup.
# v6: esp-base v2, whose MIRI_SYSROOT names the sysroot Miri actually reads.
# v7: esp-llvm v3, whose lld extends CALL8 with thunks and generates code for linker-plugin LTO;
# no CARGO_TARGET_*_RUSTFLAGS, so a repo's own target rustflags apply.
# v5: FROM esp-base, the layers both toolchain images share; this one adds the LLVM C
# toolchain and says so: ESP_TOOLCHAIN=llvm, which oxivgl-sys requires to pick its compiler.

# The registry repository the images live in: the building repository's, passed by build-images.yml.
ARG IMAGES=registry:3000/emobotics/ci-images
FROM ${IMAGES}/esp-llvm:v4 AS esp-llvm

FROM ${IMAGES}/esp-base:v4

# The CoreS3's linker and the ELF tools (.forgejo/docker/esp-llvm/Dockerfile).
COPY --from=esp-llvm /opt/esp-llvm /opt/esp-llvm

# ld.lld and the ELF tools on PATH; C is compiled by esp-clang (/opt/esp-clang, from esp-base).
# The image also names the linker: the Xtensa targets link with ld.lld, set here rather than in
# each repo, so the toolchain is the image's choice end to end; rustc infers its flavor from the
# name. RISC-V keeps rustc's own rust-lld. No CARGO_TARGET_*_RUSTFLAGS: set here, it would
# replace each repo's own target rustflags (oxicharge's linker-plugin LTO and short calls).
ENV PATH="/opt/esp-llvm/bin:${PATH}" \
    ESP_TOOLCHAIN=llvm \
    CARGO_TARGET_XTENSA_ESP32S3_NONE_ELF_LINKER=ld.lld \
    CARGO_TARGET_XTENSA_ESP32_NONE_ELF_LINKER=ld.lld

WORKDIR /workspace
