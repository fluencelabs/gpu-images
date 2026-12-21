FROM docker.io/ollama/ollama:0.40.23@sha256:fd07cd63f1f4bd2243d7d85d1b1b0ab89404ce29f21ad87128bf5e75426c93d8

ARG DEBIAN_FRONTEND=noninteractive
COPY shared/rootfs/ /
RUN --mount=type=bind,source=shared/install-ssh.sh,target=/tmp/install-ssh.sh \
    sh /tmp/install-ssh.sh

LABEL org.opencontainers.image.source="https://github.com/fluencelabs/gpu-images" \
      org.opencontainers.image.licenses="Apache-2.0"

ENV PATH="/usr/local/bin:${PATH}" \
    OLLAMA_HOST=0.0.0.0:11434
EXPOSE 22 11434
ENTRYPOINT ["/usr/bin/tini", "--", "/usr/local/lib/fluence-ssh/entrypoint"]
CMD ["ollama", "serve"]
