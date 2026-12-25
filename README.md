# haproxy images

Builds HAProxy Alpine images and publishes them to `ghcr.io/<owner>/haproxy`, for internal use.

| Tag | Content |
| --- | --- |
| `3.4.11-alpine` | this exact HAProxy version |
| `3.4-alpine` | latest 3.4 version in this repository |

Images are built for `linux/amd64`, every hour, on every push to `master`, and on demand from the Actions tab.
Tags are overwritten by each build, so pin a digest if you need an image that never changes.

## Source

`3.4/alpine` is based on
[docker-library/haproxy@72a69dc](https://github.com/docker-library/haproxy/tree/72a69dca5d286aebc53216a719f850e93dadc065/3.4/alpine).
It is used like the [official image](https://hub.docker.com/_/haproxy), with these differences:

- no Lua: `lua-load` and the other `lua-*` / `tune.lua.*` settings are rejected
- no HTTP/3: `quic4@` and `quic6@` binds are rejected
- no `socat`
- no shell, `busybox` or `apk`: the image only contains HAProxy, the libraries it needs and the CA certificates,
  so `podman exec` can only run `haproxy`
- no entrypoint script: arguments replace the whole command, so write `haproxy -c -f <file>` and not `-c -f <file>`
- `_FORTIFY_SOURCE=2` is effective, because `fortify-headers` is installed for the build
- compiled with `-fstack-clash-protection` and `-ftrivial-auto-var-init=zero`

## Updating HAProxy

In `3.4/alpine/Dockerfile`, change `HAPROXY_VERSION`, `HAPROXY_URL` and `HAPROXY_SHA256`.
The checksum is published next to the tarball: <https://www.haproxy.org/download/3.4/src/>.
