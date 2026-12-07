FROM docker.io/lmsysorg/sglang:v1.0.0-runtime@sha256:3770a68e212566200004d4f526fc1d518762a59f281e83817b8e1220a61ebec0

ARG DEBIAN_FRONTEND=noninteractive
COPY shared/rootfs/ /
RUN --mount=type=bind,source=shared/install-ssh.sh,target=/tmp/install-ssh.sh \
    sh /tmp/install-ssh.sh

COPY sglang/start-sglang.sh /usr/local/bin/fluence-sglang
RUN chmod 755 /usr/local/bin/fluence-sglang

LABEL org.opencontainers.image.source="https://github.com/fluencelabs/gpu-images" \
      org.opencontainers.image.licenses="Apache-2.0"

ENV PATH="/usr/local/bin:${PATH}"
EXPOSE 22 30000
ENTRYPOINT ["/usr/bin/tini", "--", "/usr/local/lib/fluence-ssh/entrypoint"]
CMD ["/usr/local/bin/fluence-sglang"]
