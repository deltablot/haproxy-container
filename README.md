# haproxy images

Builds HAProxy Alpine images and publishes them to `ghcr.io/<owner>/haproxy`, for internal use.

| Tag | Content |
| --- | --- |
| `3.4.11-alpine` | this exact HAProxy version |
| `3.4-alpine` | latest 3.4 version in this repository |

Images are built for `linux/amd64`, every hour, on every push to `main`, and on demand from the Actions tab.
Tags are overwritten by each build, so pin a digest if you need an image that never changes.

## Source

`3.4/alpine` is an unmodified copy of
[docker-library/haproxy@72a69dc](https://github.com/docker-library/haproxy/tree/72a69dca5d286aebc53216a719f850e93dadc065/3.4/alpine).
The image is therefore used like the [official one](https://hub.docker.com/_/haproxy).

## Updating HAProxy

In `3.4/alpine/Dockerfile`, change `HAPROXY_VERSION`, `HAPROXY_URL` and `HAPROXY_SHA256`.
The checksum is published next to the tarball: <https://www.haproxy.org/download/3.4/src/>.
