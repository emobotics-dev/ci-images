# ci-images

The CI and development images every ESP repo builds in: one place for the toolchain,
so a toolchain move is one image change, not one per repo.

| image | for | built from |
|---|---|---|
| `registry:3000/<owner>/ci-images/esp-llvm:vN` | `/opt/esp-llvm` only: ld.lld and the ELF tools (`llvm-objdump`, `llvm-nm`, ...) for the esp targets, from the rustc toolchain's LLVM with what it lacks for Xtensa; copied into esp-ci, on its PATH | `.forgejo/docker/esp-llvm/Dockerfile` |
| `registry:3000/<owner>/ci-images/esp-base:vN` | what the two toolchain images share (the `esp` Rust toolchain, libclang for bindgen, host deps, the CI jobs' tools: openssl, zeroconf, QEMU and Go, coverage, Miri) and no C toolchain; never a CI image itself | `.forgejo/docker/esp-base/Dockerfile` |
| `registry:3000/<owner>/ci-images/esp-ci-gcc:vN` | the GCC toolchain (Espressif GCC + GNU binutils, `ESP_TOOLCHAIN=gcc`), for comparing one toolchain against the other; no esp-llvm, nothing LLVM that compiles or links | `.forgejo/docker/esp-ci-gcc/Dockerfile` |
| `registry:3000/<owner>/ci-images/esp-ci:vN` | CI of every ESP repo, both boards: CoreS3/Fire27 (Xtensa) and Korvo-1 (RISC-V); the LLVM toolchain (`ESP_TOOLCHAIN=llvm`) | `.forgejo/docker/esp-ci/Dockerfile` |
| `registry:3000/<owner>/ci-images/esp-dev:vN` | devcontainers: esp-ci plus flashing, JTAG (openocd, gdb) and ESP-IDF; each repo's devcontainer copies its toolchain from it | `.forgejo/docker/esp-dev/Dockerfile` |

The images live under the repository that builds them: a copy of this repository in another
organisation builds and publishes its own, with no image from here.
On GitHub, `.github/workflows/build-images.yml` builds them on the self-hosted runners and publishes
`ghcr.io/emobotics-dev/ci-images/<name>:vN`, for users outside any Forgejo instance. Both
workflows build the versions `images.list` names.

## The toolchain rule

One Rust toolchain, the exact same version, for host, every board and every repo: the `esp`
toolchain from esp-rs at the newest release, installed by espup. Each repo's
`rust-toolchain.toml` names `channel = "esp"`; its MSRV equals that version. The images are the
only place it is installed.

Two C toolchains, one per image, never both in one build: esp-ci (LLVM: esp-clang and
esp-llvm's ld.lld) for every routine build, esp-ci-gcc (Espressif's GCC and GNU binutils) to
compare against. Each image names its own in `ESP_TOOLCHAIN` (`llvm` / `gcc`); oxivgl-sys picks
its C compiler from it and fails without it, so a build cannot mix the two by accident, and the
image a measurement was built in says which toolchain it measured.

## Tags

Images are tagged `vN`, never `:latest`, and a tag is never moved: the runners share one image
store and do not re-pull a tag they already have. A changed Dockerfile is a new `N`, set in its
`IMAGES` entry in `.forgejo/workflows/build-images.yml` in the same commit.

## Building

`.forgejo/workflows/build-images.yml` builds every image, in dependency order, on any change to
one, and pushes the tags the registry lacks on `main`; a pull request builds without pushing. To push from a branch, trigger the workflow
manually on it (`workflow_dispatch`). `.forgejo/workflows/check-esp-ci.yml` then checks the
pushed image from the inside: toolchain versions, both boards' C compilers and linker, rustfmt,
coverage.

## Licence

0BSD (`LICENSE`): use it for anything, no conditions. The images bundle third-party tools
under their own licences.
