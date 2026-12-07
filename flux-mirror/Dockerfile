# 2026-12-07T19:28:23+0800
FROM golang:1.27 AS builder
ARG VERSION="6818a02cc6ba7a63c5445ee59c3ecf3d9052022e"

WORKDIR /workspace
RUN git clone https://github.com/ksdpmx/flux-mirror && \
    cd ./flux-mirror && \
    git reset --hard ${VERSION} && \
    CGO_ENABLED=0 go build -ldflags="-s -w" -a -o flux-mirror ./cmd/flux-mirror/

FROM gcr.io/distroless/static-debian13:debug

LABEL org.opencontainers.image.source="https://github.com/ksdpmx/image"

COPY --from=builder /workspace/flux-mirror/flux-mirror /usr/local/bin/flux-mirror

ENTRYPOINT ["/usr/local/bin/flux-mirror"]
