# Based on https://github.com/docker-library/haproxy/tree/72a69dca5d286aebc53216a719f850e93dadc065/3.4/alpine
# See README.md for the differences.

FROM alpine:3.25 AS build

ENV HAPROXY_VERSION 3.4.11
ENV HAPROXY_URL https://www.haproxy.org/download/3.4/src/haproxy-3.4.11.tar.gz
ENV HAPROXY_SHA256 1aa2b702e4a8a9ee59840cfc93ee267df0184b8d8405807c54795ef91972efb7

RUN set -eux; \
	apk add --no-cache \
# the Alpine gcc sets _FORTIFY_SOURCE=2 by default, but it has no effect without these headers
		fortify-headers \
		gcc \
		libc-dev \
		linux-headers \
		make \
		openssl \
		openssl-dev \
		pcre2-dev \
		tar \
	;

RUN set -eux; \
	wget -O haproxy.tar.gz "$HAPROXY_URL"; \
	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; \
	mkdir -p /usr/src/haproxy; \
	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; \
	rm haproxy.tar.gz; \
	\
	makeOpts=' \
		TARGET=linux-musl \
		USE_GETADDRINFO=1 \
		USE_OPENSSL=1 \
		USE_PCRE2=1 USE_PCRE2_JIT=1 \
		USE_PROMEX=1 \
		# https://github.com/haproxy/haproxy/blob/a203ce685464988afbd92c8a376fcafae9bab5b5/INSTALL#L368-L373
		USE_PTHREAD_EMULATION=1 \
		# not enabled by default in the Alpine gcc, unlike PIE, stack protector and full RELRO
		CFLAGS="-fstack-clash-protection -ftrivial-auto-var-init=zero" \
	'; \
	\
	nproc="$(getconf _NPROCESSORS_ONLN)"; \
	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; \
	eval "make -C /usr/src/haproxy install-bin DESTDIR=/rootfs $makeOpts"; \
	\
	mkdir -p /rootfs/usr/local/etc/haproxy; \
	cp -R /usr/src/haproxy/examples/errorfiles /rootfs/usr/local/etc/haproxy/errors

# /rootfs becomes the final image: haproxy, the libraries it is linked to, and the CA certificates.
# Installing them with apk keeps the package database, which vulnerability scanners rely on.
RUN set -eux; \
	runDeps="$( \
		scanelf --needed --nobanner --format '%n#p' --recursive /rootfs/usr/local \
			| tr ',' '\n' \
			| sort -u \
			| sed 's/^/so:/' \
	)"; \
	apk add --root /rootfs --initdb --no-cache --no-scripts \
		--keys-dir /etc/apk/keys \
		--repositories-file /etc/apk/repositories \
		ca-certificates-bundle \
		$runDeps \
	; \
	\
	echo 'haproxy:x:99:99:haproxy:/var/lib/haproxy:/sbin/nologin' > /rootfs/etc/passwd; \
	echo 'haproxy:x:99:' > /rootfs/etc/group; \
	mkdir -p /rootfs/var/lib/haproxy; \
	chown 99:99 /rootfs/var/lib/haproxy

FROM scratch

COPY --from=build /rootfs /

# https://www.haproxy.org/download/1.8/doc/management.txt
# "4. Stopping and restarting HAProxy"
# "when the SIGTERM signal is sent to the haproxy process, it immediately quits and all established connections are closed"
# "graceful stop is triggered when the SIGUSR1 signal is sent to the haproxy process"
STOPSIGNAL SIGUSR1

USER haproxy

# https://github.com/docker-library/haproxy/issues/200
WORKDIR /var/lib/haproxy

# -W: master-worker mode, allows reloading with SIGUSR2
# -db: stay in the foreground
CMD ["haproxy", "-W", "-db", "-f", "/usr/local/etc/haproxy/haproxy.cfg"]
