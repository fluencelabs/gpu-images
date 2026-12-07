FROM docker.io/ollama/ollama:0.40.20@sha256:41533952898761147bfd18506b99c9a0481121ac9a2d9c006c9c53a8e9153535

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
