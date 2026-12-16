# syntax=docker/dockerfile:1.29

# Build stage: the dev base image has the Rust toolchain and runs as the app
# user (uid 1001).
FROM ghcr.io/azavalon/base:0.5.1-rust-debian-dev@sha256:88f3862a70c12cf9a36ddc170039044c959410c1366f7e49ede955507454b4ed AS builder

WORKDIR /opt/app/build
COPY --chown=app:app .cargo ./.cargo
COPY --chown=app:app Cargo.toml Cargo.lock ./
COPY --chown=app:app src ./src

# The registry and target dirs are cache mounts: the binary is copied out of
# target before the mount goes away.
RUN --mount=type=cache,uid=1001,gid=1001,id=cargo-registry,target=/usr/local/cargo/registry \
    --mount=type=cache,uid=1001,gid=1001,id=rust-app-template-target,target=/opt/app/build/target \
    --mount=type=secret,id=git-credentials,env=GIT_CREDENTIALS,uid=1001 \
    if [ -n "${GIT_CREDENTIALS:-}" ]; then \
      git config --global url."https://x-access-token:${GIT_CREDENTIALS}@github.com".insteadOf https://github.com; \
    fi && \
    cargo build --release --locked --bin app && \
    cp target/release/app /opt/app/app


# Runtime stage: Debian slim, CA certificates and the app user, nothing else.
FROM ghcr.io/azavalon/base:0.5.1-rust-debian@sha256:39ab1cc95146fdf6e0cb8d11a83240ba82534faca7738d36eaec8043b5c29eaa AS production

# Owned by root: the app user can run the binary, not change it
COPY --link --from=builder /opt/app/app /usr/local/bin/app
ENV APP_PORT=8000 \
    RUST_BACKTRACE=1

EXPOSE 8000
CMD ["app"]
