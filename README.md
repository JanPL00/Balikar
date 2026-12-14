# Balikar – Package Manager

A source-based package manager inspired by Linux From Scratch (LFS), using libsolv for dependency resolution.
Balikar was developed on Debian 12 (Bookworm).

*This repository is a mirror of the university project repository.*

## Features

- **Dependency resolution** using libsolv (the same engine used by Zypper and DNF)
- **Building from source** (LFS-style)
- **Remote repositories** (GitHub, HTTP/HTTPS)
- **Multiple repositories** with configurable priorities
- **Staging environment** for safe builds ($DESTDIR)
- **Custom build scripts** (.build) and installation hooks (.install)

## Quick Start

### Installation Options

#### Option 1: Prebuilt Binary (with Bundled Libraries)

**Requirements – system packages:**
```bash
# Debian/Ubuntu
sudo apt install libcurl4 libjansson4 libarchive13 patchelf

# Fedora/RHEL
sudo dnf install libcurl jansson libarchive patchelf
```

**Installing Balikar:**
```bash
# Clone the repository
git clone https://gitlab.fel.cvut.cz/placeja5/proj6_balikar.git
cd proj6_balikar

# System-wide installation (recommended)
sudo sh run_scripts/install/install_prebuilt.sh

# Or install for the current user
sh run_scripts/install/install_prebuilt.sh
```

#### Option 2: Static Binary (Single File, Runs Anywhere)

**Building a static binary using Alpine Docker (recommended):**
```bash
# Only requires Docker to be installed
./run_scripts/build/build_static_alpine.sh

# Installation
sudo cp balikar-static /usr/local/bin/balikar
```

**Alternatively, build natively (requires static libraries):**
```bash
# See doc/STATIC_BUILD.md for detailed instructions
./run_scripts/build/build_static.sh
```

**Advantages of the static binary:**
- Single file with no dependencies
- Runs on any Linux distribution
- No need to distribute the lib/ directory
- Suitable for embedded systems or containers

**Manual build:**
```bash
# Build (requires libsolv, jansson, curl, openssl)
cmake -B build
cmake --build build

# System-wide repository configuration
sudo mkdir -p /etc/balikar
sudo cp repos.conf /etc/balikar/repos.conf

# Or configure repositories for the current user
mkdir -p ~/.config/balikar
cp repos.conf ~/.config/balikar/repos.conf

# List available packages
./build/balikar repo list
```

### Basic Usage

```bash
# Install a package (with automatic dependency resolution)
./build/balikar install gzip

# Build from source
./build/balikar build gcc

# Display package information
./build/balikar show bash

# Dry run (preview what would happen)
./build/balikar install gcc --dry-run
```

## Repository Management

```bash
# List all configured repositories
./build/balikar repos

# List configured repositories (alternative)
./build/balikar repo list

# Update repository metadata
./build/balikar repo-update              # Update the primary repository
./build/balikar repo-update --repo=./repo  # Update a specific repository
```

### Configuration Files

- **User configuration**: `~/.config/balikar/repos.conf` (highest priority)
- **System-wide configuration**: `/etc/balikar/repos.conf` (fallback)

**Example configuration:**
```ini
[balikar-official]
url = https://raw.githubusercontent.com/JanPL00/balikar-repository/main
priority = 100
enabled = true

[local-dev]
url = ./repo
priority = 50
enabled = true
```

## Building and Installation

There are three ways to obtain and run Balikar. The requirements and procedures for each approach are described below.

---

### Method 1: Prebuilt Binary (Easiest)

The repository contains a prebuilt binary along with a `lib/` directory containing the required libraries (in particular, libsolv built with `ENABLE_CONDA=ON`) that are not included in standard distributions. Neither Conda nor a compiler is required.

**Requirements – system packages:**
```bash
# Debian/Ubuntu
sudo apt install libcurl4 libjansson4 libarchive13 patchelf

# Fedora/RHEL
sudo dnf install libcurl jansson libarchive patchelf
```

**Procedure:**
```bash
git clone https://gitlab.fel.cvut.cz/placeja5/proj6_balikar.git
cd proj6_balikar

sudo sh run_scripts/install/install_prebuilt.sh   # System-wide installation (recommended)
# Or
sh run_scripts/install/install_prebuilt.sh        # Installation for the current user
```

