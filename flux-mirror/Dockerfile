# 2026-09-22T16:23:38+0800
FROM golang:1.27 AS builder
ARG VERSION="4d0d2a476b0ff6f22e498197d28ab2c8d6fd85f4"

WORKDIR /workspace
RUN git clone https://github.com/ksdpmx/flux-mirror && \
    cd ./flux-mirror && \
    git reset --hard ${VERSION} && \
    CGO_ENABLED=0 go build -ldflags="-s -w" -a -o flux-mirror ./cmd/flux-mirror/

FROM gcr.io/distroless/static-debian13:debug

LABEL org.opencontainers.image.source="https://github.com/ksdpmx/image"

COPY --from=builder /workspace/flux-mirror/flux-mirror /usr/local/bin/flux-mirror

ENTRYPOINT ["/usr/local/bin/flux-mirror"]
