FROM debian:bookworm-slim

ENV DEBIAN_FRONTEND=noninteractive
ENV LANG=en_US.UTF-8
ENV LC_ALL=C.UTF-8
ENV TERM=linux
ENV TZ=UTC

# ADD <url> has no retry and re-fetches on every build to compute its cache key; GitHub's
# signed release redirects fail transiently (618 jwt:expired). A RUN layer is cached by its text.
RUN apt-get update -qq && apt-get install -qqy --no-install-recommends ca-certificates curl && \
    curl -1fsSL --retry 5 --retry-all-errors --retry-delay 2 -o /usr/local/bin/steward \
      https://github.com/curatorium/steward/releases/download/v1.0.0-alpha.8/steward && \
    chmod +x /usr/local/bin/steward && rm -rf /var/lib/apt/lists/*

COPY files /

COPY Stewardfile /tmp/Stewardfile
RUN steward /tmp/Stewardfile && clean-tmp

ENTRYPOINT ["tini", "--", "entrypoint"]
HEALTHCHECK CMD ["healthcheck"]
STOPSIGNAL SIGTERM
WORKDIR /app