The installation script copies the binary to `/usr/local/bin/` and the libraries to `/usr/local/lib/balikar/`. It then uses `patchelf` to configure RPATH so that the binary can locate the libraries at runtime.

---

### Method 2: Dynamic Compilation from Source

The binary is built by linking against shared libraries (`.so`). Libsolv must be available as a shared library compiled with the `ENABLE_CONDA=ON` flag. This requirement is satisfied by **Conda** (Miniforge/Anaconda) with an environment containing libsolv.

**Requirements:**
- Conda (Miniforge) installed with an active environment containing libsolv
- System packages: `libcurl`, `libjansson`, `libarchive` (development versions with header files)

```bash
# Debian/Ubuntu
sudo apt install libcurl4-openssl-dev libjansson-dev libarchive-dev cmake build-essential pkg-config

# Fedora/RHEL
sudo dnf install libcurl-devel jansson-devel libarchive-devel cmake gcc pkg-config
```

**Procedure:**
```bash
git clone https://gitlab.fel.cvut.cz/placeja5/proj6_balikar.git
cd proj6_balikar

conda activate <your-environment>   # CONDA_PREFIX must be set
./run_scripts/build/build_for_distribution.sh
sudo sh run_scripts/install/install_prebuilt.sh
```

The `run_scripts/build/build_for_distribution.sh` script builds the binary, uses `ldd` to detect all Conda-specific shared libraries, and copies them into `lib/`. The resulting build is identical to the one described in Method 1 and can be distributed using the same `run_scripts/install/install_prebuilt.sh` script.

> **Note:** CMake strictly requires the `CONDA_PREFIX` environment variable to be set. Without an active Conda environment, configuration will fail.

---

### Method 3: Static Compilation from Source

All dependencies are linked directly into the binary. The result is a single portable file with no dependency on system or Conda libraries.

#### Option A: With Conda

The easiest way to obtain a static binary if Conda is available.

**Requirements:**
- An active Conda environment containing libsolv
- Static versions of the system libraries: `libcurl`, `libjansson`, `libarchive`, `libssl`, `zlib`, including their static archives (`.a`)

```bash
# Debian/Ubuntu
sudo apt install libcurl4-openssl-dev libjansson-dev libarchive-dev \
                 libssl-dev zlib1g-dev liblzma-dev libbz2-dev libzstd-dev \
                 cmake build-essential

# Fedora/RHEL
sudo dnf install libcurl-devel jansson-devel libarchive-devel \
                 openssl-devel zlib-devel xz-devel bzip2-devel libzstd-devel \
                 cmake gcc glibc-static
```

**Procedure:**
```bash
conda activate <your-environment>
./run_scripts/build/build_static.sh
sudo cp balikar-static /usr/local/bin/balikar
```

#### Option B: Without Conda (Manually Building libsolv and libcurl)

If Conda is not available, **both libsolv and libcurl** must be compiled statically from source. The distribution-provided `libcurl.a` (Debian/RHEL) is built with numerous extensions (gssapi, ldap, brotli, idn2, nghttp2, ssh2, rtmp, zstd, etc.) that Balikar **does not use at all**. Balikar only uses libcurl for simple HTTPS GET requests. Linking against the distribution-provided version would either fail due to missing additional `.a` libraries or increase the binary size by several megabytes of unnecessary code. Conda's libcurl is built with a minimal feature set for the same reason. Option B replicates this approach.

The `CONDA_PREFIX` environment variable is used solely as the prefix under which CMake searches for `.a` libraries. It is not tied to Conda itself.

