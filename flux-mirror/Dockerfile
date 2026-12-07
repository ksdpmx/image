# 2026-12-07T18:16:51+0800
FROM golang:1.27 AS builder
ARG VERSION="013d93e6e5a98879cb23cdeec01c8f2284c4bd3c"

WORKDIR /workspace
RUN git clone https://github.com/ksdpmx/flux-mirror && \
    cd ./flux-mirror && \
    git reset --hard ${VERSION} && \
    CGO_ENABLED=0 go build -ldflags="-s -w" -a -o flux-mirror ./cmd/flux-mirror/

FROM gcr.io/distroless/static-debian13:debug

LABEL org.opencontainers.image.source="https://github.com/ksdpmx/image"

COPY --from=builder /workspace/flux-mirror/flux-mirror /usr/local/bin/flux-mirror

ENTRYPOINT ["/usr/local/bin/flux-mirror"]
