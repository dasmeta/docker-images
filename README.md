# Why
Contains preconfigured base images for different situations.

## How to build
`make build-php-fpm TAG=0.1.1 `
`make build IMAGE=php-fpm TAG=0.1.1 `

Those will build and push images under dasmeta/${IMAGE} in docker hub.

### Build and verify PHP-FPM 8.4.29

#### Breaking change in `0.2.0-8.4`

Git, OpenSSH, compilers, and development headers move to
`dasmeta/php-fpm:0.2.0-8.4-build`. Use that tag for Composer source installs,
PECL installs, and PHP extension compilation. Use `dasmeta/php-fpm:0.2.0-8.4`
for the final application image.

```sh
cd php-fpm

docker build --pull --platform linux/amd64 -t dasmeta/php-fpm:0.2.0-8.4 .
docker build --platform linux/amd64 --target builder -t dasmeta/php-fpm:0.2.0-8.4-build .
docker run --rm dasmeta/php-fpm:0.2.0-8.4 php -v
docker run --rm dasmeta/php-fpm:0.2.0-8.4 php-fpm -v
docker run --rm dasmeta/php-fpm:0.2.0-8.4 php -m
docker run --rm dasmeta/php-fpm:0.2.0-8.4 sh -ec '! command -v git && ! command -v ssh'
```

Publish both tags after reviewing the build and validation results.

```sh
docker login --username dasmetadeployer
docker push dasmeta/php-fpm:0.2.0-8.4-build
docker push dasmeta/php-fpm:0.2.0-8.4
```

## Note
You will need to manually create docker repository.
