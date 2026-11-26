# docker-base

Ubuntu 20.04 (focal) base image with the s6-overlay process supervisor and small container fixes.

Layer 1 of 3 in the devgeniem web image stack:
1. **[docker-base](https://github.com/devgeniem/docker-base)**: Ubuntu + s6 base
2. [ubuntu-docker-openresty-pagespeed](https://github.com/devgeniem/ubuntu-docker-openresty-pagespeed): OpenResty
3. [ubuntu-docker-wordpress](https://github.com/devgeniem/ubuntu-docker-wordpress): PHP-FPM + WordPress tooling

## Includes
- [s6-overlay](https://github.com/just-containers/s6-overlay) (`/init` entrypoint)
- `gosu`, `envsubst`
- `TZ=Europe/Helsinki`

## Build
Build the whole stack, in order:
```bash
git clone --depth=1 https://github.com/devgeniem/docker-base
git clone --depth=1 https://github.com/devgeniem/ubuntu-docker-openresty-pagespeed
git clone --depth=1 https://github.com/devgeniem/ubuntu-docker-wordpress

docker buildx build --platform linux/amd64 -t devgeniem/base                              ./docker-base
docker buildx build --platform linux/amd64 -t devgeniem/ubuntu-docker-openresty-pagespeed ./ubuntu-docker-openresty-pagespeed
docker buildx build --platform linux/amd64 -t devgeniem/ubuntu-docker-wordpress           ./ubuntu-docker-wordpress
```
