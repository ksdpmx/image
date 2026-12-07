# 2026-12-07T14:16:36+0800
FROM docker.io/debian:sid-slim AS crictl

ARG TARGETARCH
# https://github.com/kubernetes-sigs/cri-tools?tab=readme-ov-file#install
ARG VERSION="v1.37.0"
# crictl-${VERSION}-linux-amd64.tar.gz
ARG SHA256SUM_AMD64="67c983ee8a6bbce73d39a186e633c5fe4f8a70e62171ac3bd92a9c1b2c601670"
# crictl-${VERSION}-linux-arm64.tar.gz
ARG SHA256SUM_ARM64="c9dfdf9ebc353a0027c88622206a5e90ee6f0e78cfabf1a9ef4dc575298fd555"

SHELL ["/bin/bash", "-c"]
WORKDIR /
RUN apt-get update && \
  apt-get install -y --no-install-recommends ca-certificates curl && \
  apt-get clean && \
  rm -rf /var/lib/apt/lists/*
RUN curl -LO "https://github.com/kubernetes-sigs/cri-tools/releases/download/${VERSION}/crictl-${VERSION}-linux-${TARGETARCH}.tar.gz" && \
  if [[ "${TARGETARCH}" == "amd64" ]]; then echo "${SHA256SUM_AMD64}  crictl-${VERSION}-linux-${TARGETARCH}.tar.gz"; else echo "${SHA256SUM_ARM64}  crictl-${VERSION}-linux-${TARGETARCH}.tar.gz"; fi \
  | sha256sum -c - && \
  tar zxvf crictl-$VERSION-linux-${TARGETARCH}.tar.gz

FROM ghcr.io/ksdpmx/curl:45ed3d3 AS curl

FROM docker.io/debian:sid-slim

LABEL org.opencontainers.image.source="https://github.com/ksdpmx/image"

COPY --from=crictl /crictl /usr/local/bin/crictl
COPY --from=curl /usr/local/bin/curl /usr/local/bin/curl
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && \
  apt-get install -y --no-install-recommends \
    ca-certificates \
    less \
    ripgrep \
    file \
    jq \
    yq \
    strace \
    lsof \
    iptables \
    nftables \
    iproute2 \
    ipset \
    bridge-utils \
    ethtool \
    iputils-ping \
    procps \
    ncat \
    traceroute \
    conntrack \
    bind9-dnsutils \
    tshark && \
  apt-get clean && \
  rm -rf /var/lib/apt/lists/*

ENTRYPOINT ["/bin/bash"]