```bash
PREFIX=/usr/local   # Or any other writable prefix

# 1. Static libsolv (with ENABLE_CONDA=ON for the Conda metadata format)
git clone https://github.com/openSUSE/libsolv.git
cd libsolv && mkdir build && cd build
cmake .. -DBUILD_SHARED_LIBS=OFF -DENABLE_STATIC=ON -DENABLE_CONDA=ON \
         -DCMAKE_INSTALL_PREFIX=$PREFIX -DCMAKE_BUILD_TYPE=Release
make -j$(nproc) && sudo make install
cd ../..

# 2. Minimal static libcurl (ssl/crypto/z only, no additional extensions)
wget https://curl.se/download/curl-8.5.0.tar.xz
tar xf curl-8.5.0.tar.xz && cd curl-8.5.0
./configure --prefix=$PREFIX --disable-shared --enable-static --with-openssl \
            --without-libpsl --without-nghttp2 --without-libidn2 --without-brotli \
            --without-zstd --without-libssh2 --without-librtmp --without-gssapi \
            --disable-ldap --disable-ldaps
make -j$(nproc) && sudo make install
cd ..

# 3. Static build of Balikar
cd /path/to/proj6_balikar
export CONDA_PREFIX=$PREFIX
./run_scripts/build/build_static.sh
sudo cp balikar-static /usr/local/bin/balikar
```

If step 2 is skipped and `CONDA_PREFIX` points to a prefix containing the distribution-provided `libcurl.a`, `build_static.sh` will fail with a clear error message and display these exact instructions.

#### Option C: Alpine Docker (No Conda or Manual Setup Required) – RECOMMENDED

The recommended approach for a reproducible build that is independent of the host system. Alpine Linux uses musl libc, for which static linking is standard practice and does not cause DNS issues (unlike glibc). Libsolv is automatically compiled from source inside the container.

The build is based on the Dockerfile located in `proj6_balikar/tests/docker-tests/alpine`.

**Requirements:** Docker only.

```bash
cd /path/to/proj6_balikar
docker build -f tests/docker-tests/alpine/Dockerfile.alpine -t balikar-static-builder .

docker create --name tmp balikar-static-builder
docker cp tmp:/usr/local/bin/balikar ./balikar-static
docker rm tmp
```

## Package Repository

Official packages: [github.com/JanPL00/balikar-repository](https://github.com/JanPL00/balikar-repository)

## Documentation

### User Guides

- **[User Manual](doc/manual.txt)** – Overview of commands, options, use cases, and troubleshooting
- **[Repository Management](doc/repo/README.md)** – Configuration, remote repositories, multi-source fallback, and CLI commands
- **[Example repos.conf Configuration](doc/repo/repos.conf.example)** – Annotated example configuration file

### Developer Documentation

- **[Builder Implementation](doc/balikar/builder.txt)** – Build system details
- **[Parser Details](doc/balikar/parser.txt)** – Metadata parsing and repository loading
- **[Solver Implementation](doc/balikar/solver.txt)** – Dependency resolution
- **[Downloader](doc/balikar/downloader.txt)** – Package downloading and verification
- **[Testing](tests/README.md)** – Testing options and basic troubleshooting

### Source Code Structure

```
src/
├── balikar/
│   ├── main.c                    # Dispatcher
│   ├── command_context.c         # Context lifecycle
│   ├── command_registry.c        # Registry + dispatch
│   ├── builder.c                 # BUILD phase
│   ├── downloader.c              # DOWNLOAD phase
│   ├── installer.c               # INSTALL phase
│   ├── parser.c                  # PARSE phase
│   ├── solver.c                  # SOLVE phase
│   ├── commands/
│   │   ├── cmd_install.c         # install + build
│   │   ├── cmd_download.c        # download
│   │   ├── cmd_resolve.c         # resolve
│   │   ├── cmd_remove.c          # remove
│   │   ├── cmd_autoremove.c      # autoremove
│   │   ├── cmd_repos.c           # repos
│   │   ├── cmd_repo.c            # repo subcommands
│   │   ├── cmd_repo_update.c     # repo-update
│   │   └── cmd_clean_cache.c     # clean-cache
│   └── includes/
│       ├── command_context.h
│       ├── command_registry.h
│       └── command.h
├── common/
│   ├── common.c / common.h       # Shared types, log_*, error codes
│   ├── config.c / config.h       # Repository configuration management
└── utils/
    ├── cli_helpers.c             # user_confirm(), CLI utilities
    ├── print.c                   # display_transaction(), progress bar
    ├── string_helpers.c          # String utilities
    └── system_helpers.c          # set_system_arch(), system helpers
```
