ARG ROCKY_VERSION=9
FROM rockylinux/rockylinux:${ROCKY_VERSION}

ARG HOST_USER=vscode
ARG RUST_VERSION=1.97.1

ENV RUSTUP_HOME=/usr/local/rustup \
    CARGO_HOME=/usr/local/cargo \
    PATH=/usr/local/cargo/bin:$PATH \
    CARGO_TARGET_X86_64_UNKNOWN_LINUX_GNU_LINKER=clang \
    CARGO_TARGET_X86_64_UNKNOWN_LINUX_GNU_RUSTFLAGS="-C link-arg=-fuse-ld=mold"

RUN dnf install -y dnf-plugins-core epel-release \
    && dnf config-manager --set-enabled crb \
    && dnf install -y --setopt=install_weak_deps=False \
        ca-certificates \
        clang \
        cmake \
        fd-find \
        gcc \
        gcc-c++ \
        git \
        jq \
        less \
        lldb \
        make \
        mold \
        openssh-clients \
        openssl-devel \
        pkgconf-pkg-config \
        procps-ng \
        ripgrep \
        shadow-utils \
        sudo \
        tar \
        tree \
        unzip \
        which \
        zsh \
    && dnf clean all \
    && rm -rf /var/cache/dnf

RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs \
        | sh -s -- -y --no-modify-path --profile default --default-toolchain "${RUST_VERSION}" \
            -c rust-src -c clippy -c rustfmt -c llvm-tools-preview \
    && curl -L --proto '=https' --tlsv1.2 -sSf \
        https://raw.githubusercontent.com/cargo-bins/cargo-binstall/main/install-from-binstall-release.sh \
        | bash \
    && cargo binstall --no-confirm \
        bacon \
        cargo-audit \
        cargo-deny \
        cargo-expand \
        cargo-llvm-cov \
        cargo-nextest \
        cargo-watch \
        sccache \
    && chmod -R a+w "${RUSTUP_HOME}" "${CARGO_HOME}"

RUN groupadd --gid 1000 "${HOST_USER}" \
    && useradd --uid 1000 --gid "${HOST_USER}" --create-home --shell /bin/zsh "${HOST_USER}" \
    && echo "${HOST_USER} ALL=(root) NOPASSWD:ALL" > "/etc/sudoers.d/${HOST_USER}" \
    && chmod 0440 "/etc/sudoers.d/${HOST_USER}"

USER ${HOST_USER}

RUN sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)" "" --unattended \
    && sed -i 's/^plugins=(git)/plugins=(git rust sudo)/' "${HOME}/.zshrc"

WORKDIR /
