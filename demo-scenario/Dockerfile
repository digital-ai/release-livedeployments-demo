FROM alpine:3.7

RUN apk add --no-cache curl

RUN curl -fsSL -o /usr/local/bin/xl https://dist.xebialabs.com/public/xl-cli/26.3.3/linux-amd64/xl && \
    chmod +x /usr/local/bin/xl

# Vendored eficode/wait-for v2.2.4 (MIT) so it is never fetched from master at build time
COPY --chmod=755 wait-for /usr/local/bin/wait-for

RUN mkdir /.xebialabs
RUN chmod 777 /.xebialabs

USER 10001
VOLUME "/data"

COPY config.yaml /.xebialabs/config.yaml
RUN xl version

ENTRYPOINT ["/usr/local/bin/wait-for", "-t", "600", "deploy:4516", "--", "/usr/local/bin/wait-for", "-t", "600", "release:5516", "--" ]
